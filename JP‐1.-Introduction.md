# 1. はじめに

> 次のページ: [[2. クイックスタート|JP‐2.-Quick-Start]]

## 1.1 ERD Designer とは

ERD Designer（Entity Relationship Diagram Designer）は、データベースのエンティティ関係図（ER 図）を設計するためのツールです。テーブル構造とテーブル間のリレーションシップを、グラフィカルなインターフェースを通じて直感的に設計できます。

Eclipse 用の ER モデリングツールとして広く使用されていた [ERMaster](https://ermaster.sourceforge.net/index.html) からインスピレーションを得て開発されています。アプリケーション開発プロジェクトの初期段階において、データベース設計を効率的かつ正確に行うことを主な目的としています。

設計データは `.erd` ファイル（プレーンな JSON）として保存されるため、Git でレビューでき、AI コーディングエージェントから編集することもできます。

## 1.2 主な特徴

### グラフィカルな設計環境

マウス操作によってテーブルを配置し、ドラッグ&ドロップでリレーションシップを作成できます。キャンバスは無制限に広がり、右クリック／中クリックドラッグでパン、`Ctrl`（`Cmd`）+ ホイールでズームできます。

### 多様な出力形式

| 形式 | 内容 |
|---|---|
| DDL | 選択したデータベース向けの `CREATE TABLE` 文などを生成。テーブル・インデックス・外部キー・コメント・スキーマを個別に選択可能。条件に一致するテーブルごとの追加クエリ（DDL テンプレート）も加えられる |
| 画像 | PNG のほか、パン／ズームと Perspective 切り替えができる **interactive HTML**、および **interactive SVG** を出力 |
| テーブル定義書 | オンラインツール／VSCode 拡張では Excel（`.xlsx`）、Google Drive App では Google スプレッドシート |
| `.erd` ファイル | ERD Designer のネイティブ形式。JSON なので Git 差分がそのまま読める |

### カラム定義の再利用

- **カラムモデル（Column Share Model）**: カラムの定義（物理名・論理名・型・説明）は自動的にカラムモデルとして登録され、複数テーブルで再利用できます。型を変更すると使用中のすべてのカラムへ反映されます。
- **Column Group**: `created_at` / `updated_at` のような定型カラムのセットをまとめて定義し、テーブルへ一括追加できます。

### 大規模図の整理

- **Perspective**: テーブルとメモを機能別・フェーズ別などにグループ化し、表示を切り替えます。
- **Memo**: 前景／背景を選べる付箋。背景メモはテーブル群を囲むグルーピングにも使えます。
- **Schema**: PostgreSQL / MS SQL Server / BigQuery / Snowflake でスキーマ（データセット）を管理し、DDL に反映します。
- **キャンバス検索**: `Ctrl+F`（`Cmd+F`）でテーブル・カラム・リレーション・メモを横断検索し、該当箇所へジャンプできます。

### AI エージェント連携（Experimental）

- **Agent plugin（CLI + skill）**: Claude Code や GitHub Copilot CLI から `.erd` ファイルを直接編集できます。アプリや MCP サーバーの起動は不要です。
- **MCP サーバー**: VSCode 拡張に組み込まれた [Model Context Protocol](https://modelcontextprotocol.io/) サーバー経由で、開いている ER 図を AI アシスタントが読み書きできます。

詳細は [[14. AI エージェント連携|JP‐14.-AI-Agent-Integration]] を参照してください。

> [!NOTE]
> Agent plugin と MCP サーバーは実験的機能（Experimental）です。ツールの仕様はリリース間で変更される可能性があります。

### ダークテーマ

キャンバス上のテーマボタンで、Light、Dark、Default（OS または VS Code の設定に従う）を切り替えられます。テーブル・メモ・リレーションの色はダーク背景向けに調整されますが、`.erd` ファイルに保存された色は変更されません。

### DDL インポート（Experimental）

既存のデータベースから生成された DDL を読み込んで、自動的に ER 図を作成できます。リバースエンジニアリングやデータベースの可視化に活用できます。

> [!NOTE]
> DDL インポート機能は実験的機能（Experimental）です。ビュー・トリガー・パーティションなど、複雑な DDL 構文には対応していません。

### ERMaster（.erm）インポート

ERMaster で作成した図を直接開くと、ERD Designer の図に変換されます。詳細は [[12. インポート|JP‐12.-Import]] を参照してください。

### スキーマ検証 CLI

`@kajitiluna/erd-cli` は、`.erd` の設計を別のリビジョンや稼働中のデータベース（PostgreSQL / MySQL / MariaDB）とコマンドラインや CI から比較し、差分を埋める `CREATE TABLE` 文と `ALTER` 文の下書きも生成できます。設計の DDL を出力する（`export-ddl`）こともできます。詳細は [[15. スキーマ検証 CLI|JP‐15.-Schema-Verification-CLI]] を参照してください。

## 1.3 利用形態（エディション）

ERD Designer は 3 つの形態で利用できます。設計データの保存先と一部の機能が異なります。

| | ブラウザ（オンラインツール） | VSCode 拡張 | Google Drive App |
|---|:---|:---|:---|
| 入口 | [kajitiluna.github.io/erd-designer](https://kajitiluna.github.io/erd-designer) | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=kajitiluna.erd-designer) / [Open VSX](https://open-vsx.org/extension/kajitiluna/erd-designer) | [Google Workspace Marketplace](https://workspace.google.com/marketplace/app/erd_designer/952307856491) |
| 保存先 | ブラウザの IndexedDB | ローカルファイル（`.erd`） | Google Drive |
| 定義書の出力 | Excel | Excel | Google スプレッドシート |
| `.erd` の入出力 | エクスポート／インポート | ファイルを直接開く | Drive 上のファイルを直接開く |
| チーム共有 | — | Git でバージョン管理 | Drive で共有 |
| Agent plugin (CLI) | — | 対応 | 対応（「Sync Google Drive」併用時） |
| MCP サーバー | — | 対応 | — |

各エディションの詳しい使い方・制約は
[[13. 利用形態別ガイド|JP‐13.-Editions]] を参照してください。

## 1.4 データの保存場所とプライバシー

- **ブラウザ（オンラインツール）**: 作成した ER 図はすべてブラウザの IndexedDB に保存されます。データがオンライン上のサーバーに送信されることはありません。
- **VSCode 拡張**: ローカルファイルシステム上の `.erd` ファイルに保存されます。
- **Google Drive App**: 指定された Google Drive 上のファイルのみを更新します。Google Drive 以外の外部サーバーにデータを送信することはありません。

> [!CAUTION]
> ブラウザ版はローカルストレージに保存するため、**ブラウザのキャッシュ（サイトデータ）をクリアすると、作成した ER 図のデータは削除されます**。重要な設計は `.erd` ファイルへ書き出して保管してください。

> [!IMPORTANT]
> ブラウザ版のデータは、異なるブラウザ間・異なるマシン間では共有されません。`.erd` ファイルを書き出して、別環境でインポートしてください。

## 1.5 対応データベースと機能差

DDL エクスポート／インポートは以下のデータベースに対応しています。ER 図の作成時に選んだデータベースに応じて、入力できる項目や既定のデータ型が切り替わります。

| データベース | Schema | インデックス種別 | インデックスオプション | 自動採番の項目名 | 配列 | STRUCT |
|---|:---:|---|---|---|:---:|:---:|
| PostgreSQL | ○ | BTREE / HASH / GIST / SPGIST / GIN / BRIN | UNIQUE | Generated Always As Identity | ○ | — |
| MySQL | — | BTREE / HASH | UNIQUE / FULLTEXT / SPATIAL | Auto Increment | — | — |
| MariaDB | — | BTREE / HASH | UNIQUE / FULLTEXT / SPATIAL | Auto Increment | — | — |
| MS SQL Server | ○ | （種別指定なし。CLUSTERED を指定可） | UNIQUE | Identity | — | — |
| SQLite | — | （種別指定なし） | UNIQUE | —（rowid による採番） | — | — |
| BigQuery | ○（データセット） | インデックス非対応 | — | — | ○ | ○ |
| Snowflake | ○ | インデックス非対応 | — | Autoincrement | — | — |

そのほかの差分:

- **CHARACTER SET / COLLATE のカラム単位指定**: MySQL / MariaDB
- **複合一意制約のカラム順（ASC / DESC）指定**: MySQL / MariaDB / MS SQL Server / SQLite
- **複合一意制約そのもの**: BigQuery のみ非対応
- **NULLS FIRST / LAST の指定**: PostgreSQL

各データベース固有の DDL 出力の詳細は
[[11. エクスポート|JP‐11.-Export]] を参照してください。

> [!TIP]
> Amazon Aurora、CockroachDB、TiDB のような PostgreSQL / MySQL 互換データベースは、対応する方言を選ぶことで概ねモデリングできます。

## 1.6 前提条件と対象ユーザー

- **技術的前提条件**
  - モダンな Web ブラウザ（Chrome、Firefox 等）
  - JavaScript の有効化
  - IndexedDB 対応（ブラウザ版の場合）
  - Google Drive へのアクセス権限（Google Drive App の場合）
  - Visual Studio Code 1.105.0 以降（VSCode 拡張の場合）
- **知識的前提条件**: データベース設計の基礎知識（テーブル、カラム、主キー、外部キー、正規化、リレーションシップ等）
- **利用場面**: 新規アプリケーション開発におけるデータベース設計フェーズ、および既存データベースの可視化

## 1.7 ライセンス

ERD Designer は、Apache License 2.0 に Commons Clause License Condition v1.0 を加えたライセンスで提供されます。商用利用は可能ですが、ソフトウェア自体、またはそれを基にした製品・サービスの販売はできません。

このライセンス変更より前に公開されたリリースは、引き続き Apache License 2.0 のみが適用されます。

条件の全文は、リポジトリの [LICENSE](https://github.com/kajitiluna/erd-designer/blob/main/LICENSE) と [NOTICE](https://github.com/kajitiluna/erd-designer/blob/main/NOTICE) を参照してください。

---

> 次のページ: [[2. クイックスタート|JP‐2.-Quick-Start]]
