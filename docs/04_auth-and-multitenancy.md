# 認証フロー・マルチテナント実装 詳細仕様

> 対象リポジトリ: `repos/genai-web`
> 主要参照ファイル:
> - `packages/cdk/lib/construct/auth.ts`（Auth CDK Construct）
> - `packages/cdk/lib/construct/team-access-control.ts`（チームアクセス制御）
> - `packages/web/src/components/auth/AuthWithSAML.tsx`
> - `packages/web/src/components/auth/AuthWithUserpool.tsx`
> - `packages/cdk/lambda/utils/teamRole.ts`

---

## 1. 認証アーキテクチャ全体像

源内の認証は **AWS Cognito** を中心に、2種類の認証方式をサポートする。

```
┌──────────────────────────────────────────────────────┐
│  ブラウザ（React + AWS Amplify SDK）                   │
│                                                       │
│  AuthWithSAML.tsx          AuthWithUserpool.tsx       │
│  ├─ SAML/フェデレーション   ├─ メール/パスワード        │
│  └─ OAuth Code Grant       └─ Amplify Authenticator  │
└──────────────────────┬──────────────────┬────────────┘
                       │                  │
              ┌────────▼──────────────────▼─────────┐
              │     Amazon Cognito UserPool           │
              │  ・グループ管理（3階層）              │
              │  ・SAML IdP連携                       │
              │  ・メールMFA（オプション）             │
              │  ・脅威保護（FULL_FUNCTION）           │
              └────────────────┬────────────────────┘
                               │ フェデレーション
              ┌────────────────▼────────────────────┐
              │     Amazon Cognito Identity Pool      │
              │  ・認証済みユーザー → IAMロールへ    │
              │  ・グループ条件によるロール分岐       │
              └────────────────┬────────────────────┘
                               │
              ┌────────────────▼────────────────────┐
              │     IAM Roles（3種類）                │
              │  SystemAdminRole / TeamAdminRole /   │
              │  UserRole                            │
              └─────────────────────────────────────┘
```

---

## 2. Cognito UserPool 設定

### 2-1. 基本設定

| 設定項目 | 値 | 備考 |
|----------|-----|------|
| サインインエイリアス | email のみ | username は無効 |
| セルフサインアップ | 条件付き | SAML有効時は自動的に無効化 |
| 自動確認 | email | |
| Feature Plan | PLUS | 高度な機能利用 |
| 脅威保護 | FULL_FUNCTION | 不正ログイン対策 |

### 2-2. パスワードポリシー

```
最小文字数: 8文字
大文字: 必須
記号: 必須
数字: 必須
```

### 2-3. Email MFA（オプション）

`emailMfaRequired: true` の場合:
- MFA: REQUIRED（必須化）
- SMS/OTP: 無効、Email のみ有効
- **注意**: SAML/フェデレーテッドユーザーには AWS仕様上 MFA REQUIRED は適用されない

### 2-4. セッション管理

| パラメータ | デフォルト設定 |
|------------|----------------|
| IDトークン有効期限 | 1日 |
| リフレッシュトークン | `reauthenticationIntervalDays`（設定値） |

---

## 3. Cognito グループ（3階層ロール）

UserPool に3つのグループが作成され、**precedence（優先度）** でロールの強さを定義する。

| グループ名 | precedence | 対応IAMロール | 権限概要 |
|-----------|------------|--------------|---------|
| `SystemAdminGroup` | 1（最高） | SystemAdminRole | 全チーム管理、システム全体の制御 |
| `TeamAdminGroup` | 2 | TeamAdminRole | 担当チームの管理、ユーザー追加/削除 |
| `UserGroup` | 3（最低） | UserRole | チーム内のAIアプリ利用 |

**グループへの追加タイミング:**
1. サインアップ直後（POST_CONFIRMATION トリガー）→ 自動的に `UserGroup` へ追加
2. チームユーザー作成時 → `isAdmin` フラグに応じて `TeamAdminGroup` or `UserGroup` へ追加

---

## 4. Cognito Identity Pool とロールマッピング

Identity Pool は **Rules型マッピング** で、Cognito グループに応じて IAM ロールを割り当てる。

```
cognito:groups に "SystemAdminGroup" を含む → SystemAdminRole
cognito:groups に "TeamAdminGroup"   を含む → TeamAdminRole
cognito:groups に "UserGroup"        を含む → UserRole
上記いずれでもない（ambiguous）              → AuthenticatedRole（デフォルト）
```

**全ロール共通権限:**
- `transcribe:StartStreamTranscriptionWebSocket`（音声文字起こし用）

**IP制限（オプション）:**
- `allowedIpV4AddressRanges` または `allowedIpV6AddressRanges` が設定されている場合、`AuthenticatedRole` に `DENY *` + `NotIpAddress` 条件を付与

---

## 5. SAML認証フロー

### 5-1. インフラ設定（CDK）

SAML有効化条件: `samlAuthEnabled: true` かつ `samlOAuthCallbackUrls`・`samlIdentityProviderNames` が設定済み

```typescript
// OAuth フロー設定
authorizationCodeGrant: true
implicitCodeGrant: true

// スコープ
PROFILE, PHONE, EMAIL, OPENID, COGNITO_ADMIN

// コールバック
callbackUrls: samlOAuthCallbackUrls
logoutUrls: samlOAuthCallbackUrls.map(url => `${url}/signed-out`)
```

**重要**: SAML有効時はセルフサインアップが強制的に無効化される（セキュリティ上の理由）。

### 5-2. フロントエンド（AuthWithSAML.tsx）

```
URLパス             → 使用IdP
/login/{signinPath} → additionalProviders 内のマッチする providerName
/                   → primaryProviderName（デフォルト）
/signed-out         → 認証スキップ（ログアウト後ページ）
/auth-error         → 認証スキップ（エラーページ）
```

**SAML認証フロー（シーケンス）:**

```
ブラウザ                    Cognito              SAML IdP
   │                          │                     │
   │ 1. アクセス（/）           │                     │
   │ → resolveProviderName()   │                     │
   │                          │                     │
   │ 2. signInWithRedirect()   │                     │
   │ ─────────────────────────►│                     │
   │                          │ 3. SAMLリダイレスト   │
   │                          │ ─────────────────────►
   │                          │                     │
   │                          │ 4. SAML Response    │
   │                          │ ◄─────────────────────
   │                          │                     │
   │ 5. Authorization Code     │                     │
   │ ◄─────────────────────────│                     │
   │                          │                     │
   │ 6. Token取得              │                     │
   │ ─────────────────────────►│                     │
   │                          │                     │
   │ 7. ID/Access Token        │                     │
   │ ◄─────────────────────────│                     │
   │                          │                     │
   │ 8. 認証完了 → "/" へリダイレクト               │
```

**エラーハンドリング:**
- URLに `?error` または `?error_description` パラメータがある場合 `/auth-error` へリダイレクト
- `additionalProvider` のパス（`/login/{signinPath}`）で認証完了後はルート（`/`）へリダイレクト

### 5-3. 複数IdP対応

```json
// VITE_APP_SAML_COGNITO_FEDERATED_IDENTITY_ADDITIONAL_PROVIDER_NAMES の例
[
  { "providerName": "Ministry-A-SAML", "signinPath": "ministry-a" },
  { "providerName": "Ministry-B-SAML", "signinPath": "ministry-b" }
]
```

- `/login/ministry-a` → `Ministry-A-SAML` IdP で認証
- `/login/ministry-b` → `Ministry-B-SAML` IdP で認証
- `/` → Primary IdP（`VITE_APP_SAML_COGNITO_FEDERATED_IDENTITY_PRIMARY_PROVIDER_NAME`）で認証

---

## 6. UserPool認証フロー（SAML非使用時）

`AuthWithUserpool.tsx` が使用される。AWS Amplify の `Authenticator` コンポーネントをラップ。

**機能:**
- メール/パスワードサインイン
- セルフサインアップ（`VITE_APP_SELF_SIGN_UP_ENABLED` フラグで制御）
- パスワードリセット
- アカウント確認（確認コード入力）
- MFAフロー（Email MFA有効時）

---

## 7. Cognito Lambda トリガー

| トリガー | Lambda | 処理内容 |
|---------|--------|---------|
| `PRE_SIGN_UP` | `checkEmailDomain.ts` | メールアドレスのドメインを許可リストと照合。NG時は `callback(Error)` でサインアップ拒否 |
| `POST_CONFIRMATION` | `assignUserToDefaultGroupOnSignUp.ts` | 確認完了後、自動的に `UserGroup` へ追加 |
| `CUSTOM_EMAIL_SENDER` | `customEmailSender.ts` | KMS復号 + SES経由でメール送信（テナント分離） |

### 7-1. メールドメイン検証の詳細

```typescript
// 許可ドメインリスト（env varから取得）
const ALLOWED_SIGN_UP_EMAIL_DOMAINS = JSON.parse(process.env.ALLOWED_SIGN_UP_EMAIL_DOMAINS_STR!)

// ドメイン抽出（@ 区切りで2要素必須）
const domain = email.split('@')[1]
// ドメインが許可リストに含まれる場合のみ通過
return ALLOWED_SIGN_UP_EMAIL_DOMAINS.includes(domain)
```

**注意**: SAML/フェデレーテッドユーザーにはこのトリガーは発火しない（Cognitoの仕様）。

### 7-2. カスタムメール送信（SESテナント分離）

- SES `CfnTenant` リソースを `appEnv` 名で作成（環境ごとにレピュテーション分離）
- Cognito が暗号化したコード（OTP等）を KMS で復号してメール本文に埋め込み
- IAM条件 `ses:FromAddress` で送信元アドレスを制限

---

## 8. マルチテナント実装（チームベース）

### 8-1. 設計思想

源内のマルチテナントは「**チーム（Team）**」を基本単位とする。
1テナント = 1チームではなく、**1システム内で複数チームが共存する**モデル。
チームごとにAIアプリ（ExApp）を登録・管理し、ユーザーはチームに所属して利用する。

```
[SystemAdmin]
     │ 全チームを管理
     ├─ [Team A] ─ TeamAdmin A ─ User A1, A2, A3
     │               └─ ExApp A1, A2
     ├─ [Team B] ─ TeamAdmin B ─ User B1, B2
     │               └─ ExApp B1
     └─ [Team C] ...
```

### 8-2. DynamoDB データモデル

**テーブル: チーム/ユーザー管理テーブル**

| pk | sk | データ種別 | 主要フィールド |
|----|-----|-----------|---------------|
| `team#<teamId>` | `team` | Teamレコード | teamId, teamName, createdDate, updatedDate |
| `team#<teamId>` | `user#<userId>` | TeamUserレコード | teamId, userId, username, isAdmin |

**GSI-1（逆引き用）:**
| GSI pk (= sk) | GSI sk (= pk) | ユースケース |
|---------------|---------------|------------|
| `user#<userId>` | `team#<teamId>` | ユーザーが所属する全チームを取得 |
| `team` | `team#<teamId>` | 全チーム一覧取得 |

**テーブル設定:**
- 課金: PAY_PER_REQUEST（オンデマンド）
- 暗号化: カスタマーマネージドKMS
- TTL: `expire_at` 属性（日数設定可）
- PITR: 有効（リカバリー期間8日）

### 8-3. TypeScript型定義

```typescript
// packages/types/src/team.d.ts

type Team = {
  teamId: string;      // UUID
  teamName: string;    // 表示名
  createdDate: string; // ISO8601タイムスタンプ
  updatedDate: string;
};

type TeamUser = {
  teamId: string;
  userId: string;      // Cognito sub (UUID)
  username: string;    // メールアドレス
  isAdmin: boolean;    // チーム管理者フラグ
  createdDate: string;
  updatedDate: string;
};
```

---

## 9. チーム管理 REST API

API Gateway + Cognito オーソライザー（`CognitoUserPoolsAuthorizer`）で全エンドポイントを保護。

### 9-1. チーム操作

| メソッド | パス | Lambda | アクセス権限 | 説明 |
|---------|------|--------|------------|------|
| `POST` | `/teams` | `createTeam.ts` | SystemAdmin のみ | チーム作成 |
| `GET` | `/teams` | `listTeams.ts` | 全認証ユーザー | チーム一覧（SystemAdmin は全件、その他は所属チームのみ） |
| `GET` | `/teams/{teamId}` | `getTeam.ts` | TeamAdmin or SystemAdmin | チーム詳細取得 |
| `PUT` | `/teams/{teamId}` | `updateTeam.ts` | TeamAdmin or SystemAdmin | チーム名更新 |
| `DELETE` | `/teams/{teamId}` | `deleteTeam.ts` | SystemAdmin のみ | チーム削除（関連リソース含む） |
| `GET` | `/teams/{teamId}/raw` | `getRawTeam.ts` | TeamAdmin or SystemAdmin | DynamoDB生データ取得 |

### 9-2. チームユーザー操作

| メソッド | パス | Lambda | アクセス権限 | 説明 |
|---------|------|--------|------------|------|
| `POST` | `/teams/{teamId}/users` | `createTeamUser.ts` | TeamAdmin or SystemAdmin | ユーザーをチームに追加 + Cognitoグループへ追加 |
| `GET` | `/teams/{teamId}/users` | `listTeamUsers.ts` | TeamAdmin or SystemAdmin | チームメンバー一覧 |
| `GET` | `/teams/{teamId}/users/{userId}` | `getTeamUser.ts` | TeamAdmin or SystemAdmin | メンバー詳細 |
| `PUT` | `/teams/{teamId}/users/{userId}` | `updateTeamUser.ts` | TeamAdmin or SystemAdmin | 管理者フラグ更新 |
| `DELETE` | `/teams/{teamId}/users/{userId}` | `deleteTeamUser.ts` | TeamAdmin or SystemAdmin | チームからユーザー削除 + Cognitoグループから削除 |

### 9-3. AIアプリ（ExApp）操作

| メソッド | パス | Lambda | アクセス権限 | 説明 |
|---------|------|--------|------------|------|
| `GET` | `/teams/{teamId}/exapps` | `listTeamExApps.ts` | TeamAdmin or SystemAdmin | チームのAIアプリ一覧 |
| `POST` | `/teams/{teamId}/exapps` | `createExApp.ts` | TeamAdmin or SystemAdmin | AIアプリ登録 |
| `GET` | `/teams/{teamId}/exapps/{exAppId}` | `getExApp.ts` | TeamAdmin or SystemAdmin | AIアプリ詳細 |
| `PUT` | `/teams/{teamId}/exapps/{exAppId}` | `updateExApp.ts` | TeamAdmin or SystemAdmin | AIアプリ更新 |
| `DELETE` | `/teams/{teamId}/exapps/{exAppId}` | `deleteExApp.ts` | TeamAdmin or SystemAdmin | AIアプリ削除 |
| `POST` | `/teams/{teamId}/exapps/{exAppId}/copy` | `copyExApp.ts` | TeamAdmin or SystemAdmin | AIアプリコピー |

### 9-4. 実行・履歴操作

| メソッド | パス | Lambda | アクセス権限 | 説明 |
|---------|------|--------|------------|------|
| `POST` | `/exapps/invoke` | `invokeExApp.ts` | 全認証ユーザー | AIアプリ実行（VPC内Lambda） |
| `GET` | `/exapps` | `listExApps.ts` | 全認証ユーザー | 利用可能AIアプリ一覧 |
| `GET` | `/exapps/histories` | `listInvokeExAppHistories.ts` | 全認証ユーザー | 実行履歴一覧 |
| `GET` | `/exapps/history` | `getInvokeExAppHistory.ts` | 全認証ユーザー | 実行履歴詳細 |
| `GET` | `/exapps/artifact-file` | `getArtifactFile.ts` | 全認証ユーザー | 成果物ファイル取得（署名付きURL） |

---

## 10. ロール確認の実装パターン

### 10-1. teamRole.ts の実装

```typescript
// Cognitoグループはスペース区切り文字列でリクエストに含まれる
const groups: string = event.requestContext.authorizer!.claims['cognito:groups'];

// SystemAdmin チェック（グループ名の文字列包含チェック）
export const isSystemAdmin = (event): boolean =>
  groups.includes('SystemAdminGroup');

// TeamAdmin チェック（グループ + DynamoDB上のisAdminフラグの2重チェック）
export const isTeamAdmin = async (event, teamId): Promise<boolean> => {
  const userId = event.requestContext.authorizer!.claims['sub'];
  const teamUser = await findTeamUserById(teamId, userId);
  
  if (!teamUser || !teamUser.isAdmin) return false;
  return groups.includes('TeamAdminGroup');
};
```

**設計上の重要点:**
- グループメンバーシップ（Cognito側）と管理者フラグ（DynamoDB側）の**2段階チェック**
- Cognitoグループは `cognito:groups` クレームとして JWT に含まれる（文字列、スペース区切り）
- userId は `sub` クレーム（Cognito ユーザーのUUID）から取得

### 10-2. 認可ヘルパー（推定実装パターン）

```typescript
// TeamAdmin または SystemAdmin であることを要求
async function requireTeamAdminOrSystemAdmin(event, teamId) {
  const admin = await isTeamAdmin(event, teamId);
  const sysAdmin = isSystemAdmin(event);
  if (!admin && !sysAdmin) {
    throw { statusCode: 403, message: 'Forbidden' };
  }
}
```

---

## 11. Secrets Manager との連携（AIアプリAPIキー管理）

AIアプリのAPIキーは Secrets Manager で管理され、命名規則で環境を分離する:

```
新命名規則: {appEnv}/{teamId}/{exAppId}
例: prod/team-uuid/exapp-uuid
```

**IAMポリシー設計:**
- `secretsmanager:ListSecrets`: 全シークレット対象（一覧取得用）
- `secretsmanager:GetSecretValue`, `DeleteSecret`: 全シークレット（移行期間中、将来的に `{appEnv}/*` へ絞り込み予定）
- `secretsmanager:CreateSecret`, `PutSecretValue`, `TagResource`: `{appEnv}/*` のみ（書き込みは環境限定）

---

## 12. ユーザーID HMAC（セッションIDハイジャック対策）

AIアプリ実行履歴の保存に使用するユーザー識別子は、KMS HMAC-SHA256 で生成する。

```
入力: Cognito sub (UUID) + ドメイン分離プレフィックス
処理: KMS GenerateMac (HMAC_SHA_256)
出力: Base64URL エンコードした安定識別子
```

**特徴:**
- 同一ユーザーなら常に同じ値（stable）
- Cognito sub を逆算できない（irreversible）
- 異なるドメインプレフィックスで異なる値（ドメイン分離）
- セッションIDハイジャック攻撃への対策として設計

---

## 13. Cognito API ユーティリティ（Lambda共通処理）

`packages/cdk/lambda/utils/cognitoApi.ts` に共通Cognito操作をラップ:

| 関数 | IAMアクション | 用途 |
|------|--------------|------|
| `addUserToGroup(userId, group)` | `AdminAddUserToGroup` | チーム追加時にグループへ追加 |
| `removeUserFromGroup(userId, group)` | `AdminRemoveUserFromGroup` | チーム削除時にグループから削除 |
| `findUserByEmail(email)` | `ListUsers` | メールアドレスでユーザー検索 |
| `findUserById(userId)` | `ListUsers` | Cognito subでユーザー検索 |
| `listGroupsByUserId(userId)` | `ListUsers` / 関連API | ユーザーのグループ一覧 |
| `deleteUser(userId)` | `AdminDeleteUser` | ユーザー完全削除 |

---

## 14. セキュリティ機能まとめ

| カテゴリ | 機能 | 実装 |
|---------|------|------|
| 認証強度 | 強パスワードポリシー | uppercase + symbol + digit + min8 |
| 認証強度 | Email MFA（オプション） | Cognito MFA REQUIRED |
| 認証強度 | 脅威保護 | FULL_FUNCTION モード |
| アクセス制御 | IP制限 | IAM DENY + NotIpAddress 条件 |
| アクセス制御 | メールドメイン制限 | PRE_SIGN_UP トリガー |
| データ保護 | 全DynamoDBテーブル暗号化 | Customer Managed KMS |
| データ保護 | 全S3バケット暗号化 | KMS |
| データ保護 | SQSキュー暗号化 | KMS |
| データ保護 | CloudWatchログ暗号化 | KMS |
| データ保護 | HTTPS強制 | SQS SecureTransport DENY |
| テナント分離 | SESレピュテーション分離 | appEnv名でCfnTenant作成 |
| テナント分離 | Secrets Manager命名規則 | `{appEnv}/{teamId}/{exAppId}` |
| 追跡 | Cognitoアクティビティログ | CloudWatch（INFO/ERROR） |
| 追跡 | APIアクセスログ | API Gateway + LogGroup |
| 復旧 | DynamoDB PITR | 8日間 |

---

## 15. 環境変数リファレンス

### フロントエンド（Vite env）

| 変数名 | 必須 | 説明 |
|--------|------|------|
| `VITE_APP_USER_POOL_ID` | ○ | Cognito UserPool ID |
| `VITE_APP_USER_POOL_CLIENT_ID` | ○ | Cognito App Client ID |
| `VITE_APP_IDENTITY_POOL_ID` | ○ | Cognito Identity Pool ID |
| `VITE_APP_SAML_COGNITO_DOMAIN_NAME` | SAML時 | CognitoドメインURL（`xxx.auth.ap-northeast-1.amazoncognito.com`） |
| `VITE_APP_SAML_COGNITO_FEDERATED_IDENTITY_PRIMARY_PROVIDER_NAME` | SAML時 | プライマリIdP名 |
| `VITE_APP_SAML_COGNITO_FEDERATED_IDENTITY_ADDITIONAL_PROVIDER_NAMES` | 任意 | 追加IdPのJSON配列 |
| `VITE_APP_SELF_SIGN_UP_ENABLED` | ○ | セルフサインアップ許可（true/false） |

### Lambda（環境変数）

| 変数名 | 使用Lambda | 説明 |
|--------|-----------|------|
| `USER_POOL_ID` | 多数 | Cognito UserPool ID |
| `IDENTITY_POOL_ID` | invokeExApp, getArtifactFile | Cognito Identity Pool ID |
| `TABLE_NAME` | 多数 | チーム/ユーザーDynamoDBテーブル名 |
| `EXAPP_TABLE_NAME` | 多数 | AIアプリDynamoDBテーブル名 |
| `INVOKE_HISTORY_TABLE_NAME` | invokeExApp, poll | 実行履歴DynamoDBテーブル名 |
| `ARTIFACTS_BUCKET_NAME` | invokeExApp, poll, getArtifactFile | 成果物S3バケット名 |
| `KMS_KEY_ARN` | customEmailSender | KMS復号キーARN |
| `SES_FROM_ADDRESS` | customEmailSender | 送信元メールアドレス |
| `SES_TENANT_NAME` | customEmailSender | SESテナント名（= appEnv） |
| `USER_IDENTIFIER_HMAC_KEY_ID` | invokeExApp, poll | KMS HMAC キーID |
| `ALLOWED_SIGN_UP_EMAIL_DOMAINS_STR` | checkEmailDomain, createTeam, createTeamUser, updateTeamUser | 許可メールドメインJSON文字列 |
| `POLLING_QUEUE_URL` | invokeExApp | 非同期ポーリングSQSキューURL |
| `TTL_DAYS` | invokeExApp, poll | DynamoDB TTL日数 |
| `APP_ENV` | 多数 | 環境名（dev/staging/prod等） |

---

## 16. Delight株式会社向け活用ポイント

### 活用候補1: SAML認証のSES導入テンプレート

**シナリオ**: 官公庁・大企業向けSESシステムに源内のSAML認証を流用

- 顧客のIDプロバイダー（Azure AD, Okta等）をSAML IdPとして登録するだけで認証を委譲できる
- `AuthWithSAML.tsx` の複数IdP対応（`/login/{signinPath}`）を使えば、複数省庁・複数部署が1システムを共有する形も実現可能
- **採用コスト**: 低（CDKコンストラクトそのまま使える）

### 活用候補2: チームベースのマルチテナントパターン

**シナリオ**: 複数クライアントが使うSaaS型AI活用基盤

- SystemAdmin（Delight管理者）/ TeamAdmin（顧客担当者）/ User（エンドユーザー）の3層は、SES事業でのエンジニア派遣・管理委託ビジネスにも適合する
- チームごとにAIアプリを独立管理できるため、顧客Aのデータが顧客Bに見えない設計が既製品で得られる
- DynamoDB + Cognito グループの組み合わせは低コストで運用可能

### 活用候補3: メールドメイン制限の活用

**シナリオ**: 特定組織（例: `.go.jp` ドメイン）のみ利用可能なシステム

- `allowedSignUpEmailDomains: ["go.jp", "delight-x.co.jp"]` のように設定するだけで特定組織に利用を限定できる
- Delight独自のAI SaaSを特定業界向けに提供する際の入口制御として使える

### 活用候補4: Secrets Manager によるAPIキー管理パターン

**シナリオ**: チームごとに異なるAIサービスのAPIキーを安全管理

- `{env}/{teamId}/{exAppId}` の命名規則でチームごとにAPIキーを分離
- Delight がチームごとに異なるAIサービス（OpenAI / Azure OpenAI / Bedrock）の利用契約を持つ場合に流用できる

### 注意点（技術リスク）

| リスク | 内容 | 対策 |
|--------|------|------|
| Cognito グループ上限 | 1ユーザーが複数チームのadminになるとグループが増加 | ユーザーが所属できるチーム数を制限する |
| Lambda コールドスタート | チームAPI Lambdaは256MB/15秒設定だが初回レイテンシあり | Provisioned Concurrencyの検討 |
| Cognitoグループのスペース区切りパース | `cognito:groups` が文字列のため、グループ名にスペースが含まれると誤動作 | グループ名はスペースなしで運用 |
| SAML IdP設定の複雑さ | 顧客ごとにIdP設定が必要 | デプロイ自動化・設定ガイドの整備が必要 |
