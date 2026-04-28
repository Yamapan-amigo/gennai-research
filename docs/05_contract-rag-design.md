# Delight版「契約書RAG」設計書

> 参照元: `repos/genai-ai-api/google-cloud/lawsy-custom-bq`  
> 設計日: 2026-04-27

---

## 1. 設計ゴールと背景

### 1.1 ターゲット

Delight株式会社が **SES事業・AI事業向けに「契約書RAG」** を自社サービスとして運用する。
具体的な想定ユースケースは以下の2軸。

| 軸 | 内容 |
|---|---|
| **社内利用** | 自社が締結したSES請負契約・NDA・業務委託契約の横断検索・リスク確認 |
| **SaaS展開** | 顧客企業（エンタープライズ）向けに契約書管理＋AIレビューサービスとして提供 |

### 1.2 lawsy-custom-bq との関係

lawsy-custom-bq は **日本法令（e-Gov XML）を BigQuery ML でベクトル検索し、Gemini でレポートを生成する**実装。
法令ドキュメントと契約書は「条文単位のチャンク化」「名前ベースの2段階検索」という構造が本質的に一致しており、**約70%のコードをそのまま転用できる**。

差分は主に以下3点：

1. **データ取込み**: e-Gov XML → PDF/DOCX/テキスト形式の契約書
2. **検索戦略**: Web grounding（公開情報）→ 内部BQ検索のみ（機密文書）
3. **マルチテナント分離**: 行レベルセキュリティ（tenant_id フィルタ）追加

---

## 2. システムアーキテクチャ全体像

```mermaid
flowchart TB
    subgraph "管理者操作（データ準備）"
        UP[契約書アップロード<br/>PDF/DOCX/TXT] --> GCS[Cloud Storage<br/>原本ストレージ]
        GCS --> PP[preprocess pipeline<br/>テキスト抽出→チャンク化→BQ投入]
        PP --> SRC[Source層<br/>source_contracts_YYYYMMDD]
        SRC --> DWH[DWH層<br/>dwh_contracts]
        DWH --> APP1[App層<br/>app_contracts_master<br/>＋ベクトルインデックス]
        DWH --> APP2[App層<br/>app_contracts_for_indexing]
    end

    subgraph "エンドユーザー操作（クエリ）"
        Q[自然言語クエリ] --> CF[Cloud Functions<br/>contract_rag_pipeline]
        CF --> BQ1[BQ VECTOR_SEARCH<br/>契約書名マスタ検索]
        BQ1 --> BQ2[BQ 条文取得<br/>for_indexing検索]
        BQ2 --> GEM[Gemini 2.5 Flash<br/>レポート生成]
        GEM --> RESP[Markdownレポート]
    end

    APP1 --> BQ1
    APP2 --> BQ2
```

### 2.1 使用GCPサービス

| サービス | 役割 | lawsy-custom-bqとの差分 |
|---|---|---|
| Cloud Functions (Python 3.12) | APIバックエンド | 変更なし |
| API Gateway | エンドポイント公開・APIキー認証 | 変更なし |
| BigQuery / BigQuery ML | 契約書データ格納・ベクトル検索 | スキーマ変更 |
| Vertex AI (text-multilingual-embedding-002) | 埋め込みモデル | 変更なし |
| Cloud Storage | 契約書原本ストレージ | 用途拡大（原本保管） |
| Secret Manager | APIキー・DB認証情報管理 | 追加 |

---

## 3. データ3層アーキテクチャ

lawsy-custom-bq の **Source → DWH → App** 3層構造をそのまま踏襲する。

```mermaid
graph TD
    A[1. 契約書原本<br/>PDF/DOCX/TXT] --> B[2. preprocess.py<br/>テキスト抽出・チャンク化]
    B --> C[3. Source層<br/>source_contracts_YYYYMMDD]
    C --> D[4. SQL: 01_update_dwh.sql]
    D --> E[5. DWH層<br/>dwh_contracts]
    E --> F[6. SQL: 02_rebuild_app_layer.sql]
    F --> G[7. App層: マスタ<br/>app_contracts_master]
    F --> H[8. App層: チャンク<br/>app_contracts_for_indexing]

    style C fill:#f9f,stroke:#333,stroke-width:2px
    style E fill:#ccf,stroke:#333,stroke-width:2px
    style G fill:#9cf,stroke:#333,stroke-width:2px
    style H fill:#9cf,stroke:#333,stroke-width:2px
```

### 3.1 Source層スキーマ: `source_contracts_YYYYMMDD`

| カラム名 | 型 | 説明 | lawsy対応 |
|---|---|---|---|
| `contract_id` | STRING | 一意の契約書ID（UUID） | `law_id` |
| `contract_num` | STRING | 契約番号（社内管理番号） | `law_num` |
| `contract_name` | STRING | 契約書正式名称 | `law_title` |
| `contract_type` | STRING | 契約種別（NDA/業務委託/SES等） | 新規 |
| `party_a` | STRING | 甲（発注者） | 新規 |
| `party_b` | STRING | 乙（受注者） | 新規 |
| `effective_date` | DATE | 発効日 | `promulgate_date` |
| `expiry_date` | DATE | 満了日 | 新規 |
| `status` | STRING | 契約ステータス（active/expired/terminated） | 新規 |
| `tenant_id` | STRING | テナントID（マルチテナント分離） | 新規 |
| `clause_title` | STRING | 条項見出し | `article_caption` |
| `first_clause_text` | STRING | 条の第1文（概要生成用） | `first_paragraph_text` |
| `content` | STRING | 条項全文テキスト | `content` |
| `anchor` | STRING | 条項参照番号（例: 第3条第2項） | `anchor` |
| `unique_anchor` | STRING | 一意の条項ID（例: Article_3_Para_2） | `unique_anchor` |
| `load_timestamp` | TIMESTAMP | ロード日時 | 追加 |

### 3.2 DWH層スキーマ: `dwh_contracts`

Source層スキーマに以下を追加:

| カラム名 | 型 | 説明 |
|---|---|---|
| `content_embedding` | VECTOR(768) | `content`のBQML埋め込みベクトル |
| `version` | INT64 | 契約書バージョン番号（改訂追跡） |

### 3.3 App層スキーマ1: `app_contracts_master`（契約書名検索用）

| カラム名 | 型 | 説明 |
|---|---|---|
| `contract_num` | STRING | 主キー |
| `contract_id` | STRING | |
| `contract_name` | STRING | |
| `contract_type` | STRING | |
| `party_a`, `party_b` | STRING | |
| `effective_date`, `expiry_date` | DATE | |
| `status` | STRING | |
| `tenant_id` | STRING | 行レベルセキュリティ用 |
| `contract_name_embedding` | VECTOR | **ベクトルインデックス対象** |

### 3.4 App層スキーマ2: `app_contracts_for_indexing`（条項参照用）

| カラム名 | 型 | 説明 |
|---|---|---|
| `contract_num` | STRING | |
| `contract_id` | STRING | |
| `contract_name` | STRING | |
| `contract_type` | STRING | |
| `clause_summary` | STRING | `COALESCE(clause_title, SUBSTR(first_clause_text, 1, 40))` で動的生成 |
| `content` | STRING | |
| `unique_anchor` | STRING | |
| `anchor` | STRING | |
| `effective_date`, `expiry_date` | DATE | |
| `status` | STRING | |
| `tenant_id` | STRING | |

---

## 4. データ取込みパイプライン

### 4.1 lawsy-custom-bq との差分

```
lawsy-custom-bq:  e-Gov XML → itertext() → チャンク
Delight契約書RAG: PDF/DOCX → テキスト抽出 → 条項パーサー → チャンク
```

### 4.2 テキスト抽出（新規実装）

```python
# preprocess/extract_contract.py（新規作成）
from pypdf import PdfReader
import docx

def extract_text(file_path: str) -> str:
    """PDF/DOCX/TXTからテキストを抽出する"""
    suffix = file_path.rsplit(".", 1)[-1].lower()
    if suffix == "pdf":
        reader = PdfReader(file_path)
        return "\n".join(page.extract_text() for page in reader.pages)
    elif suffix == "docx":
        doc = docx.Document(file_path)
        return "\n".join(para.text for para in doc.paragraphs)
    else:
        with open(file_path, "r", encoding="utf-8") as f:
            return f.read()
```

### 4.3 条項チャンク化（lawsy-custom-bq の Article チャンク化を参考）

法令XMLの `<Article>` 単位チャンク化と同様の発想で、正規表現による条項分割。

```python
import re

# 日本語契約書の典型的な条項パターン
ARTICLE_PATTERN = re.compile(
    r"(第\s*\d+\s*条(?:\s*[（(][^）)]*[）)])?\s*[\n\r])",
    re.MULTILINE
)

def chunk_contract(text: str, contract_meta: dict) -> list[dict]:
    """契約書テキストを条項単位にチャンク化する"""
    chunks = []
    # 条項境界で分割
    splits = ARTICLE_PATTERN.split(text)
    article_num = 0
    for i, segment in enumerate(splits):
        if ARTICLE_PATTERN.match(segment):
            article_num += 1
            current_title = segment.strip()
        elif segment.strip():
            chunk = {
                **contract_meta,
                "clause_title": current_title,
                "content": segment.strip(),
                "unique_anchor": f"Article_{article_num}",
                "anchor": f"第{article_num}条",
                "first_clause_text": segment.strip()[:200],
            }
            chunks.append(chunk)
    return chunks
```

### 4.4 BQ ロード→DWH→App層再構築フロー

lawsy-custom-bq の `run_entire_pipeline.sh` を以下のように変更:

```bash
# preprocess/run_contract_pipeline.sh
#!/bin/bash
set -e

PROJECT_ID=$1
DATASET_ID=$2
CONTRACT_FILES_DIR=$3
GCS_BUCKET=$4
TENANT_ID=$5   # 新規追加
DATE_TAG=$(date +%Y%m%d)

# 1. テキスト抽出 & チャンク化
python preprocess/load_to_bq.py \
  --project=$PROJECT_ID \
  --dataset=$DATASET_ID \
  --contracts_dir=$CONTRACT_FILES_DIR \
  --gcs_bucket=$GCS_BUCKET \
  --tenant_id=$TENANT_ID \
  --date_tag=$DATE_TAG

# 2. DWH層更新
bq query --use_legacy_sql=false < preprocess/sql/01_update_dwh.sql

# 3. App層再構築（ベクトルインデックス含む）
bq query --use_legacy_sql=false < preprocess/sql/02_rebuild_app_layer.sql
```

---

## 5. 検索フロー（API処理パイプライン）

### 5.1 lawsy-custom-bq との比較

| ステップ | lawsy-custom-bq | Delight契約書RAG | 変更点 |
|---|---|---|---|
| 1. 文書名推定 | Web grounding + 3段階フォールバック | BQ 全文検索 + 直接入力 | Web grounding 削除（機密文書のため） |
| 2. 並列検索 | BQ検索 + Web検索 + URL取得 | BQ検索のみ（＋オプション: 期限フィルタ） | Web検索削除 |
| 3. 条項選択 | AI で関連条項選択（最大100件→絞込） | 変更なし | テナントIDフィルタ追加 |
| 4. レポート生成 | 6パターン自動選択 | 6パターン変更（契約書向け） | プロンプト変更 |
| 5. 後処理 | 引用リンク化 + Mermaid sanitize | 変更なし | e-Gov URL → 社内URL |

### 5.2 処理フロー詳細

```mermaid
flowchart TB
    A[クエリ受信] --> B{クエリ内に\n契約書名あり?}
    B -- Yes --> C[直接BQ検索\ncontract_nameベクトル検索]
    B -- No --> D[クエリから\n契約種別・当事者を抽出]
    D --> C
    C --> E[tenant_idフィルタ適用\nBQ条項取得]
    E --> F[AI 関連条項選択]
    F --> G[100k文字超判定\nsummary / full text 切替]
    G --> H[レポート生成\n6パターン自動選択]
    H --> I[引用フィルタリング\n後処理]
    I --> J[Markdownレポート返却]
```

### 5.3 BQ 検索クエリ（lawsy-custom-bq の `search_by_law_names` 相当）

```sql
-- retrieval_bq.py の search_by_contract_names に相当
SELECT
    base.contract_num,
    base.contract_name,
    base.contract_type,
    base.effective_date,
    base.expiry_date,
    base.status,
    distance AS score
FROM
    VECTOR_SEARCH(
        -- tenant_id フィルタで行レベルセキュリティ
        (SELECT * FROM `{project}.{dataset}.app_contracts_master`
         WHERE tenant_id = @tenant_id
           AND status = 'active'),  -- 有効契約のみ
        'contract_name_embedding',
        (
            SELECT ml_generate_embedding_result
            FROM ML.GENERATE_EMBEDDING(
                MODEL `{project}.{dataset}.embedding_model`,
                (SELECT * FROM UNNEST(@query_terms) AS content)
            )
        ),
        top_k => 10,
        distance_type => 'COSINE'
    )
ORDER BY distance ASC
```

---

## 6. レポート生成プロンプト（lawsy-custom-bq の prompts.py を移植）

### 6.1 6パターン定義（法令型→契約書型への対応）

| lawsy-custom-bq | Delight契約書RAG | 典型クエリ例 |
|---|---|---|
| 定義確認型 | **用語定義型** | 「この契約における『秘密情報』の定義は?」 |
| 手続き確認型 | **義務・手続き確認型** | 「解約通知はいつまでに行う必要があるか?」 |
| 比較検討型 | **契約比較型** | 「2社のNDAの秘密保持期間を比較して」 |
| 解釈適用型 | **リスク解釈型** | 「この免責条項はシステム障害に適用されるか?」 |
| 政策研究型 | **期限・更新管理型** | 「3ヶ月以内に更新期限を迎える契約の一覧と対応方針を教えて」 |
| 包括分析型 | **包括リスク分析型** | 「このSES契約の全体的なリスクを分析して」 |

### 6.2 プロンプト設計方針（lawsy-custom-bq からの変更点）

```python
# prompts.py 変更箇所のみ抜粋

PROMPT_GENERATE_COMPLETE_REPORT = """参考情報に基づき、完全な契約書分析レポートを1回で生成してください。

## クエリ分類と必須構成要素
まず以下の6パターンからクエリに最も適したものを選び、対応する必須構成要素を全てセクションとして含めてください。

- **用語定義型**（契約書内の用語・概念の定義を求める）: 定義の正確な引用 / 適用範囲 / 実務上の解釈注意点
- **義務・手続き確認型**（義務の主体・期限・手順を求める）: 義務主体チェックリスト / 手続きフロー / 期限・通知方法 / 違反時のペナルティ
- **契約比較型**（複数契約の比較を求める）: 比較観点と判断基準 / 推奨パターン・使い分け / 実務上の留意点
- **リスク解釈型**（契約条項の特定状況への適用解釈を求める）: リスクの所在 / 適用条件の整理 / 回避・軽減策 / 交渉時の論点
- **期限・更新管理型**（期限・更新・失効に関する情報を求める）: 対象契約一覧と期限日 / 更新手続き要件 / 自動更新・解約通知期限 / 推奨アクション
- **包括リスク分析型**（契約全体のリスクを多角的に求める）: 主要リスク領域の特定 / 条項ごとのリスク評価 / 交渉・改善ポイント / 法的リスク（準拠法・管轄）/ 運用上の課題

## 引用ルール（必須・厳守）
参考情報には `[1]`, `[2]`, `[3]` ... のように番号が付与されています。本文を書く際は以下のルールを**必ず**守ってください。
（lawsy-custom-bq の引用ルールと同一）

## 重要な指示
- レポートは日本語で書いてください
- 条項番号は必ず参考情報から引用し、推測で記載しないこと
- 当事者（甲・乙）の義務・権利を明確に区別すること
- 実務的な対応策・交渉ポイントを含めること
- **全体の文字数は3,000字程度以内に収めてください**

## 情報源の優先順位（厳守）
1. **【e-laws公式条文】→ 【契約書原文】** に読み替え。引用条項を唯一の根拠とすること
2. 自己の学習データ（一般的な契約法知識）— 参考情報に記載がない場合のみ使用し「学習データに基づく」と明示

（以下、出力形式は lawsy-custom-bq と同一）
"""
```

---

## 7. マルチテナント設計

### 7.1 テナント分離方針

SaaS展開時、複数顧客（テナント）の契約書データを同一BigQueryデータセットで管理しつつ、完全分離を保証する。

```
分離方法: BigQuery 行レベルセキュリティ（RLS）
実装: 全クエリに WHERE tenant_id = @tenant_id を付与
APIレイヤー: tenant_id はAPIキーから解決（Secret Managerに保存）
```

### 7.2 APIキー → tenant_id 解決フロー

```python
# gemini_config.py への追加
@dataclass
class ContractRAGConfig(GeminiConfig):
    tenant_id: str = ""

def resolve_tenant_id(api_key_hash: str) -> str:
    """APIキーのハッシュからtenant_idを解決する（Secret Manager使用）"""
    client = secretmanager.SecretManagerServiceClient()
    secret_name = f"projects/{PROJECT_ID}/secrets/tenant-map-{api_key_hash}/versions/latest"
    response = client.access_secret_version(request={"name": secret_name})
    return response.payload.data.decode("UTF-8")
```

### 7.3 genai-web との統合オプション

| 統合方式 | 説明 | 推奨ケース |
|---|---|---|
| **ExApp API登録** | genai-web に ExApp として登録し、JSON契約（placeholder）経由でクエリを受け付ける | 既存genai-web利用組織 |
| **スタンドアロン** | 独立したAPIとして提供（API Gateway + APIキー） | 新規SaaSとして展開 |
| **ハイブリッド** | 社内はExApp、外部顧客はスタンドアロン | Delight自社利用 + SaaS |

---

## 8. インフラ構成（Terraform）

### 8.1 lawsy-custom-bq からの変更箇所

```hcl
# envs/sample/locals.tf 変更点のみ

locals {
  project_id     = "your-gcp-project-id"
  project_number = "your-project-number"
  dataset_id     = "contract_rag"  # e_laws_search から変更

  # テナント設定（新規追加）
  tenant_configs = {
    "delight-internal" = {
      tenant_id = "delight-internal"
      allowed_ip_addresses = ["xxx.xxx.xxx.xxx/32"]
    }
  }

  # Cloud Storage バケット（原本保管用・新規追加）
  contract_storage_bucket = "delight-contracts-original"

  gemini_settings = {
    inference_project_id         = "your-project-id"
    inference_location           = "asia-northeast1"
    model_id                     = "gemini-2.5-flash"
    generation_temperature        = "0.0"
    generation_max_output_tokens  = "65535"
    generation_top_p              = "0.95"
    generation_top_k              = "40"
    generation_candidate_count    = "1"
    generation_system_instruction = ""
  }
}
```

### 8.2 追加Terraformリソース

```hcl
# modules/contract_storage/main.tf（新規）

# 契約書原本ストレージ
resource "google_storage_bucket" "contracts" {
  name                        = var.contract_storage_bucket
  location                    = "ASIA-NORTHEAST1"
  uniform_bucket_level_access = true

  # 原本の誤削除防止
  retention_policy {
    retention_period = 157680000  # 5年 (秒)
  }

  lifecycle_rule {
    condition { age = 365 }
    action { type = "SetStorageClass"; storage_class = "NEARLINE" }
  }
}

# Secret Manager（APIキー → tenant_id マッピング）
resource "google_secret_manager_secret" "tenant_map" {
  for_each  = var.tenant_configs
  secret_id = "tenant-map-${each.key}"
  project   = var.project_id

  replication {
    auto {}
  }
}
```

---

## 9. コスト試算

### 9.1 前提（中規模SES企業想定）

- 格納契約書数: 500件
- 平均条項数: 30条 / 契約書
- 総チャンク数: 15,000 チャンク
- 月次クエリ数: 1,000 クエリ

### 9.2 コスト見積もり

| 項目 | 単価 | 月次コスト（概算） |
|---|---|---|
| BigQuery ストレージ | $0.02/GB/月 | ~$0.10（15k行 × 平均1KB = 15MB） |
| BigQuery クエリ | $0.20/TB | ~$0.02/月（小規模クエリ） |
| BQML Vector Index | $0.04/GB/月 | ~$0.05（768dim × 15k = 约45MB） |
| Vertex AI Embedding 生成 | $0.0001/1k chars（初回のみ） | $0.45（初回セットアップ時） |
| Gemini 2.5 Flash | $0.075/1M入力トークン | ~$3.75/月（1クエリ約5kトークン × 1000） |
| Cloud Functions | $0.40/1M呼び出し | ~$0.04（1k呼び出し） |
| Cloud Storage | $0.02/GB/月 | ~$0.10（PDF原本保管） |
| **合計** | | **~$5/月（初期セットアップ除く）** |

月5万円以下（判断基準）を大幅に下回る。スケールしても月数千円〜数万円レベル。

---

## 10. lawsy-custom-bq との差分まとめ

### 10.1 削除・不要になるもの

| 要素 | lawsy-custom-bq | Delight契約書RAG |
|---|---|---|
| e-Gov XML パーサー | `load_to_bq.py`（XML用） | PDF/DOCX パーサーに置換 |
| Web grounding | `_estimate_law_names` で利用 | 削除（機密文書のため外部検索不可） |
| 施行令・施行規則補完 | `_expand_law_names_with_ordinances` | 削除（契約書に適用不可） |
| Web grounding リダイレクト解決 | `gemini_helpers.resolve_redirect_web_hits` | 削除 |
| e-Gov URL 生成 | `laws.e-gov.go.jp` URL | 社内ドキュメントURLまたはGCS URLに変更 |

### 10.2 追加・変更が必要なもの

| 要素 | 変更内容 |
|---|---|
| BQスキーマ | law系フィールド → contract系フィールド（tenant_id追加） |
| `retrieval_bq.py` | `search_by_law_names` → `search_by_contract_names`（tenant_idフィルタ追加） |
| `prompts.py` | 6パターンを契約書向けに書き換え |
| `gemini_config.py` | `bq_dataset_id` → `contract_rag`、`tenant_id` フィールド追加 |
| `main.py` | tenant_idヘッダー読み取り追加 |
| `law_report_pipeline.py` | `_estimate_law_names` 削除 → `_search_contract_names`（BQのみ）に置換 |
| SQL (01_update_dwh.sql) | テーブル名・フィールド名変更 |
| SQL (02_rebuild_app_layer.sql) | テーブル名変更・tenant_idインデックス追加 |
| Terraform | Cloud Storage原本バケット追加、Secret Manager追加 |

### 10.3 そのまま流用できるもの

- `gemini_helpers.py`（API通信部分）
- `genai_util.py`
- `report_utils.py`（引用リンク化・Mermaid sanitize）
- `schemas.py`（RequestBody/ResponseBody）
- `modules/api/main.tf`（Cloud Functions + API Gateway）
- `modules/genai_api_key/`（APIキー管理）
- 6パターンレポート選択ロジック（プロンプト内容のみ変更）
- 100k文字超の大容量処理ロジック（大規模契約書に適用）
- 引用フィルタリング（`_filter_references_by_citations`）

---

## 11. 実装ロードマップ

### フェーズ1: PoC（2週間）

**目標**: 社内SES契約10件でクエリが通ることを確認

1. lawsy-custom-bq をforkしてリポジトリ作成
2. `preprocess/extract_contract.py` を実装（pypdf + python-docx）
3. BQスキーマをcontract系に変更（SQLファイル修正）
4. `prompts.py` を契約書向け6パターンに書き換え
5. `retrieval_bq.py` にtenant_idフィルタ追加
6. 社内SES契約10件を手動投入してE2Eテスト

**使用ツール**: Terraform（既存）、pypdf、python-docx

### フェーズ2: 社内運用（1ヶ月）

**目標**: 自社の全契約書を格納し、法務・営業が日常利用

1. CI/CDパイプライン構築（新規契約書アップロード → 自動BQ投入）
2. genai-web ExApp として登録（源内フロントエンドで利用可能に）
3. 利用ログ・コスト監視設定
4. フィードバック収集・プロンプト改善

### フェーズ3: SaaS化（3ヶ月後）

**目標**: 顧客企業5社に提供開始

1. マルチテナント分離の本格実装（Secret Manager + RLS）
2. 契約書アップロードUI（genai-webのファイルアップロード機能活用）
3. 期限アラート機能（Cloud Scheduler + Pub/Sub）
4. 料金体系設計（クエリ数 or 格納契約書数で課金）

---

## 12. 技術リスクと対策

| リスク | 内容 | 対策 |
|---|---|---|
| **PDF解析精度** | スキャンPDF・複雑レイアウトで条項抽出が失敗する | OCR対応（Cloud Vision API）または人手補正フローを追加 |
| **条項分割精度** | 正規表現で条項境界を見誤る | 社内契約書の実サンプルでパーサーをテスト調整。Geminiによる構造化抽出をフォールバックとして検討 |
| **100k文字超の長大契約** | 多数の別表・付属書を含む契約で全文投入不可 | lawsy-custom-bq の summary-only モードをそのまま適用（`is_summary_only` フラグ） |
| **機密データのGCP送信** | 顧客契約書をVertex AIに送信することへの懸念 | GCP Data Residency（asia-northeast1固定）+ 顧客同意取得 + VPC Service Controls検討 |
| **テナント分離の抜け漏れ** | tenant_idフィルタの実装漏れによるデータ混入 | 全BQクエリに `assert_tenant_id` デコレータを付与し、フィルタ未付与はエラーとする |
| **Gemini レート制限** | 1社集中利用時にVertex AI API上限に到達 | Cloud Functionsのmax_instance_request_concurrencyで制御（現状: 12）。必要に応じてQuota引き上げ申請 |

---

## 13. Delight事業への貢献ポイント

| ポイント | 内容 |
|---|---|
| **SES事業の効率化** | 1,000件超の契約書から「解約通知期限」「ペナルティ条項」を秒速で抽出。法務コスト削減 |
| **AIネイティブ転換の実証** | lawsy-custom-bq（政府OSSの最優秀賞作品）を2週間でDelight向けに移植できる技術力を示す |
| **SaaS収益源の開拓** | 月5万円以下のランニングコストで顧客10社に提供すれば月100万円+の収益が見込める |
| **差別化要因** | 「BQ ML + Gemini + 3層データ設計」の組合せは既存の契約書管理SaaS（ContractS等）にはない高精度RAG基盤 |
| **技術負債ゼロ** | デジタル庁の実績ある設計をそのまま活用するため、アーキテクチャリスクが低い |
