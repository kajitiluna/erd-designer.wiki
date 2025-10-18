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

### 2.5 インポート (新規)

#### 📸 import-menu.png
- **状態**: ⭐ 新規作成
- **内容**:
  - Importメニュー展開状態
  - Import from ERD File
  - Import from DDL
- **サイズ**: 300x200px

#### 📸 import-ddl-dialog.png
- **状態**: ⭐ 新規作成
- **内容**:
  - Import from DDLダイアログ
  - DDL入力欄
  - Comment Separator設定
  - "Check DDL"ボタン
- **サイズ**: 800x600px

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

### 7. Memo機能 (新規)

#### 📸 memo-creation.png
- **状態**: ⭐ 新規作成
- **内容**:
  - MEMOモード選択
  - キャンバス上でのメモ配置
- **サイズ**: 600x400px

#### 📸 memo-edit-dialog.png
- **状態**: ⭐ 新規作成
- **内容**:
  - メモ編集ダイアログ
  - テキスト入力
  - フォントサイズ、色の設定
  - Foreground/Background選択
- **サイズ**: 500x600px

#### 📸 memo-grouping-example.png
- **状態**: ⭐ 新規作成
- **内容**:
  - メモをBackgroundにしてテーブルグループを囲む例
  - 実際の使用例
- **サイズ**: 800x600px

### 8. Schema管理 (新規)

#### 📸 schema-list-dialog.png
- **状態**: ⭐ 新規作成
- **内容**:
  - Schema一覧ダイアログ
  - 既存Schemaのリスト
  - "Add Schema"ボタン
  - 編集・削除アイコン
- **サイズ**: 600x500px

#### 📸 schema-edit-dialog.png
- **状態**: ⭐ 新規作成
- **内容**:
  - Schema編集ダイアログ
  - Schema名入力
- **サイズ**: 400x300px

### 11.2 DDLインポート (新規)

#### 📸 ddl-import-step1.png
- **状態**: ⭐ 新規作成
- **内容**:
  - DDL入力画面
  - サンプルDDLを入力した状態
- **サイズ**: 800x600px

#### 📸 ddl-import-step2.png
- **状態**: ⭐ 新規作成
- **内容**:
  - Check DDL実行後の結果画面
  - 成功/警告/エラーの表示
- **サイズ**: 900x700px

#### 📸 ddl-import-result.png
- **状態**: ⭐ 新規作成
- **内容**:
  - インポート完了後のキャンバス
  - 生成されたテーブルとリレーション
- **サイズ**: 1200x800px

---

## 優先度

### 🔴 高優先度 (必須)

1. `edit-modes-panel.png` - 編集モードの説明に必須
2. `export-ddl-dialog.png` - DDLエクスポート説明に必須
3. `import-ddl-dialog.png` - DDLインポート説明に必須
4. `schema-list-dialog.png` - Schema機能説明に必須
5. `memo-edit-dialog.png` - Memo機能説明に必須

### 🟡 中優先度 (重要)

1. `export-menu.png` / `import-menu.png` - メニュー構成の説明
2. `table-properties-dialog.png` - Schema設定の説明
3. `relation-edit-dialog.png` - リレーション詳細説明
4. `memo-grouping-example.png` - Memo活用例

### 🟢 低優先度 (既存画像の更新)

1. 既存のスクリーンショットの確認と更新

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

## 撮影スケジュール案

### Phase 1: 高優先度 (1-2時間)

- [ ] edit-modes-panel.png
- [ ] export-ddl-dialog.png
- [ ] import-ddl-dialog.png
- [ ] schema-list-dialog.png
- [ ] memo-edit-dialog.png

### Phase 2: 中優先度 (2-3時間)

- [ ] export-menu.png
- [ ] import-menu.png
- [ ] table-properties-dialog.png
- [ ] relation-edit-dialog.png
- [ ] memo-grouping-example.png

### Phase 3: 既存画像の確認 (1-2時間)

- [ ] 既存のスクリーンショットをすべて確認
- [ ] 更新が必要な画像をリストアップ
- [ ] 再撮影

### Phase 4: その他 (必要に応じて)

- [ ] 残りの新規スクリーンショット
- [ ] 補足説明用の図

---

## チェックリスト

### 撮影前

- [ ] 最新のアプリケーションを使用
- [ ] サンプルデータを準備
- [ ] 画面サイズとズームレベルを統一

### 撮影時

- [ ] 解像度を確認
- [ ] 不要な部分をトリミング
- [ ] 明瞭に表示されているか確認

### 撮影後

- [ ] ファイル名を規則通りに設定
- [ ] 適切なディレクトリに保存
- [ ] 代替テキストを準備
- [ ] ドキュメントに挿入

---

## 次のアクション

1. Phase 1の高優先度画像から撮影開始
2. 撮影した画像をドキュメントに挿入
3. ユーザビリティを確認
4. 必要に応じて再撮影

