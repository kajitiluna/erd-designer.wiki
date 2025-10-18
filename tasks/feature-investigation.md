# 機能調査結果

**調査日**: 2025年10月18日  
**対象バージョン**: 最新のmainブランチ

---

## Export機能

### DDL Export

**ファイル**: `src/features/editor/ExportDdlView.tsx`

#### サポートされるオプション

- [ ] **Tables**: CREATE TABLE文の出力
- [ ] **Indexes**: CREATE INDEX文の出力
- [ ] **Foreign Keys**: ALTER TABLE文による外部キー制約の追加
- [ ] **Comments**: COMMENT文の出力
- [ ] **Schemas**: スキーマを含む出力 (PostgreSQL, MS SQL Serverのみ)

#### ファイル出力

- ファイル名のカスタマイズ可能
- `.sql` または `.ddl` 拡張子
- ブラウザのダウンロード機能を使用

#### バリデーション

- カラムが存在しないテーブルはエラー
- エラーがある場合はExportボタンが無効化

#### 調査メモ

```typescript
// TODO: 実際のコードから詳細を確認して記載
```

---

### PNG Image Export

**ファイル**: `src/features/canvas/` (要調査)

#### 機能概要

- [ ] キャンバス全体を画像として出力
- [ ] 使用ライブラリ: html2canvas
- [ ] 出力形式: PNG

#### 調査メモ

```typescript
// TODO: 実装を確認
```

---

### Specification Export

**ファイル**: `src/features/spec/`

#### オンラインツール

- 出力形式: **Excel (.xlsx)**
- ライブラリ: exceljs

#### Google Drive App

- 出力形式: **Google Spreadsheet**
- Google Sheets API使用

#### 含まれる情報

- [ ] テーブル一覧
- [ ] カラム定義
- [ ] インデックス情報
- [ ] リレーション情報
- [ ] (要確認) その他

#### 調査メモ

```typescript
// TODO: 両方の実装を比較
```

---

### ERD File Export

**ファイル**: (要調査)

#### 機能概要

- [ ] ERD Designer独自形式
- [ ] 拡張子: `.erd`
- [ ] JSON形式?
- [ ] 含まれる情報: すべての設計情報

#### 調査メモ

```typescript
// TODO: ファイル形式を確認
```

---

## Import機能

### DDL Import (Experimental)

**ファイル**: `src/features/editor/ImportFromDdlView.tsx`, `src/models/ddl-loader.ts`

#### 機能概要

- 既存のDDLからER図を自動生成
- **Experimental**機能として提供

#### フロー

1. DDLテキストの入力
2. Comment Separatorの設定(オプション)
3. DDL解析(Check DDL)
4. 結果確認
5. インポート実行

#### Comment Separator機能

- コメントを論理名と説明に分割
- 区切り文字を指定可能
- 例: `:`を区切り文字とすると、`ユーザーID:システム内で一意な識別子`が分割される

#### サポートされる構文

- [ ] CREATE TABLE
- [ ] CREATE INDEX
- [ ] ALTER TABLE (外部キー制約)
- [ ] COMMENT
- [ ] (要確認) その他

#### パーサー

- ライブラリ: node-sql-parser
- PostgreSQL, MySQL, MS SQL Serverに対応

#### 制限事項

- [ ] DDL内で定義されていないテーブルへの参照は非サポート
- [ ] すべてのDDL構文がサポートされているわけではない
- [ ] (要確認) その他

#### エラーハンドリング

- 結果サマリーの表示
  - Success: 成功
  - Warning: 警告付きで成功
  - Skipped: スキップ
  - Failure: 失敗

#### 調査メモ

```typescript
// TODO: ddl-loader.tsの詳細な実装を確認
```

---

### ERD File Import

**ファイル**: (要調査)

#### 機能概要

- `.erd`ファイルの読み込み
- 完全な設計情報の復元

#### 調査メモ

```typescript
// TODO: 実装を確認
```

---

## Schema管理機能

**ファイル**: `src/features/editor/DbSchemaView.tsx`, `src/models/database/DbSchemaModel.ts`

#### サポートするDBMS

- PostgreSQL: ✅
- MySQL: ❌ (Schemaの概念が異なる)
- MS SQL Server: ✅

#### 機能

- [ ] Schemaの一覧表示
- [ ] Schemaの作成
- [ ] Schemaの編集(名前変更)
- [ ] Schemaの削除
- [ ] Schemaの並び替え
- [ ] デフォルトSchemaの設定

#### テーブルへの割り当て

- テーブル編集ダイアログでSchemaを選択
- Schemaが設定されている場合、DDL出力時に反映

#### 調査メモ

```typescript
// TODO: DbSchemaView.tsxの実装を確認
```

---

## Memo機能

**ファイル**: `src/features/canvas/StickyMemoView.tsx`, `src/models/MemoViewModel.ts`

#### 機能概要

- キャンバス上にテキストメモを配置
- グルーピングやアノテーションとして使用

#### 作成方法

1. MEMOモードを選択
2. キャンバス上でクリック
3. メモを配置

#### カスタマイズ可能な項目

- [ ] テキスト内容
- [ ] フォントサイズ
- [ ] 背景色
- [ ] 前景色
- [ ] サイズ(幅・高さ)
- [ ] 前後関係(Foreground/Background)

#### 前後関係

- **Foreground**: 他の要素の前面に表示
- **Background**: 他の要素の背後に表示
- 用途: グルーピングの囲みとして使用

#### 調査メモ

```typescript
// TODO: MemoViewModelの詳細を確認
```

---

## 編集モード

**ファイル**: `src/features/canvas/ControlPanel.tsx`, `src/models/EditMode.ts`

### SELECT モード

- デフォルトモード
- 要素の選択・移動
- ダブルクリックで編集

### GRAB モード

- キャンバスのパン(移動)
- ドラッグで表示範囲を変更

### TABLE モード

- テーブルの作成
- クリックでテーブルを配置

### RELATION モード

- リレーションの作成
- テーブル間をドラッグまたはクリック

### MEMO モード

- メモの作成
- クリックでメモを配置

#### 調査メモ

```typescript
// TODO: 各モードの詳細な挙動を確認
```

---

## Google Drive連携

**ファイル**: `src/features/GoogleDriveApplication.tsx`, `src/features/gdrive/`

### 認証

- OAuth 2.0 Implicit Flow
- 必要なスコープ: Google Drive API

### ファイル操作

- `.erd`ファイルの読み書き
- Google Drive上に保存

### Spreadsheet出力

- テーブル定義書をGoogle Spreadsheetとして出力
- Excel形式との違い

### 同時編集の制限

- 楽観的並行性制御
- 先に保存された内容が優先
- 複数ユーザーでの同時編集は非推奨

#### 調査メモ

```typescript
// TODO: Google Drive APIの使用方法を確認
```

---

## その他の機能

### Undo/Redo

**ファイル**: `src/context/ErdDocumentsHolderContext.ts`

- ショートカット:
  - Undo: Ctrl+Z (Cmd+Z)
  - Redo: Ctrl+Y, Ctrl+Shift+Z (Cmd+Y, Cmd+Shift+Z)
- 履歴の管理方法: (要確認)

### Display Style

- Physical: 物理名のみ表示
- Logical: 論理名のみ表示
- Both: 両方表示

### カラーカスタマイズ

- テーブルヘッダーの色
- リレーション線の色
- メモの色

---

## 調査が必要な項目

- [ ] PNG Export の詳細実装
- [ ] ERD Fileの形式とImport/Exportの詳細
- [ ] Undo/Redoの履歴管理方法
- [ ] Specification Exportの詳細な出力内容
- [ ] その他の細かい機能

---

## 次のアクション

1. 上記の「調査が必要な項目」を実際のコードで確認
2. 各セクションの「調査メモ」を埋める
3. スクリーンショットが必要な箇所をマーク
4. この調査結果を基にドキュメントを更新

