# 源内（GenAI）調査 — 全成果物サマリー

> **対象**: Delight株式会社 社内共有用  
> **作成日**: 2026-04-27  
> **目的**: デジタル庁OSSのGenAI（源内）を調査し、Delight SES事業のAIネイティブ転換に使える知見・設計書・PoC計画をまとめた成果物の全体像

---

## 1. 何をやったか（3行まとめ）

デジタル庁がOSS公開した「ガバメントAI 源内（GenAI）」の2つのリポジトリ（`genai-web` / `genai-ai-api`）を完全に読み解き、Delightが同じ技術スタックでSES業務AIアプリを作るための設計書・API仕様・ロードマップを7本作成した。追加開発コストなしに流用できる実証済みパターンを特定し、最短2週間でPoCを動かせる具体的な実装計画まで落とし込んだ。

---

## 2. 成果物一覧

| # | ファイル | 内容 | 読むべき人 |
|---|---------|------|-----------|
| 01 | [01_genai-web-architecture.md](./01_genai-web-architecture.md) | 源内フロントエンド（genai-web）の全体アーキテクチャ。AWS構成・モノレポ設計・AIアプリ実行フロー | エンジニア・アーキテクト |
| 02 | [02_genai-ai-api-templates.md](./02_genai-ai-api-templates.md) | AWS/Azure/GCP 3クラウドのAI APIテンプレート比較・技術スタック詳細 | エンジニア・クラウド担当 |
| 03 | [03_json-contract-spec.md](./03_json-contract-spec.md) | 源内の核心技術「JSON契約（placeholder）」の完全仕様。UIとAI APIを繋ぐプロトコル | 全エンジニア（必読） |
| 04 | [04_auth-and-multitenancy.md](./04_auth-and-multitenancy.md) | Cognito + SAML + DynamoDB によるマルチテナント認証設計の詳細 | バックエンドエンジニア・セキュリティ担当 |
| 05 | [05_contract-rag-design.md](./05_contract-rag-design.md) | GCP BigQuery RAGをSES契約書管理に転用する設計書（PoCから SaaS化まで） | エンジニア・山中CEO |
| 06 | [06_delight-ai-app-roadmap.md](./06_delight-ai-app-roadmap.md) | Delight向け6ヶ月AIアプリ優先開発ロードマップ（短期3件・中期3件） | 全メンバー（最重要） |
| 07 | [07_delight-aiapp-api-spec.md](./07_delight-aiapp-api-spec.md) | SES業務特化AIアプリ4本のAPI仕様書（実装すぐ始められる粒度） | 開発担当エンジニア |

---

## 3. 源内（GenAI）とは何か

デジタル庁が開発・公開したAIアプリプラットフォーム。以下の特徴がある。

- **ノーコードでAIアプリを追加できる**: JSONを1本書くだけでUI・API連携・認証が自動で付く（「JSON契約」パターン）
- **マルチクラウド対応**: AWS・Azure・GCPのAI APIテンプレートがOSSで公開済み
- **エンタープライズ品質の認証**: SAML + Cognito + マルチテナント管理が実装済み
- **本番稼働実績あり**: 政府機関で使われている実証済みアーキテクチャ

**Delightにとっての意味**: 自前でゼロから作らずに、政府品質のAIアプリ基盤をそのまま流用できる。

---

## 4. 最重要発見：JSON契約パターン

源内の核心は `placeholder` と呼ばれるJSONフィールドで、**このJSONを書くだけで**：

1. フォームUIが自動生成される
2. 入力値のバリデーションが自動で動く
3. AI APIへのリクエストが組み立てられる
4. 同期・非同期の実行フローが切り替わる

```json
// この14行のJSONだけでAIアプリが1本完成する（簡略版）
{
  "components": [
    { "key": "engineer_name", "type": "text", "label": "氏名", "required": true },
    { "key": "primary_skills", "type": "textarea", "label": "スキル概要", "required": true }
  ],
  "config": { "max_payload_size": 1000000 }
}
```

→ **詳細**: [03_json-contract-spec.md](./03_json-contract-spec.md)

---

## 5. Delight向け優先アクション（6ヶ月ロードマップ）

### Phase 1：短期（〜2ヶ月）— 即ROIを取る

| 優先度 | AIアプリ | 期待効果 | 実装コスト |
|--------|---------|---------|-----------|
| ★★★ | **スキルシート・職務経歴書ジェネレーター** | エンジニア1人あたり2〜3時間/件 → 10分に短縮 | 2週間（PoC） |
| ★★☆ | **面談議事録 自動要約・スキル抽出** | 営業担当の議事録作業を90%削減 + スキルDB自動更新 | 3週間 |
| ★☆☆ | **顧客向け文書トンマナチェッカー** | 提案書の品質均一化・手戻り削減 | 1週間 |

### Phase 2：中期（3〜6ヶ月）— SaaS収益源を作る

| 優先度 | AIアプリ | 期待効果 | 実装コスト |
|--------|---------|---------|-----------|
| ★★★ | **契約書条項リスクチェッカー** | SaaS化で ARR 100万円/6ヶ月後目標 | 6週間 |
| ★★☆ | **過去案件・提案書ナレッジ検索RAG** | 営業勝率 +10〜20% | 4週間 |
| ★☆☆ | **SES要員マッチングAI（収益性予測付き）** | 稼働率 +3〜5% | 6週間 |

**月次コスト削減試算**: Phase 1完了時点で **月20万円削減**（1,800時間/年の作業時間圧縮）  
**SaaS収益試算**: 12ヶ月後 **月次ARR 200〜500万円**（契約書チェッカー + マッチングAI）

→ **詳細**: [06_delight-ai-app-roadmap.md](./06_delight-ai-app-roadmap.md)

---

## 6. 実装するAIアプリのAPI仕様（完成済み）

`docs/07_delight-aiapp-api-spec.md` に以下4アプリのAPI仕様書が完成している。エンジニアはこのまま実装を開始できる。

| アプリ | 実行方式 | 出力形式 | 核心機能 |
|--------|---------|---------|---------|
| App-1: スキルシート生成 | 非同期（PDF生成） | PDF artifact | 顧客業種別トンマナ・英語版対応 |
| App-2: 面談議事録要約 | 同期 | 構造化JSON | スキルDB連携スキーマ定義済み |
| App-3: 要員マッチング | 非同期 | スコア+粗利計算 | 100点基準のスコアリング・雇用形態別収益試算 |
| App-4: 稼働報告ヘルパー | 同期 | テキスト+JSON | 自然言語入力→日次明細・経費表自動生成 |

→ **詳細**: [07_delight-aiapp-api-spec.md](./07_delight-aiapp-api-spec.md)

---

## 7. 技術選定の推奨

### 使う技術（流用可）

| 技術 | 用途 | 理由 |
|------|------|------|
| JSON契約（placeholder）パターン | AIアプリのUI-API繋ぎ | 源内で実証済み・ノーコード追加可能 |
| AWS CDK + Lambda + DynamoDB | バックエンド基盤 | 源内のCDKスタックをそのまま流用 |
| Amazon Cognito + SAML | 認証 | エンタープライズ品質・SAML対応でSaaS展開可能 |
| Claude API（Anthropic） | 推論エンジン | Delightの既存スタック・コスト優位 |

### 要注意点

- **GCP BigQuery RAG**（docs/05）はGCPアカウントが必要。Delight既存インフラがAWS/Azureなら移植コスト考慮が必要
- **PDF artifact生成**（App-1）はLambdaのコールドスタート遅延に注意。ECS Fargateへの移行も検討
- **SAML設定**はエンタープライズ顧客のIdP設定が必要で、SaaS展開時に調整コストが発生

---

## 8. 次にやること（優先順）

### 今すぐ動けること（1週間以内）

- [ ] **App-1（スキルシート生成）のPoC着手**: `docs/07` の仕様書を持ってエンジニアにアサイン。Claude API + Lambda + S3で最小構成から始める
- [ ] **スキルDBの設計**: App-2の議事録要約と連携するために、エンジニアのスキルをどこにどの形式で持つか決める（DynamoDB推奨）

### 1ヶ月以内

- [ ] **App-1のステージング動作確認**: 実際のエンジニア数名でテスト・フィードバック収集
- [ ] **App-2（議事録要約）着手**: App-1のスキルDB設計が固まり次第開始
- [ ] **genai-webの社内デプロイ検討**: 源内フロントエンドをそのまま使う場合、AWSアカウント・IAM設定が必要（`docs/01`参照）

### 3ヶ月以内

- [ ] **契約書RAG（docs/05）のPoC**: GCP BigQuery RAGをSES契約書に転用。社内10件程度の契約書でまず試す
- [ ] **SaaS収益化の具体設計**: App-3（マッチングAI）の外部販売モデル・価格設定を山中CEOと議論

---

## 9. リポジトリ・参照先

| 項目 | パス/URL |
|------|---------|
| 源内フロントエンド（clone済み） | `repos/genai-web/` |
| 源内AI APIテンプレート（clone済み） | `repos/genai-ai-api/` |
| 源内リサーチ一次資料 | `gennai_research.md` |
| デジタル庁 GitHub | https://github.com/digital-go-jp |

---

*このドキュメントは `docs/` 以下の各設計書のインデックスです。詳細は各ドキュメントを参照してください。*
