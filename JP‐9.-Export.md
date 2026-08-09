# 9. エクスポート

> 前: [8. 図の整理](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%908.-Organizing-Diagram) ／
> 次: [10. インポート](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%9010.-Import)

エクスポートは、画面左のアクションパネルにある「**Export**」ボタンから行います。

| メニュー | 出力形式 |
|---|---|
| **Export DDL** | `.sql` |
| **Export image as** ▸ **PNG** | `.png` |
| **Export image as** ▸ **interactive HTML** | `.html` |
| **Export image as** ▸ **interactive SVG** | `.svg` |
| **Export specification** | `.xlsx` または Google スプレッドシート |
| **Save to ERD file** | `.erd`（ブラウザ版のみ） |

> [!IMPORTANT]
> Export は既定の Perspective（**(Default)**）でのみ実行できます。
> Perspective を選択している間、Export ボタンは無効になり、
> 「Export is only available in the default perspective.」というツールチップが表示されます。

## 9.1 DDL エクスポート

「**Export**」→「**Export DDL**」を選択します。

### 出力オプション

| オプション | 内容 |
|---|---|
| **Tables** | `CREATE TABLE` 文を生成します |
| **Indexes** | `CREATE INDEX` 文を生成します |
| **Foreign Keys** | 外部キー制約を追加する `ALTER TABLE` 文を生成します |
| **Schemas** | `CREATE SCHEMA` 文と、テーブル名へのスキーマ修飾を出力します（スキーマ対応データベースのみ表示） |
| **Comments** | テーブル・カラムのコメントを生成します |

### Comment Style

「**Comments**」を有効にすると、コメントの生成方法を選択できます。

| 値 | 内容 |
|---|---|
| **Logical Name** | 論理名のみをコメントにします（既定） |
| **Logical Name + Description** | 論理名と説明を、指定した区切り文字で連結してひとつのコメントにします |

区切り文字は自由に指定できます（既定は ` : `）。Comment Style のセレクターと区切り文字の入力欄は、「Comments」にチェックが入っているときだけ有効になります。

> [!TIP]
> ここで指定した区切り文字は、[DDL インポート](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%9010.-Import) の
> 「Comment separator」と対になります。エクスポートした DDL を再度インポートするときは、同じ区切り文字を指定してください。

### ファイル名と実行

**DDL File Name** に出力ファイル名を指定し（例: `database_schema.sql`）、「**EXPORT DDL**」ボタンをクリックするとダウンロードが始まります。

### データベース別の出力の特徴

| データベース | 主な特徴 |
|---|---|
| **PostgreSQL** | スキーマ、配列型、GIN / GiST / BRIN インデックス、`COMMENT ON` 文 |
| **MySQL** | `CHARACTER SET` / `COLLATE`、FULLTEXT / SPATIAL インデックス、`AUTO_INCREMENT`、インラインコメント |
| **MariaDB** | MySQL 互換の DDL、UUID / INET4 / INET6 型、`AUTO_INCREMENT` |
| **MS SQL Server** | スキーマ、CLUSTERED インデックス、IDENTITY カラム |
| **SQLite** | 型 affinity に基づくカラム型、rowid による自動採番（テーブルレベルの `PRIMARY KEY`）、`--` 行によるコメント、外部キーはガイダンスコメントとして出力 |
| **BigQuery** | データセット（スキーマ）、`ARRAY<T>` / `STRUCT` 型、`NOT ENFORCED` の主キー／外部キー、`OPTIONS(description=...)` コメント |
| **Snowflake** | スキーマ、インラインの `COMMENT` 構文、`AUTOINCREMENT`、半構造化型（VARIANT / OBJECT / ARRAY） |

> [!TIP]
> 生成した DDL は `psql`、`mysql`、`sqlcmd` などのコマンドラインツールや、GUI のデータベース管理ツールでそのまま実行できます。

## 9.2 画像エクスポート

「**Export**」→「**Export image as**」にマウスを乗せるとサブメニューが開きます。

### PNG

現在のキャンバスを PNG 画像として保存します。

Perspective が 1 つ以上定義されている場合、メニューは 2 つに分かれます。

- **PNG (Current canvas)**: 現在表示されている内容を 1 枚出力します
- **PNG (All perspectives)**: 各 Perspective を順番に切り替えながら、Perspective ごとに 1 ファイルずつ出力します。ファイル名は `図名 - Perspective名.png` になります

**用途**: ドキュメント（Word、Markdown など）への埋め込み、デザインレビューでの共有、プロジェクト管理ツールへのアップロード

### interactive HTML

依存ライブラリなしで単体動作する HTML ファイルを出力します。ブラウザで開くだけで以下の操作ができます。

- ドラッグによるパン、マウスホイールおよび `+` / `−` ボタンによるズーム
- **Fit** ボタンで図全体を画面に収める
- **Perspective** セレクターによる表示切り替え
- **Search tables...** にテーブル名を入力すると、該当するテーブルがハイライトされます

  ![interactive-html](images/9-01_interactive-html.png)

**ビューアのショートカット**

| キー | 動作 |
|---|---|
| `/` | 検索ボックスにフォーカス |
| `Esc` | 検索ボックスをクリアしてフォーカスを外す |
| `↑` / `↓` | 表示位置を上下に移動 |

チームメンバーへの共有や、社内 Wiki への添付に適しています。

### interactive SVG

SVG 形式で出力します。ベクター形式のため、拡大しても文字がぼやけません。

> [!NOTE]
> SVG 出力には「Display Style」の「Show Columns」設定が反映されます。カラムを隠した状態で出力すると、SVG にもそのカラムは含まれません。

## 9.3 テーブル定義書（Specification）エクスポート

「**Export**」→「**Export specification**」を選択すると、テーブル定義書を出力します。

**出力形式**

- **ブラウザ版 / VSCode 拡張**: Excel ファイル（`.xlsx`）としてダウンロード
- **Google Drive App**: Google スプレッドシートとしてホームディレクトリに作成

**シート構成**

| シート | 内容 |
|---|---|
| **Contents** | 各シートへの目次 |
| **ER Diagram** | ER 図の画像 |
| **Tables** | 全テーブルの一覧（物理名・論理名・説明） |
| **Attributes** | 全カラムの一覧 |
| テーブルごとのシート | 各テーブルのカラム定義、複合一意制約、インデックス |

**テーブルシートのカラム項目**

`Type` / `Precision` / `Scale` / `Unsigned` / `PK` / `NotNull` / `Unique` / 自動採番 / `Default` / `Foreign Key` / `Description`

自動採番の列名は、選択したデータベースの呼称（Identity、Auto Increment など）に合わせて変わります。

## 9.4 ERD ファイルエクスポート

「**Export**」→「**Save to ERD file**」を選択すると、ERD Designer のネイティブ形式（`.erd`）で保存します。

> [!IMPORTANT]
> このメニューはブラウザ版でのみ表示されます。
> VSCode 拡張と Google Drive App では、開いている `.erd` ファイルがそのまま保存先になります。

**用途**

- 定期的なバックアップ
- 別の環境（別のブラウザ、別のマシン）への移行
- バージョン管理システム（Git など）での管理
- チームメンバーとのファイル共有

`.erd` はインデント付きの JSON なので、プルリクエスト上でスキーマの変更差分をそのまま読むことができます。

---

> 次のページ: [10. インポート](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%9010.-Import)
