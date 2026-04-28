# 源内 JSON契約（"約束"プロトコル）仕様書

> 対象コード: `repos/genai-web`  
> 調査日: 2026-04-27

---

## 目次

1. [概要](#概要)
2. [コア概念: placeholder フィールド](#コア概念-placeholder-フィールド)
3. [型定義 (TypeScript)](#型定義-typescript)
4. [UI コンポーネント定義仕様](#ui-コンポーネント定義仕様)
5. [特殊キー: conversation_history](#特殊キー-conversation_history)
6. [config フィールド（追加設定）](#config-フィールド追加設定)
7. [フォーム→ペイロード変換フロー](#フォームペイロード変換フロー)
8. [ペイロード最終形式](#ペイロード最終形式)
9. [レスポンス仕様](#レスポンス仕様)
10. [非同期実行プロトコル](#非同期実行プロトコル)
11. [実装箇所マッピング](#実装箇所マッピング)
12. [Delight 活用ポイント](#delight-活用ポイント)

---

## 概要

源内 Web の「行政実務用 AI アプリ（ExApp）」は、**JSON 文字列一本でフロントエンド UI を自動生成し、バックエンドAPIへのリクエストを標準化する**プロトコルを採用している。このプロトコルを本書では「JSON契約」と呼ぶ。

```
管理者がJSONを登録
    ↓
源内Web がJSONをパースしてUIを動的生成
    ↓
ユーザーがフォームに入力・実行
    ↓
源内Web がフォーム値を整形し { inputs: {...} } 形式でAIアプリAPIへ POST
```

JSON契約は `ExApp` エンティティの `placeholder` フィールドに格納される。

---

## コア概念: placeholder フィールド

### ExApp データモデル

**ソース**: `packages/types/src/exApp.d.ts`

```typescript
type ExApp = {
  teamId: string;
  exAppId: string;
  exAppName: string;
  endpoint: string;             // AIアプリAPIのHTTPS エンドポイントURL
  config?: string;              // 追加設定JSON（max_payload_size など）
  placeholder: string;          // ★ UI定義JSON（JSON契約の本体）
  systemPrompt?: string;        // システムプロンプト文字列
  systemPromptKeyName?: string; // システムプロンプトのペイロードキー名
  description: string;
  howToUse: string;
  apiKey: string;               // Secrets Manager に格納されたAPIキー名
  copyable?: boolean;
  status?: 'draft' | 'published';
  createdDate: string;
  updatedDate: string;
};
```

`placeholder` フィールドが JSON契約の本体。管理者がチーム管理画面から登録する。

### バリデーション（登録時）

**ソース**: `packages/cdk/lambda/schemas/createExAppSchema.ts`

Zod スキーマにより、`placeholder` は必須かつ有効な JSON であることが検証される:

```typescript
placeholder: z
  .string()
  .trim()
  .min(1, 'APIリクエストは必須です。')
  .refine(isValidJson, 'APIリクエストのJSON形式が不正です。'),
```

`config` は任意かつ有効なJSONであることが検証される:

```typescript
config: z
  .string()
  .refine((val) => !val || isValidJson(val), 'コンフィグのJSON形式が不正です。')
  .optional(),
```

---

## 型定義 (TypeScript)

**ソース**: `packages/web/src/features/exapp/types.ts`

### GovAIFormUIJson（JSON契約全体）

```typescript
type GovAIFormUIJson = {
  [key: string]: GovAIFormUIItem;
};
```

- キーがAPIリクエストのペイロードキーになる
- 値が各フィールドのUI定義

### GovAIFormUIItem（ユニオン型）

```typescript
type GovAIFormUIItem =
  | GovAIFormUIText      // type: "text"
  | GovAIFormUINumber    // type: "number"
  | GovAIFormUIFile      // type: "file"
  | GovAIFormUITextarea  // type: "textarea"
  | GovAIFormUISelect    // type: "select"
  | GovAIFormUICheckbox  // type: "checkbox"
  | GovAIFormUIRadio     // type: "radio"
  | GovAIFormUIHidden;   // type: "hidden"
```

### 基底型 GovAIFormUI

```typescript
type GovAIFormUI = {
  type: GovAIFormUIType;  // UIタイプ
  title: string;          // ラベルに表示されるタイトル（必須）
  desc?: string;          // サポートテキスト（任意）
  required?: boolean;     // 必須かどうか（未指定の場合は任意）
  default_value?: string; // デフォルト値（任意）
};
```

### 各派生型の追加フィールド

```typescript
// テキスト / テキストエリア共通
type GovAIFormUIText = { min_length?: number; max_length?: number } & GovAIFormUI;
type GovAIFormUITextarea = { min_length?: number; max_length?: number } & GovAIFormUI;

// 数値
type GovAIFormUINumber = { min?: number; max?: number } & GovAIFormUI;

// ファイル
type GovAIFormUIFile = {
  multiple?: boolean;       // 複数ファイル許可
  accept?: string;          // MIMEタイプ制限（MDN accept 属性準拠）
  max_size?: string;        // 例: "4.5MB" （KB/MB/GB対応）
  max_file_count?: number;  // 最大ファイル数（multiple:true→100, false→1）
} & GovAIFormUI;

// 選択系（select / checkbox / radio）
type GovAIFormUISelect   = { items?: GovAIListItem[] } & GovAIFormUI;
type GovAIFormUICheckbox = { items?: GovAIListItem[] } & GovAIFormUI;
type GovAIFormUIRadio    = { items?: GovAIListItem[] } & GovAIFormUI;

type GovAIListItem = { title: string; value: string };

// hidden（非表示）
type GovAIFormUIHidden = {
  type: 'hidden';
  default_value: string;  // default_value のみ（必須）
};
```

---

## UI コンポーネント定義仕様

### テキストフィールド（type: "text"）

```json
"Request-key": {
  "type": "text",
  "title": "ラベルに表示されるタイトル",
  "desc": "フィールドの説明文",
  "required": true,
  "min_length": 10,
  "max_length": 1000,
  "default_value": "デフォルト値"
}
```

| パラメータ | 要否 | 型 | 備考 |
|---|---|---|---|
| title | 必須 | string | |
| desc | 任意 | string | |
| required | 任意 | boolean | 未指定→任意 |
| min_length | 任意 | number | 負の値不可 |
| max_length | 任意 | number | 負の値不可 |
| default_value | 任意 | string | |

### 数値フィールド（type: "number"）

```json
"Request-key": {
  "type": "number",
  "title": "数値",
  "required": true,
  "min": 10,
  "max": 1000,
  "default_value": 100
}
```

| パラメータ | 要否 | 型 | 備考 |
|---|---|---|---|
| title | 必須 | string | |
| desc | 任意 | string | |
| required | 任意 | boolean | |
| min | 任意 | number | 負の値不可 |
| max | 任意 | number | 負の値不可 |
| default_value | 任意 | number | |

### テキストエリア（type: "textarea"）

テキストフィールドと同じパラメータ構造。複数行の入力に使用。

### ファイル（type: "file"）

```json
"Request-key": {
  "type": "file",
  "title": "添付ファイル",
  "required": false,
  "accept": "image/png,image/jpeg",
  "multiple": true,
  "max_size": "4.5MB",
  "max_file_count": 5
}
```

| パラメータ | 要否 | 型 | 備考 |
|---|---|---|---|
| title | 必須 | string | |
| desc | 任意 | string | |
| required | 任意 | boolean | |
| accept | 任意 | string | MDN accept 属性準拠 |
| multiple | 任意 | boolean | true で複数ファイル許可 |
| max_size | 任意 | string | "4.5MB" 形式。KB/MB/GB 対応 |
| max_file_count | 任意 | number | 未指定時: multiple=true→100, false→1 |

**注意**: ファイルはBase64エンコードして送信。`max_size` バリデーションはBase64変換後のサイズで行う（元サイズの約1.4倍）。

### セレクトボックス（type: "select"）

```json
"Request-key": {
  "type": "select",
  "title": "都道府県",
  "required": false,
  "items": [
    { "title": "東京都", "value": "13" },
    { "title": "神奈川県", "value": "14" }
  ],
  "default_value": "13"
}
```

| パラメータ | 要否 | 型 | 備考 |
|---|---|---|---|
| title | 必須 | string | |
| desc | 任意 | string | |
| required | 任意 | boolean | |
| items | 必須 | `{title, value}[]` | |
| default_value | 任意 | string / number | |

### チェックボックス（type: "checkbox"）

セレクトボックスと同じパラメータ構造。複数選択対応。

**注意**: 複数選択時は `"apple,banana"` のようにカンマ区切り文字列として送信。単数選択時は `"apple"` のようにカンマなし文字列として送信。

### ラジオボタン（type: "radio"）

セレクトボックスと同じパラメータ構造。1択選択。

### hidden（type: "hidden"）

```json
"Request-key": {
  "type": "hidden",
  "default_value": "固定値"
}
```

| パラメータ | 要否 | 型 | 備考 |
|---|---|---|---|
| default_value | 必須 | string / number | UIに表示されず固定値を送信 |

---

## 特殊キー: conversation_history

```json
{
  "question": { ... },
  "conversation_history": {
    "title": "会話履歴",
    "desc": "過去の会話履歴",
    "type": "textarea"
  }
}
```

- `conversation_history` というキーが存在すると、実行結果に「会話を続ける」ボタンが表示される
- UI上には表示されない（`ExAppFormComponentBuilder.tsx:51` でスキップ）
- 実際に送信されるキーは `conversation_histories`（複数形）で、過去の入出力履歴配列が自動付加される

**ConversationHistory 型**:
```typescript
type ConversationHistory = {
  input: string;   // JSON.stringify(inputs)
  output: string;  // AIアプリのoutputs
  createdDate: string;
};
```

---

## config フィールド（追加設定）

`ExApp.config` はオプションのJSON文字列で、AIアプリの追加設定を格納する。

**現在サポートされるキー**:

| キー | 型 | 説明 |
|---|---|---|
| max_payload_size | string | ペイロード全体の最大サイズ。例: `"5MB"` |

**使用箇所**: `packages/web/src/features/exapp/components/ExAppForm.tsx:113-124`

```typescript
if (exApp.config) {
  const config = isJSON(exApp.config) ? JSON.parse(exApp.config) : {};
  if (config.max_payload_size && !validatePayloadSize(config.max_payload_size, transformedData, files)) {
    // エラー表示
  }
}
```

---

## フォーム→ペイロード変換フロー

**ソース**: `packages/web/src/features/exapp/components/ExAppForm.tsx` `onSubmit`

```
ユーザー入力（React Hook Form FieldValues）
          ↓
[1] transformFormData()
    - 配列 → カンマ区切り文字列（チェックボックス複数選択）
    - 数値文字列 → number 型
    - "true"/"false" 文字列 → boolean 型
    - FileList フィールドを削除（別処理）
          ↓
[2] processFormFiles()
    - FileList / File[] をBase64文字列に変換
    - { key, files: [{filename, content}] }[] 形式に整形
          ↓
[3] validatePayloadSize()（config.max_payload_size がある場合のみ）
    - データ + ファイルの合計サイズ検証
          ↓
[4] buildPayload()
    - { ...transformedData, files, conversation_histories } を構築
    - systemPromptKeyName の {{placeholder}} 置換を実行
          ↓
invokeRequest({ teamId, exAppId, inputs: payload, sessionId })
          ↓
Lambda invokeExApp
    - DynamoDB から ExApp 設定を取得
    - Secrets Manager から APIキー値を取得
    - AIアプリAPI に POST
```

### systemPrompt プレースホルダー置換

**ソース**: `packages/web/src/features/exapp/utils/buildPayload.ts:47-62`

`systemPromptKeyName` が設定されており、フォームにその値が存在する場合、`{{fieldName}}` パターンをフォーム値で置換する。

```typescript
const placeholderPattern = /\{\{(\w+)\}\}/g;
const replacedPrompt = systemPrompt.replace(placeholderPattern, (match, placeholder) => {
  const value = data[placeholder];
  return value !== undefined ? String(value) : match;
});
```

---

## ペイロード最終形式

AIアプリAPIへ送信されるリクエストボディ:

### テキスト/数値/選択系

```json
{
  "inputs": {
    "question": "デフォルト値とは何ですか?",
    "content": "コンテンツ\nコンテンツ",
    "step": 35,
    "prefecture": 13,
    "fruits": "apple,banana",
    "gender": 1
  }
}
```

### ファイルを含む場合

```json
{
  "inputs": {
    "question": "この文書を要約してください",
    "files": [
      {
        "key": "source_document",
        "files": [
          { "filename": "report.pdf", "content": "base64..." },
          { "filename": "summary.txt", "content": "base64..." }
        ]
      }
    ]
  }
}
```

### 会話履歴を含む場合

```json
{
  "inputs": {
    "question": "続けて教えてください",
    "conversation_histories": [
      {
        "input": "{\"question\":\"最初の質問\"}",
        "output": "最初の回答テキスト",
        "createdDate": "1700000000000"
      }
    ]
  }
}
```

### sessionId（会話継続）

```json
{
  "inputs": { ... },
  "sessionId": "a1b2c3d4-e5f6-7890-1234-567890abcdef"
}
```

`sessionId` は UUID v4 形式。会話履歴がある場合は前回の `sessionId` を引き継ぐ。

**注意点**（`AIアプリAPI仕様.md` より）:
- 数値はJSONの数値型として送信（`""` で囲んでも数値）
- true/false はブール型として送信
- チェックボックス複数選択は `"a,b,c"` のカンマ区切り文字列
- ファイルは Base64 エンコード文字列

### HTTPヘッダー（Lambda → AIアプリAPI）

**ソース**: `packages/cdk/lambda/invokeExApp.ts:111-118`

```
Content-Type: application/json
x-api-key: <Secrets Manager から取得したAPIキー値>
x-user-id: <Cognito sub から生成した安定ユーザーID>
```

---

## レスポンス仕様

### 同期実行（200 OK）

```json
{
  "outputs": "Markdown形式のテキスト出力"
}
```

### 非同期実行の初期受付（202 Accepted）

```json
{
  "outputs": "リクエストを受け付けました",
  "request_id": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "status": "PENDING",
  "status_url": "/status/a1b2c3d4-e5f6-7890-1234-567890abcdef"
}
```

### ステータスレスポンス（処理中）

```json
{
  "created_at": "2025-08-06T10:00:00.123Z",
  "progress": "処理中... ステップ 3/5",
  "request_id": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "status": "IN_PROGRESS",
  "updated_at": "2025-08-06T10:02:30.456Z"
}
```

### ステータスレスポンス（完了）

```json
{
  "artifacts": [
    {
      "contents": "base64エンコードされたバイナリ",
      "display_name": "report.pdf"
    }
  ],
  "created_at": "2025-08-06T10:00:00.123Z",
  "outputs": "テキスト出力（Markdown対応）",
  "progress": "処理が完了しました。",
  "request_id": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "status": "COMPLETED",
  "updated_at": "2025-08-06T10:05:00.789Z"
}
```

### ステータスレスポンス（エラー）

```json
{
  "created_at": "2025-08-06T10:00:00.123Z",
  "error": {
    "details": "Required resource not found.",
    "message": "An error occurred during processing."
  },
  "request_id": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "status": "ERROR",
  "updated_at": "2025-08-06T10:03:00.500Z"
}
```

### ExAppInvokeStatus の状態遷移

```
ACCEPTED → IN_PROGRESS → COMPLETED
                      ↘ ERROR
```

**ソース**: `packages/types/src/invokeExApp.d.ts:39`

---

## 非同期実行プロトコル

**ソース**: `packages/cdk/lambda/pollExAppStatus.ts`

202 レスポンスを受けたとき、源内 Web は以下の非同期ポーリングプロトコルを起動する:

```
[Lambda: invokeExApp]
  AIアプリAPIから202 + status_url を受信
  → SQS にポーリングメッセージ投入
       { dbId, createdDate, statusUrl, endpoint, apiKeySecretId, baseS3Prefix, stableUserId }

[Lambda: pollExAppStatus]（SQS トリガー）
  status_url に GET リクエスト
    PENDING / IN_PROGRESS → DynamoDB 更新 + SQS 再試行（バックオフ付き）
    COMPLETED / ERROR → DynamoDB 更新 + SQS メッセージ削除（正常終了）
```

### バックオフ戦略

| 受信回数 | 可視性タイムアウト | 累積待機 |
|---|---|---|
| ~240回 | 30秒（デフォルト）| 2時間まで |
| ~480回 | 1分 | 6時間まで |
| ~720回 | 5分 | 26時間まで |
| 720回超 | 15分 | 96時間まで |

---

## 実装箇所マッピング

| 役割 | ファイルパス | 主要な処理 |
|---|---|---|
| ExApp 型定義 | `packages/types/src/exApp.d.ts` | placeholder, config フィールド定義 |
| InvokeExApp 型定義 | `packages/types/src/invokeExApp.d.ts` | リクエスト/レスポンス/ステータス型 |
| フロントエンド型 | `packages/web/src/features/exapp/types.ts` | GovAIFormUI* 型群 |
| 作成バリデーション | `packages/cdk/lambda/schemas/createExAppSchema.ts` | placeholder JSON 検証 (Zod) |
| **JSON→UI変換** | `packages/web/src/features/exapp/ExAppPage.tsx:40-41` | `JSON.parse(exApp.placeholder)` |
| **UIビルダー** | `packages/web/src/features/exapp/components/ExAppFormComponentBuilder.tsx` | type 別コンポーネント振り分け |
| テキスト入力UI | `packages/web/src/features/exapp/components/form/ExAppTextInput.tsx` | type=text 表示 |
| 数値入力UI | `packages/web/src/features/exapp/components/form/ExAppNumberTextInput.tsx` | type=number 表示 |
| テキストエリアUI | `packages/web/src/features/exapp/components/form/ExAppTextarea.tsx` | type=textarea 表示 |
| ファイル入力UI | `packages/web/src/features/exapp/components/form/ExAppInputFile.tsx` | type=file 表示 |
| セレクトUI | `packages/web/src/features/exapp/components/form/ExAppSelect.tsx` | type=select 表示 |
| チェックボックスUI | `packages/web/src/features/exapp/components/form/ExAppCheckbox.tsx` | type=checkbox 表示 |
| ラジオボタンUI | `packages/web/src/features/exapp/components/form/ExAppRadio.tsx` | type=radio 表示 |
| hidden UI | `packages/web/src/features/exapp/components/form/ExAppHidden.tsx` | type=hidden（UI非表示） |
| 型ガード | `packages/web/src/features/exapp/utils/typeGuards.ts` | isTextType 等 |
| 型変換 | `packages/web/src/features/exapp/utils/transformFormData.ts` | 数値/真偽値/カンマ区切り変換 |
| ファイル処理 | `packages/web/src/features/exapp/utils/processFormFiles.ts` | FileList→Base64 変換 |
| サイズ検証 | `packages/web/src/features/exapp/utils/validatePayloadSize.ts` | max_payload_size チェック |
| **ペイロード構築** | `packages/web/src/features/exapp/utils/buildPayload.ts` | 会話履歴・プレースホルダー置換 |
| フォーム統合 | `packages/web/src/features/exapp/components/ExAppForm.tsx` | onSubmit フロー全体 |
| **実行Lambda** | `packages/cdk/lambda/invokeExApp.ts` | 認可+APIキー取得+転送 |
| **ポーリングLambda** | `packages/cdk/lambda/pollExAppStatus.ts` | SQSバックオフポーリング |
| アプリ登録画面参考 | `packages/web/src/pages/ApiRequestDataFormat.tsx` | UI上のJSONフォーマット説明 |

---

## Delight 活用ポイント

### 1. JSON契約の標準化価値
- AIアプリ開発者は「JSON契約に沿ったAPI」を作るだけでよく、UIは自動生成される
- 行政機関向けPoC提案時に「設定JSON → 即座にUI」のデモが可能
- 低コードでの AI アプリ展開の説得力が高い

### 2. 独自 SES AI サービス展開への適用
- 源内の JSON契約をそのまま踏襲した API を SES 人材が開発
- 源内互換の Web UI が即座に使える（OSS のまま）
- または JSON契約仕様を参考に独自プラットフォームを構築

### 3. ペイロード変換ロジックの再利用
- `transformFormData`, `buildPayload`, `processFormFiles` は汎用性が高い
- 他の フロントエンドプロジェクトでそのまま利用可能

### 4. 会話履歴プロトコルの設計参考
- `conversation_histories` 配列と `sessionId` による会話継続の仕組みは、マルチターン AI アプリの標準的な設計パターン
- カスタム AI チャットボット開発時の参考実装として価値あり

### 5. 非同期実行プロトコル（SQS + ポーリング）
- 処理時間が長い AI タスク（レポート生成、大規模解析など）の非同期実行パターン
- バックオフ戦略（30秒→1分→5分→15分）は実用的で参考になる
- 最大96時間の待機に対応しており、バッチ処理系 AI アプリにも適用可能

### 注意点
- `placeholder` と `config` は string 型（JSON シリアライズ済み）で DynamoDB に保存される
- JSON契約の型安全性はフロントエンドの `GovAIFormUI*` 型と Zod スキーマで担保されているが、DynamoDB 上は生文字列
- APIキーは Secrets Manager に格納（ `{teamId}/{exAppId}` の命名規則）
- `x-user-id` ヘッダーで「安定ユーザーID」（Cognito sub のハッシュ）が渡される。AIアプリ側でユーザー識別に利用可能
