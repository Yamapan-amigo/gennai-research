# 源内 AI アプリ テンプレート技術調査

作成日: 2026-04-27  
対象リポジトリ: [digital-go-jp/genai-ai-api](https://github.com/digital-go-jp/genai-ai-api)

---

## 概要

`genai-ai-api` は、デジタル庁が中央省庁で実際に展開している「行政実務用 AI アプリ」のソースコードを公開したリポジトリ。  
ガバメントクラウドに採択された AWS / Azure / Google Cloud の各クラウドサービス向けに、それぞれ独立したテンプレートが収録されている。

### 公開テンプレート一覧

| クラウド | テンプレート | 用途 |
|---------|------------|------|
| AWS | `aws/query-expansion-rag` | クエリ拡張 RAG API の開発テンプレート |
| Azure | `azure/genai-azure` | LLM セルフデプロイの開発テンプレート |
| Google Cloud | `google-cloud/lawsy-custom-bq` | 法令条文検索・回答 AI アプリ |

---

## 1. AWS テンプレート: `query-expansion-rag`

### 概要

AWS CDK を用いて、Bedrock Knowledge Base を活用したクエリ拡張 RAG API をデプロイするテンプレート。  
設定ファイルを変えるだけで複数の RAG アプリケーションを並行デプロイできる設計になっている。  
AWS Prototyping Program が原型を開発し、デジタル庁が行政向けに改良・実運用を経て OSS 化。

### 技術スタック

| レイヤー | 技術 |
|--------|------|
| IaC | AWS CDK (TypeScript) |
| API | Amazon API Gateway + x-api-key 認証 |
| 推論ランタイム | AWS Lambda (Python) |
| AI モデル | Amazon Bedrock Converse API |
| ベクトル DB | Amazon Bedrock Knowledge Base + OpenSearch Serverless |
| データソース | Amazon S3 |
| セキュリティ | AWS KMS CMEK / AWS WAF (IP制限) |
| 設定管理 | TOML (アプリ別設定) + Zod スキーマ検証 |
| 使用モデル例 | Anthropic Claude Sonnet 系 / Amazon Nova Lite |

### アーキテクチャ

```
Client
  │ POST /invoke (x-api-key)
  ▼
API Gateway
  │
  ▼
RAG Lambda (Python)
  ├── クエリ拡張      → Bedrock Converse API
  ├── KB 検索 (×N)   → Bedrock Knowledge Base → OpenSearch Serverless ← S3
  ├── 関連性評価      → Bedrock Converse API
  └── 回答生成        → Bedrock Converse API
```

### CDK スタック構成

| スタック | 役割 |
|---------|------|
| `SharedCmekStack` | 複数 RAG API が共有する KMS キー |
| `RagKnowledgeBaseStack` | Knowledge Base + OpenSearch Serverless Collection |
| `RagLambdaApiStack` | API Gateway + Lambda 本体 |
| `ApiWafStack` | WAF (IP アドレス制限) |
| `SwitchRoleStack` | IAM Switch Role 管理 |

### RAG 処理フロー（Lambda 内部）

1. **クエリ拡張**: ユーザー質問から n 個のサブクエリを生成（デフォルト n=3）
2. **KB 検索**: 各サブクエリで Knowledge Base を `RetrieveAndGenerate`
3. **関連性評価**: 取得ドキュメントの関連度スコアリング
4. **回答生成**: 選別されたコンテキストを使いモデルが日本語回答を生成

### 設定階層（3層構造）

```
cdk.json                 # デプロイするアプリ名リスト
  └─ parameter.ts        # 環境差分 (-dev / -stg / -prd)
       └─ config/apps/*.toml  # アプリ個別設定（モデル・プロンプト等）
```

設定例（`config/apps/qerag.toml` より）:
```toml
[answer_generation]
modelId = "jp.anthropic.claude-sonnet-4-5-20250929-v1:0"
temperature = 0.1

[query_expansion]
modelId = "jp.amazon.nova-2-lite-v1:0"
```

### 暗号化方針

- **個別 CMEK 方式**: RAG API ごとに独自 KMS キーを持ち、データ削除時はキー削除で復元不能化できる
- **共通 CMEK 方式**: 複数 API で KMS キーを共有。OpenSearch Serverless の OCU（容量単位）コストを節約できる
- S3・OpenSearch Collection・CloudWatch Logs を同一キーで暗号化、キーローテーション自動有効化

### デプロイ

```bash
npm ci
cdk bootstrap
cdk deploy --all -c env=-prd
```

前提: AWS CLI / Node.js v22 / AWS CDK

### API 仕様（抜粋）

```
POST /invoke
Header: x-api-key: <APIキー>
Body: {
  "inputs": {
    "question": "フレックスタイム制について教えてください。",
    "n_queries": 3,
    "output_in_detail": false
  }
}
```

---

## 2. Azure テンプレート: `genai-azure`

### 概要

vLLM 対応の Hugging Face モデルや Azure OpenAI を Microsoft Azure 上にホスティングし、API として提供するテンプレート。  
PLaMo 翻訳モデルの実装例を同梱しているが、vLLM サポート対応モデルであれば任意モデルに差し替え可能。  
Azure Developer CLI (azd) を使って Infrastructure as Code とアプリデプロイを一括実施できる。

### 技術スタック

| レイヤー | 技術 |
|--------|------|
| IaC | Azure Developer CLI (azd) + Bicep |
| API ゲートウェイ | Azure API Management (APIM) |
| ロードバランサー | Azure Application Gateway (APGW) + WAF |
| 推論サーバー | VMSS (GPU VM) + vLLM コンテナ (`vllm/vllm-openai`) |
| スケジュール管理 | Azure Automation (VM 起動/停止 Runbook) |
| サーバーレス | Azure Functions |
| AI モデル (OpenAI) | Azure OpenAI Service (GPT-4o 等) |
| 監視 | Azure Monitor / Application Insights / Log Analytics |
| 使用モデル例 | pfnet/plamo-2-translate (vLLM) / GPT-4o (Azure OpenAI) |

### アーキテクチャ

```
Client
  │ POST (x-api-key)
  ▼
Azure API Management (APIM)
  │ 接続元IP制限 / APIキー認証 / ルーティング
  ▼ (VNet 内プライベート通信)
Azure Application Gateway (APGW)
  │ WAF / APIM Secret Header 検証 / 負荷分散
  ├── vLLM 系 API → VMSS (GPU VM) + vLLM コンテナ
  │                  ↑ Azure Automation でスケジュール起動/停止
  └── OpenAI 系 API → Azure Functions
                        └── Azure OpenAI (プライベートエンドポイント)
```

### 提供 API 群（3種類）

#### 1. vLLM API
Hugging Face モデルをホスティングした推論エンドポイント。

| モード | `enablePlamoCustomApiTransform` | 動作 |
|--------|--------------------------------|------|
| 変換モード | `true` | Plamo翻訳専用フォーマット（Jp2En / En2Jp）に変換 |
| パススルーモード | `false` | OpenAI互換API をそのまま転送 |

エンドポイント: `POST {APIM_URL}/vllm/v1/completions`

#### 2. Azure OpenAI 直接 API
Azure OpenAI への OpenAI 互換プロキシ。

- Chat Completions: `POST {APIM_URL}/openai/v1/chat/completions`
- Responses API: `POST {APIM_URL}/openai/v1/responses`（構造化出力対応）

#### 3. Code Interpreter API
Azure Functions が Azure OpenAI の Code Interpreter をオーケストレートし、Excel/CSV データを分析・可視化して返す。

エンドポイント: `POST {APIM_URL}/code-interpreter/responses`  
レスポンス: テキスト分析結果 + Base64 グラフ画像

### 主要パラメータ（`infra/main.parameters.json`）

| パラメータ | 説明 |
|-----------|------|
| `deployVllmSupportModel` | vLLM API のデプロイ有無 |
| `vllmModelName` | Hugging Face モデル名（例: `pfnet/plamo-2-translate`） |
| `vmssSku` | GPU VM サイズ（例: `Standard_NC24ads_A100_v4`） |
| `useSpot` | スポット VM 使用有無（開発=true でコスト削減） |
| `deployCodeInterpreter` | Code Interpreter API のデプロイ有無 |
| `deployOpenAiDirect` | Azure OpenAI 直接 API のデプロイ有無 |
| `enableGenAiIoLogging` | 入出力ログの Log Analytics 保存有無 |
| `apiAllowedSourceIps` | APIM アクセス許可 IP リスト |

### デプロイ

```bash
# 環境のみデプロイ (Code Interpreter なし)
azd provision

# 環境 + アプリまとめてデプロイ (Code Interpreter あり)
azd up
```

前提: Azure Developer CLI / Azure CLI

### セキュリティ設計

- 外部通信は APIM の単一エンドポイントに集約
- APGW は APIM からのリクエスト（`x-apim-secret` ヘッダー検証）のみ受け付ける
- Azure OpenAI への通信はプライベートエンドポイント経由（閉域）
- IP アドレス制限を APIM と OpenAI の両レイヤーで設定可能
- 生成 AI 入出力ログを Log Analytics に保存可能

---

## 3. Google Cloud テンプレート: `lawsy-custom-bq`

### 概要

法令に関する質問を受け付け、BigQuery ML のベクトル検索と Gemini を組み合わせて最新の日本法令（e-Gov）を参照・回答する AI アプリ。  
デジタル庁の「法令 × デジタル ハッカソン 2025 最優秀賞」作品「Lawsy」をベースに、ガバメントクラウド対応・AI 性能向上・行政官フィードバックを経て全面刷新。  
インフラは Terraform で完全 IaC 化されている。

### 技術スタック

| レイヤー | 技術 |
|--------|------|
| IaC | Terraform |
| API | Google Cloud API Gateway + API キー認証 |
| バックエンド | Python / Google Cloud Functions (gen2) |
| AI モデル | Vertex AI / Gemini 2.5 Flash |
| 検索 | BigQuery ML ベクトル検索 + Vertex AI Embedding |
| Web 検索 | Gemini Web Grounding |
| データ格納 | BigQuery (3層: Source / DWH / App) |
| 前処理 | Python パイプライン + BigQuery SQL |
| データソース | e-Gov 法令 API (日本の法令 XML) |

### アーキテクチャ

```
HTTP リクエスト (x-api-key)
  ▼
API Gateway
  ▼
Cloud Functions (Python)
  ├── Step1: 法令名推定
  │     └─ Gemini Web Grounding (3段階フォールバック)
  │
  ├── Step2: 並列実行
  │     ├─ BigQuery ML ベクトル検索 → 条文取得
  │     ├─ Web 検索 + redirect 解決
  │     └─ クエリ URL 取得 (URL 含む場合)
  │
  ├── Step3: レポート生成
  │     └─ Gemini 2.5 Flash (6パターンから構造自動選択)
  │
  └── Step4: 後処理
        └─ 出典フィルタリング / Mermaid sanitize / 引用リンク化
  ▼
HTTP レスポンス (Markdown 形式)
```

### データ 3 層構造

| 層 | 役割 |
|----|-----|
| Source 層 | e-Gov からダウンロードした生の法令 XML |
| DWH 層 | 全バージョンの履歴データ（BigQuery） |
| App 層 | API 用の最新データ + ベクトルインデックス（BigQuery ML） |

### レポート 6 パターン（質問意図に応じて自動選択）

| パターン | 例 |
|---------|---|
| 定義確認型 | 「○○法における『△△』の定義は？」 |
| 手続き確認型 | 「行政手続きのデジタル化で本人確認はどう行われるか？」 |
| 比較検討型 | 「個人情報保護法と行政機関個人情報保護法の違いは？」 |
| 解釈適用型 | 「個人情報保護法第27条はどう解釈されるか？」 |
| 政策研究型 | 「地方自治体の DX 推進に関する法的課題は？」 |
| 包括分析型 | 「デジタル・ガバメント政策を包括的に分析して」 |

### 法令検索の設計思想

従来の RAG（チャンキング + ベクトル検索）ではなく、**法令名ベース検索 + 全文 LLM 入力**を採用。

- 理由1: 法令条文に「前項」「次項」等の相対表記が多く、チャンキングすると意味が壊れる
- 理由2: Gemini の長いコンテキストウィンドウにより法令全文を入力できる
- 理由3: AI に法令名を推定させる方がベクトル検索よりも精度が高い（Web Grounding との組み合わせで最新知識も補完）

### SafetySettings の扱い

Gemini の `SafetySettings` を全項目 `BLOCK_NONE` に設定。  
理由: 法令条文には危険行為・差別的表現の「禁止規定」が多く含まれ、安全フィルターが誤判定して正当な法令情報が欠落するため。  
ガードレールはシステムプロンプト (`prompts.py`) で実装。

### デプロイ

```bash
# 1. 法令 XML データを取得 (e-Gov)
# 2. BigQuery 事前準備 (自動パイプライン)
./preprocess/run_entire_pipeline.sh <project_id> <dataset_id> ...

# 3. Terraform デプロイ
cp -r envs/sample envs/my-env
# envs/my-env/locals.tf を編集
cd envs/my-env
terraform init && terraform apply
```

前提: Terraform / Google Cloud SDK / BigQuery + Vertex AI の有効化

### API 仕様

```
POST {Gateway_URL}
Header: x-api-key: <APIキー>
Body: {
  "inputs": {
    "input_text": "デジタル社会形成基本法における「デジタル社会」の定義を教えてください"
  }
}
Response: Markdown 形式のレポート（法的根拠・引用リンク付き）
```

---

## テンプレート比較まとめ

| 観点 | AWS (query-expansion-rag) | Azure (genai-azure) | Google Cloud (lawsy-custom-bq) |
|-----|--------------------------|---------------------|-------------------------------|
| **主な用途** | 汎用 RAG テンプレート | LLM セルフホスト + OpenAI プロキシ | 法令検索・回答専用 |
| **IaC** | AWS CDK (TypeScript) | Azure Developer CLI + Bicep | Terraform |
| **推論ランタイム** | Lambda (Python) | VMSS + vLLM / Azure Functions | Cloud Functions (Python) |
| **AI** | Bedrock (Claude / Nova) | vLLM (Hugging Face) + Azure OpenAI | Gemini 2.5 Flash (Vertex AI) |
| **ベクトル検索** | OpenSearch Serverless | なし | BigQuery ML |
| **認証** | API Gateway x-api-key | APIM サブスクリプションキー | API Gateway x-api-key |
| **IP 制限** | WAF | APIM ポリシー | API Gateway + Terraform |
| **暗号化** | KMS CMEK (個別/共通) | Azure 標準 | GCP 標準 |
| **スケーラビリティ** | Lambda (自動) | VMSS (手動スケール) | Cloud Functions (自動) |
| **カスタマイズ性** | TOML 設定ファイルで多アプリ並行 | モデル・API の有無をパラメータ制御 | Terraform locals で設定管理 |
| **コスト特性** | Bedrock 従量課金 | GPU VM が高コスト（スポット活用推奨） | BQ ML + Vertex AI 従量課金 |

---

## Delight 株式会社向け活用ポイント

### 即活用可能なテンプレート

1. **AWS query-expansion-rag**  
   - SES 顧客（官公庁・大企業）向けの行政実務 RAG PoC として最も転用しやすい
   - TOML ファイルを書き換えるだけで複数業務ドメイン（人事・法務・調達等）に対応できる
   - Bedrock 上で Claude Sonnet / Nova Lite の切り替えが設定一行で可能

2. **Google Cloud lawsy-custom-bq**  
   - 法規制対応が必要な業界（製造・金融・医療）向け「社内規程・規制文書 RAG」として応用できる
   - 「全文 LLM 入力」設計は一般的な長文社内ドキュメントにも有効
   - Terraform IaC は顧客環境への納品・再現性が高い

3. **Azure genai-azure**  
   - Azure Active Directory が既存環境のある官公庁・大手企業向け
   - OSS モデル（PLaMo・Llama 系）のセルフホストが求められる機密度の高い案件に活用可能
   - Code Interpreter API は Excel データ分析の自動化デモとして訴求力が高い

### 技術リスク・注意点

| リスク | 内容 |
|-------|------|
| GPU VM コスト (Azure) | `Standard_NC24ads_A100_v4` は高コスト。PoC は必ずスポット VM + スケジュール停止を設定する |
| OpenSearch Serverless OCU (AWS) | 最低 2 OCU から課金。複数 RAG を共通 CMEK でまとめることでコスト削減可能 |
| BigQuery ML 埋め込みコスト (GCP) | 法令全文データの初期ロードは Vertex AI Embedding の呼び出しコストがかかる |
| Gemini SafetySettings | `BLOCK_NONE` 設定はコンプライアンス観点での社内承認が必要 |
| PLaMo ライセンス | `plamo-community-license` の確認が必要（商用利用条件に注意） |
