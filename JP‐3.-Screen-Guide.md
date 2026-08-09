# 3. 画面と基本操作

> 前: [2. クイックスタート](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%902.-Quick-Start) ／
> 次: [4. テーブルとカラム](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%904.-Tables-and-Columns)

このページは画面上の各パネル・メニューのリファレンスです。「どこに何があるか」を探すときに参照してください。

## 3.1 スタート画面

ブラウザ版のスタート画面には 3 つのボタンがあります。

- **+ Create New ER Diagram**: 図名とデータベースを指定して新規作成します。
- **Import from .erd file**: 保存済みの `.erd` ファイルを読み込みます。
- **Open sample diagram**: EC サイトを題材にしたサンプル ER 図を開きます。

スタート画面には最近編集したドキュメントの一覧も表示され、クリックすると作業を再開できます。

> [!NOTE]
> ブラウザ版のドキュメントは IndexedDB に保存され、テーブル・リレーションを変更した時点で自動保存されます。
> Google Drive App では Google Drive 上の該当ファイルへ、VSCode 拡張ではローカルの `.erd` ファイルへ保存されます。

## 3.2 タイトルパネル

  ![title-panel](images/3-01_title-panel.png)

画面左上にあり、以下を含みます。

- **データベースのロゴ**: 現在編集中のファイルのデータベース種別を表します。マウスを乗せるとデータベース名が表示されます。
- **図名フィールド**: ER 図名を表示・編集します。フォーカスを外した時点で保存されます。
- **同期インジケーター**（Google Drive App で「Sync Google Drive」が ON のときのみ）: 次回の同期までの残り時間を円弧で表します。クリックすると即時に同期します。
- **設定ボタン（⚙️）**: 以下のメニューを開きます。

| メニュー | 内容 |
|---|---|
| **Display Style** ▸ | 表示スタイルのサブメニュー（[3.5](#35-display-style表示スタイル) 参照） |
| **Sync Google Drive** | 外部からのファイル変更を取り込む（Google Drive App のみ・既定は OFF） |
| **Perspective** | Perspective 管理画面を開く |
| **Column Group** | Column Group 管理画面を開く |
| **DB Schema** | スキーマ管理画面を開く（PostgreSQL / MS SQL Server / BigQuery / Snowflake のみ表示） |
| **Import from DDL** | DDL スクリプトから ER 図をインポートする（Experimental） |

## 3.3 編集モードパネル

  ![action-panel](images/3-02_action-panel.png)

画面左側に配置され、5 つのモードを切り替えます。どのモードでも `Esc` キーで **Select** に戻ります。

### Select モード
- **目的**: 既存の要素を選択・操作する既定のモード
- **操作**:
  - クリックで単一の要素を選択（テーブル右下・リレーション付近にツールバーが表示される）
  - ドラッグで選択した要素を移動
  - ダブルクリックで編集ダイアログを開く
  - 空白部分からの矩形ドラッグ、または `Ctrl`（`Cmd`）+ クリックで複数選択

### Grab モード
- **目的**: キャンバスをパンして表示位置を移動する
- **補足**: Select モードのままでも、右クリック／中クリックドラッグでパンできます

### Table モード
- **目的**: 新しいテーブルを作成する
- **操作**: キャンバスをクリックすると、テーブル作成ダイアログが開きます

### Relation モード
- **目的**: テーブル間のリレーションを作成する
- **操作**: 親テーブルから子テーブルへドラッグする（親テーブルをクリック → 子テーブルをクリック、でも可）
- **補足**: 同じテーブルをクリックすると自己参照リレーションを作成できます

### Memo モード
- **目的**: 図にテキストのメモ（付箋）を追加する。グルーピングの囲みとしても使えます
- **操作**: キャンバスをクリックしてメモを配置します
- **前後関係**: メモは **Foreground（前景）** と **Background（背景）** を切り替えられます

## 3.4 アクションパネル

編集モードパネルの下に配置されます。

### 既定色の設定
新規作成するテーブルやメモの背景色を、あらかじめ指定します。

### Perspective セレクター
作成済みの Perspective を選ぶと、キャンバスの表示が切り替わります。「**(Default)**」ですべての要素を表示します。既定以外を選択している間はセレクターが黄色く表示されます。

### Show half-bounded line
Perspective 選択中のみ有効になるスイッチです。ON にすると、片方のテーブルだけが Perspective に含まれるリレーション線も表示されます。

### Undo / Redo
直前の操作を取り消し／再適用します。取り消せる操作がない場合はボタンが無効になります。

### Export メニュー

| メニュー | 内容 |
|---|---|
| **Export DDL** | SQL の DDL スクリプトを生成 |
| **Export image as** ▸ **PNG** | 現在のキャンバスを PNG で出力（Perspective があるときは **PNG (Current canvas)** と **PNG (All perspectives)** に分かれます） |
| **Export image as** ▸ **interactive HTML** | パン・ズーム・Perspective 切り替えができる単一 HTML ファイルを出力 |
| **Export image as** ▸ **interactive SVG** | SVG ファイルを出力 |
| **Export specification** | テーブル定義書（Excel / Google スプレッドシート）を出力 |
| **Save to ERD file** | `.erd` ファイルを出力（ブラウザ版のみ） |

> [!IMPORTANT]
> Export は既定の Perspective（**(Default)**）でのみ実行できます。Perspective を選択している間、Export ボタンは無効になり、
> 「Export is only available in the default perspective.」というツールチップが表示されます。
> Perspective ごとの画像がほしい場合は **PNG (All perspectives)** を使用してください。

## 3.5 Display Style（表示スタイル）

設定ボタン（⚙️）→「**Display Style**」で開くサブメニューです。複数の項目を続けて変更でき、メニュー外をクリックすると閉じます。設定内容は `.erd` ファイルに保存されるため、次に開いたときも維持されます。

### Name Style
テーブル名・カラム名の表示形式を選びます。

| 値 | 表示 |
|---|---|
| **Physical** | 物理名のみ |
| **Logical** | 論理名のみ |
| **Both** | `論理名 / 物理名` |

### Show Columns
キャンバスに表示するカラムを絞り込みます。俯瞰したいときに便利です。

| 値 | 表示されるカラム |
|---|---|
| **All Columns** | すべて（既定） |
| **Only PK Columns** | 主キーのみ |
| **PK or FK Columns** | 主キー、またはリレーションの子側になっているカラム |
| **No Columns** | なし（テーブル名のみ） |

この設定はキャンバス、SVG エクスポート、キャンバス検索パネルに反映されます。

> [!TIP]
> カラムを隠しているときでも、テーブルを選択してマウスを乗せると、全カラムの一覧がポップアップで表示されます。
> テーブルをドラッグしている間と、「All Columns」設定時には表示されません。

### Show Relation Names
リレーション名をキャンバス上のラベルとして表示します。ON にすると、ラベルはドラッグで移動でき、色・フォントサイズ・太字・斜体・打ち消し線を変更できます。

  ![display-style](images/3-05_display-style.png)

## 3.6 キャンバス上の情報表示

- **キーアイコン**: 主キー・外部キーのカラムに表示されます
- **データ型**: `INT`、`VARCHAR(50)` などの型情報が表示されます
- **制約**: `NOT NULL`、`UNIQUE` などが表示されます
- **複合一意制約**: 対象カラムに `+` が表示されます
- **インデックス**: 対象カラムに `*` が表示されます
- **説明**: 説明が設定されているテーブル／カラムにマウスを乗せると、ツールチップで表示されます

  ![column-constraint](images/3-03_column-constraint.png)

## 3.7 キャンバス検索

`Ctrl+F`（macOS は `Cmd+F`）、または画面右上の検索アイコンで検索パネルを開きます。

  ![search-panel](images/3-04_search-panel.png)

- 入力すると、該当する要素がキャンバス上でハイライトされます
- `Enter` で次の候補、`Shift+Enter` で前の候補へ移動します（矢印ボタンでも移動できます）
- `Esc` で検索パネルを閉じます
- 検索対象はチェックボックスで絞り込めます
  - **Table** / **Column**: 既定で ON
  - **Memo**: 既定で OFF
  - **Relation**: 既定で OFF。「Show Relation Names」が OFF の間は選択できません
- BigQuery の STRUCT カラムは、ネストしたフィールド単位で検索できます

> [!NOTE]
> テキスト入力中はキャンバスのショートカット（`Delete` や矢印キーなど）が抑制されるため、検索語の編集が妨げられません。

## 3.8 表示倍率

画面右下のスケールパネルで倍率を選択できます。`Ctrl`（`Cmd`）+ ホイールによるズームの結果もここにリアルタイムで反映されます。ツールバーは倍率にかかわらず一定のサイズで表示されます。

## 3.9 ショートカット一覧

| 操作 | Windows / Linux | macOS |
|---|---|---|
| 元に戻す | `Ctrl+Z` | `Cmd+Z` |
| やり直し | `Ctrl+Y` / `Ctrl+Shift+Z` | `Cmd+Y` / `Cmd+Shift+Z` |
| 選択要素の削除 | `Delete` / `Backspace` | `Delete` / `Backspace` |
| Select モードに戻る | `Esc` | `Esc` |
| キャンバス検索を開く | `Ctrl+F` | `Cmd+F` |
| 検索: 次 / 前の候補 | `Enter` / `Shift+Enter` | `Enter` / `Shift+Enter` |
| 検索を閉じる | `Esc` | `Esc` |
| ズーム | `Ctrl` + ホイール | `Cmd` + ホイール |
| パン | ホイール、右クリック／中クリックドラッグ | ホイール、右クリック／中クリックドラッグ |
| 複数選択 | `Ctrl` + クリック、矩形ドラッグ | `Cmd` + クリック、矩形ドラッグ |
| ダイアログの確定 | `Enter`（テキストフィールドにフォーカスがあるとき） | `Enter` |

---

> 次のページ: [4. テーブルとカラム](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%904.-Tables-and-Columns)
