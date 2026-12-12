# 2. クイックスタート

> 前: [[1. はじめに|JP‐1.-Introduction]] ／
> 次: [[3. 画面と基本操作|JP‐3.-Screen-Guide]]

## 2.1 まずサンプルを開いてみる

図を描く前に動きを確かめたい場合は、スタート画面の「**Open sample diagram**」をクリックしてください。EC サイトを題材にした ER 図がその場で開きます。テーブルの移動、カラムの編集、DDL 出力などを一通り試せます。

## 2.2 新規 ER 図の作成

1. **ツールへのアクセス**: ブラウザで [kajitiluna.github.io/erd-designer](https://kajitiluna.github.io/erd-designer) を開きます。

   ![start page](images/2-01_start.png)

   > [!NOTE]
   > ERD Designer はドキュメントの保存にブラウザの IndexedDB を利用するため、IndexedDB の利用許可に関する通知が表示される場合があります。

2. **作成の開始**: スタート画面の「**+ Create New ER Diagram**」ボタンをクリックします。

3. **プロジェクト設定**: 表示されたダイアログで以下を設定します。
   - **Diagram name**: プロジェクト名やシステム名など、識別しやすい名前
   - **Database**: 対象のデータベース（PostgreSQL / MySQL / MariaDB / MS SQL Server / SQLite / BigQuery / Snowflake）

   ![create-dialog](images/2-01b_create-dialog.png)

   > [!IMPORTANT]
   > データベースの種類は、選択できるデータ型・インデックス種別・スキーマの有無などを決めます。作成後に変更することは想定されていないため、最初に正しく選択してください。

   > [!NOTE]
   > 以降の手順では、図名を `sample-db`、データベースを **PostgreSQL** として説明します。
   > 選択できるデータ型の名称はデータベースによって異なります。

4. **作成の完了**: 「**Start design ER Diagram.**」ボタンをクリックすると、新しいキャンバスが表示されます。

   ![canvas](images/2-02_canvas.png)

> [!TIP]
> VSCode 拡張では、拡張子 `.erd` の空ファイルを作成して開くと同じダイアログが表示されます。
> Google Drive App では Google Drive 上で新規 ERD ファイルを作成します。詳しくは
> [[13. 利用形態別ガイド|JP‐13.-Editions]] を参照してください。

## 2.3 最初の ER 図作成（5分で完了）

シンプルなブログシステムのデータベース設計を例に、基本操作を体験します。

### ステップ 1: user テーブルの作成（1分）

1. 編集モードパネルから「**Table**」を選択します（`T` キーでも切り替わります）。
2. キャンバスの空いている場所をクリックします。
3. テーブル名の入力欄に `user` と入力します。

   ![add-table](images/2-03_add-table.png)

4. 「**OK**」をクリックしてテーブル作成を確定します。テキストフィールドにフォーカスがある状態で `Enter` を押すか、ダイアログ内のどこからでも `Ctrl+Enter`（`Cmd+Enter`）を押しても確定できます。
   確定後、編集モードは Select に戻ります。

### ステップ 2: user テーブルのカラム定義（2分）

1. 編集モードパネルから「**Select**」を選択します（`Esc` キーでも切り替わります）。
2. 作成した `user` テーブルをダブルクリックして、テーブル編集ダイアログを開きます。
3. 「**Add Column**」ボタンをクリックして、以下のカラムを順に追加します。

   | Physical Name | Column Type | Precision | 制約 |
   |---|---|---|---|
   | `user_id` | `integer` | — | Primary Key |
   | `username` | `varchar (n)` | 50 | Not Null, Unique |
   | `email` | `varchar (n)` | 255 | Not Null, Unique |
   | `password_hash` | `text` | — | Not Null |
   | `created_at` | `timestamp with time zone` | — | Not Null, Default Value = `CURRENT_TIMESTAMP` |
   | `updated_at` | `timestamp with time zone` | — | Not Null, Default Value = `CURRENT_TIMESTAMP` |

   > [!TIP]
   > `varchar (n)` のように `(n)` が付く型を選ぶと **Precision** 欄が入力できるようになります。
   > `(n)` の付かない `varchar` は桁数を持たない型なので、Precision 欄は無効のままです。

   ![add-columns](images/2-04_add-columns.png)

   > [!NOTE]
   > 「Primary Key」にチェックを入れると「Not Null」は自動的に有効となり、変更できなくなります。

4. 各カラムを設定したら「**OK**」ボタンをクリックして保存します。

### ステップ 3: post テーブルの作成とリレーション設定（2分）

1. 再び「**Table**」を選択し（`T` キーでも可）、キャンバスの空いている場所をクリックします。
2. テーブル名に `post` と入力します。
3. post テーブルに以下のカラムを追加します。

   | Physical Name | Column Type | Precision | 制約 |
   |---|---|---|---|
   | `post_id` | `integer` | — | Primary Key |
   | `user_id` | `integer` | — | Not Null（外部キー用・次の手順で再利用します） |
   | `title` | `varchar (n)` | 200 | Not Null |
   | `content` | `text` | — | — |
   | `published` | `boolean` | — | Not Null, Default Value = `FALSE` |
   | `created_at` | `timestamp with time zone` | — | Default Value = `CURRENT_TIMESTAMP` |
   | `updated_at` | `timestamp with time zone` | — | Default Value = `CURRENT_TIMESTAMP` |

   `user_id` は user テーブルで定義した `user_id` と同じ定義なので、既存の**カラムモデル**を再利用できます。

   - 「**Add Column**」でダイアログを開き、「Create new column :」の右にある検索アイコンをクリックします。
     ![click-search](images/2-05_click-search.png)
   - Search column model ダイアログでキーワードを入力して絞り込み、再利用したい `user_id` を選択して「**OK**」をクリックします。
     ![select-existed-column](images/2-06_select-existed-column.png)
   - `user_id` の定義が反映されます。Primary Key / Not Null / Unique はテーブルごとの設定なので再利用されません。必要に応じて個別に指定してください。
     ![reuse-column](images/2-07_reuse-column.png)

     > [!NOTE]
     > 再利用したカラムは同じ定義を参照します。post テーブル側で `user_id` の型を変更すると、user テーブルの `user_id` にも同じ変更が反映されます。

4. **リレーションの作成**: 編集モードパネルから「**Relation**」を選択します（`R` キーでも切り替わります）。
5. user テーブルの上でマウスボタンを押し、押したまま post テーブルまでドラッグします（user テーブルをクリック → post テーブルをクリック、でも作成できます）。

   ![add-relation](images/2-08_add-relation.gif)

6. リレーション設定ダイアログで、`user.user_id` に対する **Foreign column** として `post.user_id` を選択し（Foreign column を選ぶまで「**OK**」は押せません）、「**OK**」をクリックします。

   ![edit-relation](images/2-09_edit-relation.png)

## 2.4 編集モードの概要

ERD Designer には 5 つの編集モードがあり、編集モードパネル（既定では画面左）またはキーで切り替えます。

| モード | キー | 用途 |
|---|---|---|
| **Select** | `Esc` | テーブル・リレーション・メモを選択、移動、編集する既定のモード |
| **Grab** | `G` | キャンバス全体をドラッグしてパンするモード |
| **Table** | `T` | クリックした位置に新しいテーブルを作成するモード |
| **Relation** | `R` | 親テーブルから子テーブルへドラッグしてリレーションを作成するモード |
| **Memo** | `M` | クリックした位置にメモ（付箋）を配置するモード |

> [!TIP]
> どのモードでも `Esc` キーを押すと Select モードに戻ります。新規テーブルやリレーションのダイアログを確定した後も Select モードに戻るため、
> 続けて作成するときは再度 `T` や `R` を押します。キーは修飾キーを押している間と、テキストフィールドにフォーカスがある間は無効です。
> すべてのショートカットは [[4. キーボードショートカット|JP‐4.-Keyboard-Shortcuts]] を参照してください。

> [!TIP]
> 画面左の編集モードパネルは、キャンバスを広く使うために小さくできます。パネル上部のハンドルをダブルクリックすると、
> 画面左下に横並びで表示されるコンパクト表示に切り替わります（もう一度ダブルクリックすると元に戻ります）。
> ハンドルをドラッグすると、パネルを好きな位置へ動かせます。選んだ表示形式は次回以降も記憶されます。
> 詳しくは [[3. 画面と基本操作|JP‐3.-Screen-Guide]] の「3.11 コントロールパネル」を参照してください。
>
> ![control-panel-compact](images/3-08_control-panel-compact.png)

## 2.5 キャンバスの基本操作

| 操作 | 方法 |
|---|---|
| スクロール（パン） | マウスホイール、または右クリック／中クリックでドラッグ |
| 横スクロール | `Shift` + ホイール（全 OS 共通） |
| ズーム | `Ctrl` + ホイール（macOS は `Cmd` + ホイール）、または画面右下のスケール選択 |
| テーブルの移動 | Select モードでテーブルをドラッグ |
| 複数選択 | 空白部分から矩形ドラッグ、または `Ctrl`（`Cmd`）を押しながらクリック |
| 要素の編集 | ダブルクリック、または選択後に表示されるツールバーの編集アイコン |
| 要素の削除 | 選択して `Delete` / `Backspace`、またはツールバーの削除アイコン |
| 検索 | `Ctrl+F`（`Cmd+F`）、または画面右上の検索アイコン |

キャンバスは無制限に広がるため、テーブルを配置できる範囲に上限はありません。

## 2.6 DDL の生成と出力

1. 画面左のパネルから「**Export**」→「**Export DDL**」を選択します。
2. 生成するオブジェクトを選択します。
   - **Tables**: `CREATE TABLE` 文（通常は ON）
   - **Indexes**: `CREATE INDEX` 文（性能面から推奨: ON）
   - **Foreign Keys**: 外部キー制約を追加する `ALTER TABLE` 文（推奨: ON）
   - **Schemas**: スキーマ名を含める（スキーマ対応データベースのみ）
   - **Table templates**: 条件に一致するテーブルごとの追加クエリ（[[11. エクスポート|JP‐11.-Export]] を参照）
   - **Comments**: テーブル・カラムのコメント。ON にすると **Comment Style** を選べます
     - **Logical Name**: 論理名のみをコメントにする（既定）
     - **Logical Name + Description**: 論理名と説明を区切り文字で連結する
3. **DDL File Name** に出力ファイル名を指定します（例: `database_schema.sql`）。
4. 「**EXPORT DDL**」ボタンをクリックすると、SQL ファイルがダウンロードされます。

> [!TIP]
> 生成した DDL は `psql`、`mysql`、`sqlcmd` などのコマンドラインツールや、GUI のデータベース管理ツールでそのまま実行できます。

## 2.7 画像・定義書の出力

- **Export** → **Export image as** → **PNG** / **interactive HTML** / **interactive SVG**
  - **interactive HTML** は、ブラウザで開いてパン・ズーム・Perspective 切り替えができる単一ファイルです。依存ライブラリなしで共有できます。
- **Export** → **Export specification**: テーブル定義書（Excel または Google スプレッドシート）を出力します。

詳細は [[11. エクスポート|JP‐11.-Export]] を参照してください。

## 2.8 ERD ファイルの保存と読み込み

**保存（ブラウザ版）**

1. 「**Export**」→「**Save to ERD file**」を選択します。
2. `.erd` ファイルとしてダウンロードされます。テーブル定義・リレーション・配置情報がすべて含まれます。

**読み込み（ブラウザ版）**

1. スタート画面で「**Import from .erd / .erm file**」を選択します。
2. 保存した `.erd` ファイルを選択すると、ER 図が復元されます。ERMaster の `.erm` ファイルは新しい ER 図に変換されます。

> [!NOTE]
> VSCode 拡張と Google Drive App では `.erd` ファイルを直接開いて編集するため、この操作は不要です。

## 2.9 DDL からのインポート（Experimental）

既存のデータベースから生成した DDL を読み込んで、ER 図を自動作成できます。

1. タイトルパネルの設定ボタン（⚙️）→「**Import from DDL**」を選択します。
2. DDL テキストを貼り付けます。
3. 必要に応じて「**Comment separator**」を設定します（カラムコメントから論理名と説明を分離する場合）。
4. 「**Check DDL**」で解析し、問題がなければ「**Import**」をクリックします。

> [!NOTE]
> DDL インポートは実験的機能です。取り込み後は生成された ER 図を確認し、必要に応じて手動で調整してください。
> 詳細と制限事項は [[12. インポート|JP‐12.-Import]] を参照してください。

---

> 次のページ: [[3. 画面と基本操作|JP‐3.-Screen-Guide]]
