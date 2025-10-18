# スクリーンショット更新リスト

**作成日**: 2025年10月18日  
**目的**: ドキュメント更新に必要なスクリーンショットを管理

---

## 画像の命名規則

```
{ドキュメント}_{セクション}_{内容}.png

例:
- jp2_2-1_start-screen.png
- jp2_2-2_canvas-view.png
- jp3_3-2_edit-modes.png
```

---

## JP-2: クイックスタートガイド

### 2.1 新規作成

#### 📸 start-screen.png
- **状態**: 更新が必要か確認
- **現在**: `2_1 start.png`
- **内容**: 
  - スタート画面全体
  - "CREATE NEW ER DIAGRAM"ボタン
  - "IMPORT FROM ERD FILE"ボタン
- **サイズ**: 800x600px程度
- **注意点**: 最新のUIデザインを反映

#### 📸 new-project-dialog.png
- **状態**: ⭐ 新規作成
- **内容**:
  - "Initialize Database"ダイアログ
  - Diagram nameフィールド
  - Databaseセレクター (PostgreSQL, MySQL, MS SQL Server)
  - "START DESIGN ER DIAGRAM."ボタン
- **サイズ**: 500x400px程度

### 2.2 最初のER図作成

#### 📸 canvas-overview.png
- **状態**: 更新が必要か確認
- **現在**: `2_2 canvas.png`
- **内容**:
  - キャンバス全体
  - 左側の編集モードパネル (SELECT, GRAB, TABLE, RELATION, MEMO)
  - タイトルパネル
  - 右下のズームコントロール
- **サイズ**: 1200x800px

#### 📸 table-creation.png
- **状態**: 更新が必要か確認
- **現在**: `2_3 add-table.png`
- **内容**:
  - TABLEモード選択状態
  - テーブル名入力ダイアログ
  - Physical Name / Logical Name
- **サイズ**: 600x400px

#### 📸 column-definition.png
- **状態**: 更新が必要か確認
- **現在**: `2_4 add-columns.png`
- **内容**:
  - テーブル編集ダイアログ
  - カラム一覧
  - "Add Column"ボタン
  - カラムのプロパティ
- **サイズ**: 900x700px

#### 📸 relation-creation.png
- **状態**: ⭐ 新規作成
- **内容**:
  - RELATIONモード選択状態
  - テーブル間のドラッグ操作(矢印で示す)
  - リレーション設定ダイアログ
- **サイズ**: 800x600px

### 2.3 基本操作の概要

#### 📸 edit-modes-panel.png
- **状態**: ⭐ 新規作成
- **内容**:
  - 編集モードパネルのクローズアップ
  - SELECT, GRAB, TABLE, RELATION, MEMOの各アイコン
  - 各モードの簡単な説明
- **サイズ**: 300x400px

### 2.4 エクスポート

#### 📸 export-ddl-dialog.png
- **状態**: ⭐ 新規作成
- **内容**:
  - Export DDLダイアログ
  - ファイル名入力
  - オプション (Tables, Indexes, Foreign Keys, Comments, Schemas)
- **サイズ**: 600x500px

#### 📸 export-menu.png
- **状態**: ⭐ 新規作成
- **内容**:
  - Exportメニュー展開状態
  - Export DDL
  - Save as Image
  - Export Specification
  - Save to ERD File
- **サイズ**: 300x300px

### 2.5 SQLスクリプトの生成と出力 (更新済み)

#### 📸 export-ddl-dialog.png
- **状態**: ⭐ 新規作成（高優先度）
- **内容**:
  - Export DDLダイアログ
  - ファイル名入力欄
  - オプション (Tables, Indexes, Foreign Keys, Comments, **Schemas**)
  - "EXPORT DDL"ボタン
- **サイズ**: 600x500px
- **注意**: Schemasオプションが追加されたことを明示

### 2.6 ERDファイルの保存と読み込み (新規追加済み)

#### 📸 export-erd-menu.png
- **状態**: ⭐ 新規作成（中優先度）
- **内容**:
  - Exportメニューから"Save to ERD File"を選択
  - ファイル保存ダイアログ
- **サイズ**: 600x400px

#### 📸 import-erd-menu.png
- **状態**: ⭐ 新規作成（中優先度）
- **内容**:
  - Importメニューから"Import from ERD File"を選択
  - ファイル選択ダイアログ
- **サイズ**: 600x400px

### 2.7 DDLからのインポート (新規追加済み)

#### 📸 import-menu.png
- **状態**: ⭐ 新規作成（高優先度）
- **内容**:
  - Importメニュー展開状態
  - Import from ERD File
  - Import from DDL (Experimentalラベル付き)
- **サイズ**: 300x200px

#### 📸 import-ddl-dialog.png
- **状態**: ⭐ 新規作成（高優先度）
- **内容**:
  - Import from DDLダイアログ
  - DDL入力欄（またはファイル選択）
  - Comment Separator設定フィールド
  - "IMPORT"ボタン
- **サイズ**: 800x600px

#### 📸 import-ddl-with-comment-separator.png
- **状態**: ⭐ 新規作成（中優先度）
- **内容**:
  - Comment Separator機能の説明用
  - 入力例: `|` または `:` 等
  - コメントから論理名が抽出される様子
- **サイズ**: 700x500px

---

## JP-3: 基本操作とインターフェース

### 3.2 編集モード

#### 📸 select-mode.png
- **状態**: ⭐ 新規作成
- **内容**:
  - SELECTモード使用例
  - テーブル選択状態
  - 選択時のハイライト
- **サイズ**: 600x400px

#### 📸 grab-mode.png
- **状態**: ⭐ 新規作成
- **内容**:
  - GRABモード使用例
  - キャンバスのパン操作
- **サイズ**: 600x400px

#### 📸 memo-mode.png
- **状態**: ⭐ 新規作成
- **内容**:
  - MEMOモード使用例
  - メモの配置
- **サイズ**: 600x400px

### 4.2 テーブルのプロパティ

#### 📸 table-properties-dialog.png
- **状態**: ⭐ 新規作成
- **内容**:
  - テーブル編集ダイアログ全体
  - 基本情報タブ
  - Physical Name, Logical Name, Description
  - Schema選択 (PostgreSQL/MS SQL Serverの場合)
- **サイズ**: 800x600px

### 5. カラムの定義

#### 📸 column-edit-dialog.png
- **状態**: ⭐ 新規作成
- **内容**:
  - カラム編集ダイアログ
  - すべてのフィールド
  - Primary Key, Unique, Not Null等のチェックボックス
- **サイズ**: 600x700px

#### 📸 index-tab.png
- **状態**: ⭐ 新規作成
- **内容**:
  - INDEXタブ
  - インデックス一覧
  - "Add Index"ボタン
- **サイズ**: 700x500px

### 6. リレーションシップ

#### 📸 relation-edit-dialog.png
- **状態**: ⭐ 新規作成
- **内容**:
  - リレーション編集ダイアログ
  - Parent/Child テーブル選択
  - カラムの関連付け
  - カーディナリティ設定
  - 参照整合性オプション
- **サイズ**: 700x600px

### 7. Memo機能 (新規追加済み - 第7章)

#### 📸 memo-mode-icon.png
- **状態**: ⭐ 新規作成（高優先度）
- **内容**:
  - 編集モードパネルのMEMOモードアイコン
  - 選択状態の表示
- **サイズ**: 200x200px

#### 📸 memo-creation.png
- **状態**: ⭐ 新規作成（高優先度）
- **内容**:
  - MEMOモード選択状態
  - キャンバス上でのメモ配置（クリック後）
  - メモ作成ダイアログ
- **サイズ**: 700x500px

#### 📸 memo-edit-dialog.png
- **状態**: ⭐ 新規作成（高優先度）
- **内容**:
  - メモ編集ダイアログ全体
  - テキスト入力欄（複数行）
  - フォントサイズ選択
  - 色選択（カラーパレット）
  - サイズ調整
  - Foreground/Background ラジオボタン
- **サイズ**: 500x700px

#### 📸 memo-foreground-example.png
- **状態**: ⭐ 新規作成（中優先度）
- **内容**:
  - Foregroundモードのメモ例
  - テーブルの上に重なる様子
  - 注釈として使用している例
- **サイズ**: 600x400px

#### 📸 memo-background-grouping.png
- **状態**: ⭐ 新規作成（高優先度）
- **内容**:
  - Backgroundモードのメモ例
  - 複数のテーブルを囲んでグルーピング
  - 「ユーザー管理モジュール」等のラベル
  - 実用的な使用例
- **サイズ**: 900x600px

### 8. Schema管理 (新規追加済み - 第8章)

#### 📸 settings-button.png
- **状態**: ⭐ 新規作成（中優先度）
- **内容**:
  - 画面右上の設定ボタン（⚙️）
  - クリック可能であることを示す
- **サイズ**: 200x150px

#### 📸 schema-management-settings.png
- **状態**: ⭐ 新規作成（高優先度）
- **内容**:
  - 設定画面内の「Schema Management」セクション
  - Schema一覧
  - "Add Schema"ボタン
  - 編集・削除アイコン
- **サイズ**: 700x500px

#### 📸 schema-create-dialog.png
- **状態**: ⭐ 新規作成（高優先度）
- **内容**:
  - Schema作成ダイアログ
  - Schema名入力フィールド
  - OKボタン
- **サイズ**: 400x300px

#### 📸 table-schema-assignment.png
- **状態**: ⭐ 新規作成（高優先度）
- **内容**:
  - テーブル編集ダイアログ
  - Schemaフィールドのドロップダウン
  - 利用可能なSchema一覧
- **サイズ**: 700x500px

#### 📸 schema-in-ddl.png
- **状態**: ⭐ 新規作成（中優先度）
- **内容**:
  - DDLエクスポート結果
  - スキーマ名を含むCREATE TABLE文
  - 例: `CREATE TABLE user_management.users (...)`
- **サイズ**: 800x400px

### 10. Import機能 (新規追加済み - 第10章)

#### 📸 import-menu-expanded.png
- **状態**: ⭐ 新規作成（高優先度）
- **内容**:
  - Importメニュー完全展開
  - Import from ERD File
  - Import from DDL (Experimental)
  - 各メニュー項目が明確に見える
- **サイズ**: 350x250px

#### 📸 erd-file-import-dialog.png
- **状態**: ⭐ 新規作成（中優先度）
- **内容**:
  - ERDファイル選択ダイアログ
  - .erdファイルの選択
  - インポートボタン
- **サイズ**: 600x400px

#### 📸 ddl-import-full-dialog.png
- **状態**: ⭐ 新規作成（高優先度）
- **内容**:
  - DDLインポートダイアログ全体
  - DDL入力欄（テキストエリア）またはファイル選択
  - Comment Separator入力フィールド
  - サンプルDDLを入力した状態
  - "IMPORT"ボタン
- **サイズ**: 900x700px

#### 📸 comment-separator-example.png
- **状態**: ⭐ 新規作成（中優先度）
- **内容**:
  - Comment Separatorの具体例
  - 入力: `COMMENT ON COLUMN users.username IS 'ユーザー名 | ログイン時に使用';`
  - Separator: `|`
  - 結果: 論理名「ユーザー名」、説明「ログイン時に使用」
- **サイズ**: 800x300px

#### 📸 ddl-import-success.png
- **状態**: ⭐ 新規作成（高優先度）
- **内容**:
  - DDLインポート成功後のキャンバス
  - 生成されたテーブルとリレーション
  - 自動配置された様子
- **サイズ**: 1200x800px

#### 📸 ddl-import-warning.png
- **状態**: ⭐ 新規作成（中優先度）
- **内容**:
  - DDLインポート時の警告メッセージ例
  - 一部の構文が解析できなかった場合
  - Warningダイアログ
- **サイズ**: 600x400px

### 12. ベストプラクティス (新規追加済み - 第12章)

#### 📸 naming-convention-example.png
- **状態**: ⭐ 新規作成（低優先度）
- **内容**:
  - 命名規則の良い例と悪い例
  - テーブル名、カラム名の例
  - スネークケースの使用例
- **サイズ**: 800x500px
- **注**: 図解やテキストベースでも可

#### 📸 normalization-example.png
- **状態**: ⭐ 新規作成（低優先度）
- **内容**:
  - 正規化の例
  - 正規化前と後のテーブル構造
- **サイズ**: 900x600px
- **注**: 図解やテキストベースでも可

---

## 優先度（2025-10-18更新）

### 🔴 高優先度 (必須 - 新機能の説明に不可欠)

**JP-2関連**
1. `edit-modes-panel.png` - 編集モード（2.3）の説明に必須
2. `export-ddl-dialog.png` - DDLエクスポート（2.5）のSchemasオプション説明に必須
3. `import-menu.png` - インポートメニュー（2.6, 2.7）の説明に必須
4. `import-ddl-dialog.png` - DDLインポート（2.7）の説明に必須

**JP-3関連**
5. `memo-edit-dialog.png` - Memo機能（第7章）の説明に必須
6. `memo-background-grouping.png` - Memo活用例（第7章）に必須
7. `schema-management-settings.png` - Schema管理（第8章）の説明に必須
8. `schema-create-dialog.png` - Schema作成（第8章）の説明に必須
9. `table-schema-assignment.png` - テーブルへのSchema割り当て（第8章）に必須
10. `ddl-import-full-dialog.png` - DDLインポート詳細（第10章）の説明に必須
11. `ddl-import-success.png` - DDLインポート結果（第10章）の説明に必須

### 🟡 中優先度 (重要 - ユーザー理解を助ける)

**JP-2関連**
1. `export-erd-menu.png` - ERDファイル保存（2.6）の説明
2. `import-erd-menu.png` - ERDファイル読み込み（2.6）の説明
3. `import-ddl-with-comment-separator.png` - Comment Separator機能（2.7）の説明

**JP-3関連**
4. `memo-mode-icon.png` - MEMOモードアイコン
5. `memo-creation.png` - Memo作成手順
6. `memo-foreground-example.png` - Foregroundモードの例
7. `settings-button.png` - 設定画面へのアクセス
8. `schema-in-ddl.png` - DDL出力結果のSchema表示
9. `erd-file-import-dialog.png` - ERDファイルインポート
10. `comment-separator-example.png` - Comment Separator具体例
11. `ddl-import-warning.png` - DDLインポート警告例
12. `table-properties-dialog.png` - テーブルプロパティとSchema設定
13. `relation-edit-dialog.png` - リレーション詳細設定

### 🟢 低優先度 (補足・既存画像の更新)

**既存スクリーンショットの確認**
1. `start-screen.png` (2_1 start.png) - 最新UIとの整合性確認
2. `canvas-overview.png` (2_2 canvas.png) - 編集モードパネルの確認
3. `table-creation.png` (2_3 add-table.png) - 最新UIとの整合性確認
4. `column-definition.png` (2_4 add-columns.png) - 最新UIとの整合性確認

**補足図**
5. `naming-convention-example.png` - ベストプラクティス（第12章）
6. `normalization-example.png` - 正規化の例（第12章）

---

## 撮影時の注意事項

### 共通ルール

1. **解像度**: 実際のサイズの2倍で撮影(Retina対応)
2. **背景**: 白または淡いグレー
3. **フォント**: 明瞭に読める大きさ
4. **ウィンドウ**: 余計な部分は含めない
5. **カーソル**: 基本的には含めない(操作を示す場合のみ)

### サンプルデータ

- **テーブル名**: users, posts, comments等
- **カラム名**: id, name, email, created_at等
- **説明文**: 簡潔でわかりやすい日本語

### ファイル形式

- **形式**: PNG
- **圧縮**: 適度に圧縮(品質を保つ)
- **代替テキスト**: 必ず設定

---

## 撮影スケジュール案（2025-10-18更新）

### Phase 1: 高優先度（新機能の必須画像） - 2-3時間

**編集モードとメニュー**
- [ ] edit-modes-panel.png
- [ ] import-menu.png

**DDLエクスポート・インポート**
- [ ] export-ddl-dialog.png（Schemasオプション付き）
- [ ] import-ddl-dialog.png → `ddl-import-full-dialog.png`に変更
- [ ] ddl-import-success.png

**Memo機能（第7章）**
- [ ] memo-edit-dialog.png
- [ ] memo-background-grouping.png

**Schema管理（第8章）**
- [ ] schema-management-settings.png
- [ ] schema-create-dialog.png
- [ ] table-schema-assignment.png

### Phase 2: 中優先度（理解を助ける画像） - 2-3時間

**ERDファイル管理**
- [ ] export-erd-menu.png
- [ ] import-erd-menu.png

**DDLインポート補足**
- [ ] import-ddl-with-comment-separator.png
- [ ] comment-separator-example.png
- [ ] ddl-import-warning.png

**Memo機能補足**
- [ ] memo-mode-icon.png
- [ ] memo-creation.png
- [ ] memo-foreground-example.png

**Schema管理補足**
- [ ] settings-button.png
- [ ] schema-in-ddl.png

**その他**
- [ ] erd-file-import-dialog.png
- [ ] table-properties-dialog.png
- [ ] relation-edit-dialog.png

### Phase 3: 既存画像の確認と更新 - 1-2時間

- [ ] start-screen.png (2_1 start.png) - 最新UIとの整合性確認
- [ ] canvas-overview.png (2_2 canvas.png) - 編集モードパネルの確認
- [ ] table-creation.png (2_3 add-table.png) - 確認
- [ ] column-definition.png (2_4 add-columns.png) - 確認
- [ ] 更新が必要な場合は再撮影

### Phase 4: 補足図（必要に応じて） - 1時間

- [ ] naming-convention-example.png（ベストプラクティス）
- [ ] normalization-example.png（ベストプラクティス）
- [ ] その他、説明を補足する図

### 合計推定時間: 6-9時間

**推奨アプローチ**:
1. Phase 1を優先的に完了させる（最も重要）
2. 撮影した画像をドキュメントに即座に挿入してレビュー
3. 問題があれば即座に再撮影
4. Phase 2以降は段階的に進める

---

## チェックリスト

### 撮影前

- [ ] 最新のアプリケーションを起動（`npm run dev`）
- [ ] ブラウザのズームレベルを100%に設定
- [ ] サンプルデータを準備
  - テーブル: users, posts, comments, categories
  - カラム: id, name, email, created_at, updated_at
  - Schema: user_management, content_management
- [ ] 画面サイズを統一（推奨: 1920x1080）

### 撮影時

- [ ] 解像度を確認（Retina対応の場合2倍）
- [ ] 不要な部分（タスクバー、通知等）をトリミング
- [ ] テキストが明瞭に読めるか確認
- [ ] ダイアログやメニューが完全に表示されているか確認
- [ ] 余白が適切か確認

### 撮影後

- [ ] ファイル名を命名規則通りに設定
- [ ] PNGフォーマットで保存
- [ ] 適度に圧縮（品質90%程度）
- [ ] `images/`ディレクトリに保存
- [ ] 代替テキストを準備
- [ ] ドキュメントに挿入
- [ ] プレビューで確認

### ドキュメント挿入時

- [ ] Markdownの画像構文を使用: `![代替テキスト](画像パス)`
- [ ] 代替テキストは内容を簡潔に説明
- [ ] 画像の前後に説明文を追加
- [ ] 必要に応じてキャプションを追加

---

## 次のアクション（2025-10-18時点）

### 即座に実施すべき作業

1. ✅ **ドキュメント更新完了**（JP-1, JP-2, JP-3）
2. ✅ **チェックリスト更新完了**（本ファイル含む）
3. 🔄 **Phase 1スクリーンショット撮影開始**
   - 高優先度の11枚から着手
   - 推定時間: 2-3時間

### 今週中に完了すべき作業

4. Phase 1スクリーンショットのドキュメント挿入
5. Phase 2スクリーンショット撮影（中優先度）
6. 実装との整合性確認

### 今後検討すべき作業

7. Phase 3: 既存画像の更新
8. Phase 4: 補足図の作成
9. Home.mdの更新
10. 最終レビューとリンクチェック

---

## 進捗管理

| フェーズ | 画像数 | 完了数 | 進捗率 | ステータス |
|---------|--------|--------|--------|-----------|
| Phase 1 | 11枚 | 0枚 | 0% | ⏳ 未着手 |
| Phase 2 | 13枚 | 0枚 | 0% | ⏳ 未着手 |
| Phase 3 | 4枚 | 0枚 | 0% | ⏳ 未着手 |
| Phase 4 | 2枚 | 0枚 | 0% | ⏳ 未着手 |
| **合計** | **30枚** | **0枚** | **0%** | ⏳ 未着手 |

**最終更新**: 2025-10-18

