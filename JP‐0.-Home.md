# ERD Designer Wiki

[[English version here|Home]]

**ERD Designer** は、データベースのER図をブラウザ・VSCode・Google Drive 上で設計できるオープンソースのツールです。
[ERMaster](https://ermaster.sourceforge.net/index.html) にインスピレーションを得ています。

### ▶ [今すぐ試す — kajitiluna.github.io/erd-designer](https://kajitiluna.github.io/erd-designer)

---

## 目的から探す

| やりたいこと | ページ |
|---|---|
| まず動かしてみる | [2. クイックスタート](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%902.-Quick-Start) |
| 画面の見方・ショートカットを知る | [3. 画面と基本操作](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%903.-Screen-Guide) / [4. キーボードショートカット](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%904.-Keyboard-Shortcuts) |
| テーブル・カラムを定義する | [5. テーブルとカラム](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%905.-Tables-and-Columns) |
| 一意制約・インデックスを設定する | [6. 制約とインデックス](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%906.-Constraints-and-Indexes) |
| リレーションを引く | [7. リレーションシップ](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%907.-Relationships) |
| カラム定義を使い回す | [8. カラムの共有と再利用](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%908.-Column-Share-and-Group) |
| スキーマ（データセット）を管理する | [9. スキーマ](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%909.-Schemas) |
| 大きな図を整理する | [10. 図の整理](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%9010.-Organizing-Diagram) |
| DDL・画像・定義書を出力する | [11. エクスポート](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%9011.-Export) |
| 既存DDLから図を起こす | [12. インポート](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%9012.-Import) |
| ブラウザ / VSCode / Drive の違いを知る | [13. 利用形態別ガイド](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%9013.-Editions) |
| AI エージェントに編集させる | [14. AI エージェント連携](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%9014.-AI-Agent-Integration) |
| 設計をデータベースや別のリビジョンと照合する（CI） | [15. スキーマ検証 CLI](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%9015.-Schema-Verification-CLI) |
| 困ったときに | [16. FAQ](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%9016.-FAQ) |

> [!TIP]
> ページ内の語句を探すときは、GitHub Wiki 右上の検索、またはブラウザの検索（Ctrl+F / Cmd+F）が使えます。

## 対応データベース

PostgreSQL / MySQL / MariaDB / MS SQL Server / SQLite / BigQuery / Snowflake

データベースごとの差分は
[[1. はじめに|JP‐1.-Introduction]] の「対応データベースと機能差」を参照してください。

## 更新履歴

アプリの変更点は [CHANGELOG.md](https://github.com/kajitiluna/erd-designer/blob/main/CHANGELOG.md) にまとまっています。

## ライセンス

Apache License 2.0 に Commons Clause License Condition v1.0 を加えたライセンスです。商用利用は可能ですが、ソフトウェア自体、またはそれを基にした製品・サービスの販売はできません。[[1. はじめに|JP‐1.-Introduction]]（1.7 節）と [LICENSE](https://github.com/kajitiluna/erd-designer/blob/main/LICENSE) を参照してください。
