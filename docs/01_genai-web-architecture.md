# genai-web アーキテクチャ概要

> 作成日: 2026-04-27
> 対象リポジトリ: `repos/genai-web` (digital-go-jp/genai-web)

---

## 1. システム概要

**源内 Web（GenAI Web）** は、デジタル庁が開発・OSSとして公開している生成AI利活用基盤の「AIインターフェース」レイヤーです。

- AWS OSSの [Generative AI Use Cases (GenU)](https://github.com/aws-samples/generative-ai-use-cases) をベースに大規模改修
- 行政職員が業務特化の生成AIアプリを安全・迅速に利用できる環境を提供
- AIロジック本体は別リポジトリ [`genai-ai-api`](https://github.com/digital-go-jp/genai-ai-api) で管理（マイクロサービス分離）

### 主要な追加機能（GenUからの差分）

| 機能 | 説明 |
|------|------|
| チーム管理 | 組織単位でユーザーとAIアプリを管理 |
| AIアプリ管理 | 行政実務用AIアプリの登録・実行・履歴管理 |
| 外部AIアプリ連携 | 外部マイクロサービスとして構築したAIアプリをJSON定義で接続 |
| デジタル庁デザインシステム | gov.tokyoデザインシステムのTailwindプラグイン適用 |
| アクセシビリティ対応 | JIS X 8341-3:2016 AA準拠試験実施済み |
| 監視・モニタリング | CloudWatch・ログS3エクスポート等の運用機能 |

---

## 2. 全体構成（2層アーキテクチャ）

```
┌─────────────────────────────────────────────────────────────┐
│                    genai-web（本リポジトリ）                  │
│                  AIインターフェース層                          │
│  React SPA + AWS Lambda + Amazon Bedrock（汎用AI機能）        │
│                                                              │
│   ユーザー認証 / チーム管理 / AIアプリ管理 / 履歴管理         │
└──────────────────────────┬──────────────────────────────────┘
                           │ REST API（x-api-key認証）
                           │ 同期/非同期リクエスト
┌──────────────────────────▼──────────────────────────────────┐
│                    genai-ai-api（別リポジトリ）               │
│                  AI環境層（マイクロサービス）                  │
│  行政実務用AIアプリ群（各省庁のデータ・業務ロジックを内包）     │
│  AWS / Azure / Google Cloud マルチクラウド対応                │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. AWSインフラ構成（CDKスタック）

モノレポ内の `packages/cdk` に AWS CDK v2 で定義。

### 主要CDKスタック

| スタック名 | 役割 |
|-----------|------|
| `GenerativeAiUseCasesStack` | メインスタック（API GW, Lambda, DynamoDB, S3, Cognito等） |
| `AppDomainStack` | CloudFront + S3（SPAホスティング）+ カスタムドメイン |
| `CloudFrontWafStack` | CloudFront + AWS WAF（IPアドレス制限） |
| `LoggingStack` | S3ログ集約・CloudWatch連携 |
| `GuardrailStack` | Amazon Bedrock ガードレール設定 |
| `TeamAccessControlStack` | チームアクセス制御Lambda（VPC内） |

### 使用AWSサービス一覧

| カテゴリ | サービス | 用途 |
|---------|---------|------|
| フロントエンド | CloudFront + S3 | SPAホスティング、CDN |
| 認証 | Amazon Cognito | ユーザー認証・グループ管理（SAML対応） |
| API | Amazon API Gateway | REST API エンドポイント |
| バックエンド | AWS Lambda (Node.js/TypeScript) | ビジネスロジック（50以上の関数） |
| データストア | Amazon DynamoDB | チーム・アプリ・チャット・メッセージ管理 |
| ストレージ | Amazon S3 | ファイルアップロード/ダウンロード、ログ保管 |
| AI | Amazon Bedrock | LLM推論（チャット/画像生成/最適化） |
| AI | Amazon Bedrock Agents | エージェント実行 |
| AI | Amazon Transcribe | 音声文字起こし |
| セキュリティ | AWS WAF | IPアドレス制限・DDoS対策 |
| セキュリティ | AWS KMS | データ暗号化（メール等） |
| セキュリティ | AWS Secrets Manager | APIキー管理 |
| セキュリティ | AWS SSM Parameter Store | パラメータ管理 |
| 通知 | Amazon SES | カスタムメール送信（招待メール等） |
| キュー | Amazon SQS | 非同期AIアプリ実行 |
| 監視 | Amazon CloudWatch | ログ・メトリクス監視 |
| ネットワーク | VPC | InvokeExApp Lambda（外部AI呼び出し）の隔離 |

---

## 4. モノレポ構成

```
genai-web/
├── packages/
│   ├── web/          # フロントエンド（React SPA）
│   ├── cdk/          # インフラ定義（AWS CDK v2）
│   │   ├── lib/      # CDK Stacks & Constructs
│   │   └── lambda/   # Lambda関数ソース（TypeScript）
│   ├── common/       # 共通ユーティリティ
│   └── types/        # 型定義
├── docs/             # 設計・運用ドキュメント
└── scripts/          # セットアップ・運用スクリプト
```

### フロントエンド技術スタック (`packages/web`)

| 技術 | バージョン | 用途 |
|-----|-----------|------|
| React | v19 | UIフレームワーク |
| TypeScript | - | 型安全開発 |
| Vite | v8 | ビルドツール |
| Tailwind CSS | v4 | スタイリング |
| AWS Amplify | v6 | Cognito認証・API呼び出し |
| zustand | v5 | グローバル状態管理 |
| react-hook-form | v7 | フォーム管理 |
| SWR | v2 | データフェッチ・キャッシュ |
| react-router | v7 | ルーティング |
| mermaid | v11 | ダイアグラム生成 |
| react-markdown | v10 | Markdownレンダリング |
| @aws-sdk/client-lambda | v3 | Lambda直接呼び出し（ストリーミング） |
| @aws-sdk/client-transcribe | v3 | 音声文字起こし |
| @digital-go-jp/tailwind-theme-plugin | - | デジタル庁デザインシステム |

### バックエンド技術スタック (`packages/cdk/lambda`)

- **ランタイム**: Node.js + TypeScript
- **フレームワーク**: AWS Lambda（関数単位で分割、50以上）
- **ロガー**: AWS Lambda Powertools Logger
- **パターン**: Repository パターン（DynamoDB操作を抽象化）

---

## 5. AIアプリの種類と実行フロー

### 5-1. 汎用AIアプリ（Built-in）

源内 Web 単体で動作。Amazon Bedrock に直接接続。

| アプリ名 | 説明 |
|---------|------|
| チャット | テキストチャット（ストリーミング対応） |
| 文章生成 | 定型文・ドキュメント生成 |
| 翻訳 | 多言語翻訳 |
| 画像生成 | Stable Diffusion等 |
| ダイアグラム生成 | Mermaid記法図表生成 |

### 5-2. 行政実務用AIアプリ（外部連携）

`genai-ai-api` 側に実装した REST API をチーム単位で登録して利用。

**実行フロー（同期）:**
```
ユーザー → React UI（入力フォーム自動生成）
  → API GW → invokeExApp Lambda
  → 外部AI API（genai-ai-api側）
  → レスポンス { "outputs": "..." }
  → Markdownレンダリング表示
```

**実行フロー（非同期）:**
```
ユーザー → 実行リクエスト
  → 202 Accepted + request_id
  → ポーリング（/status/:request_id）
  → PENDING / IN_PROGRESS / COMPLETED / ERROR
  → 完了時: outputs（テキスト）+ artifacts（ファイル、Base64）
```

### 5-3. AI App API仕様（リクエスト形式）

JSON定義でUIを自動生成する宣言的スキーマ方式：

```json
{
  "フィールド名": {
    "type": "text|number|textarea|file|select|checkbox|radio|hidden",
    "title": "ラベル",
    "required": true,
    "default_value": "..."
  },
  "conversation_history": { "type": "textarea" }  // 疑似チャット有効化
}
```

送信データは `{ "inputs": { ... } }` でラップ。ファイルはBase64エンコード。

---

## 6. 認証・認可アーキテクチャ

### 認証方式

- **標準**: メール/パスワード（Amazon Cognito）
- **オプション**: SAML 2.0 連携（省庁SSO統合対応）
- **招待メール**: Amazon SES + KMS暗号化カスタム送信

### ロール設計（3階層）

| ロール | Cognitoグループ | 権限 |
|-------|----------------|------|
| システム管理者 | `SystemAdminGroup` | 全チーム・全アプリへの全操作 |
| チーム管理者 | `TeamAdminGroup` + DynamoDB `isAdmin:true` | 自チームの管理操作 |
| 一般メンバー | `UserGroup` | 所属チームのアプリ閲覧・実行のみ |

### 特殊チーム（共通チーム）

`TEAM_ID: 00000000-0000-0000-0000-000000000000` に登録されたAIアプリは、**全認証済みユーザー**がアクセス可能（省庁横断の共通ツール配置に利用）。

---

## 7. データモデル（DynamoDB）

Lambda内の Repository パターンで抽象化。主要エンティティ：

| エンティティ | 説明 |
|------------|------|
| Team | チーム情報 |
| TeamUser | チームメンバー（isAdminフラグ含む） |
| ExApp（外部アプリ） | 行政実務用AIアプリ定義（API URL・リクエスト形式JSON等） |
| InvokeExAppHistory | AIアプリ実行履歴 |
| Chat | チャット会話セッション |
| Message | 会話メッセージ |
| SystemContext | システムプロンプト定義 |

DynamoDBのログは定期Lambda（`lambdaDailyExportFromDynamoDbToS3`）でS3に日次エクスポート。

---

## 8. 運用・監視

| 機能 | 実装 |
|-----|------|
| ログ集約 | CloudWatch Logs → S3（Lambda転送） |
| Cognitoログ | Lambda で定期エクスポート |
| メトリクス監視 | CloudWatch Dashboards |
| WAF | CloudFront WAFでIPアドレス制限 |
| セキュリティ | cdk-nag によるCDKコード静的セキュリティ検査 |
| CI/CD | GitHub Actions（.github/genai-*.yaml.example として提供） |

---

## 9. Delight株式会社 活用ポイント

### 短期（即活用可能）

1. **外部AIアプリ連携仕様の流用**: JSON定義でUI自動生成する仕組みは、SESクライアント向け業務自動化ツールにそのまま応用可能
2. **チーム管理設計の参考**: Cognito + DynamoDB `isAdmin`フラグの組み合わせは、マルチテナントSaaSの権限設計に再利用可能
3. **非同期実行パターン**: SQS + ポーリング方式は、長時間推論AIアプリの標準実装として採用価値あり

### 中期（PoC・開発参考）

4. **CDK構成テンプレート**: 25以上のAWSサービスを本番水準で組み合わせたCDKコードが公開されており、AWS上のAI基盤構築の参考実装として利用可能
5. **行政市場への参入**: genai-ai-api側のマイクロサービス実装（FastAPI/Python）を官公庁向けにDelightが受託する際の技術準拠基盤として活用

### 技術リスク・注意点

- **GenUとの独立開発**: GenUのアップデートは自動適用されない。セキュリティパッチは手動追従が必要
- **ASLライセンス**: Lambda/CDKの一部ファイルはAmazon Software Licenseが適用（商用利用制限あり）。対象は`docs/ASL対象ファイル.md`参照
- **API仕様は試行錯誤中**: 2026年3月時点で「業界標準の調査中」と明記されており、後方互換性は保証されない

---

## 10. ソースコード主要ファイル早見表

| パス | 役割 |
|-----|------|
| `packages/web/src/` | React SPAソース |
| `packages/cdk/lib/generative-ai-use-cases-stack.ts` | メインCDKスタック |
| `packages/cdk/lib/construct/api.ts` | API Gateway定義 |
| `packages/cdk/lib/construct/auth.ts` | Cognito認証設定 |
| `packages/cdk/lib/construct/database.ts` | DynamoDB定義 |
| `packages/cdk/lambda/invokeExApp.ts` | 外部AIアプリ呼び出しLambda |
| `packages/cdk/lambda/repository/` | DynamoDB Repositoryパターン実装 |
| `packages/cdk/env-parameters/self-hosting-template.ts` | デプロイパラメータテンプレート |
| `docs/アーキテクチャ.md` | 公式アーキテクチャ図（draw.io） |
| `docs/AIアプリAPI仕様.md` | 外部AIアプリAPI仕様書 |
