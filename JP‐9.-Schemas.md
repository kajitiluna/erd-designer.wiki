# 9. スキーマ

> 前: [[8. カラムの共有と再利用|JP‐8.-Column-Share-and-Group]] ／
> 次: [[10. 図の整理|JP‐10.-Organizing-Diagram]]

このページでは、データベース内でテーブルをグループ化する名前空間である Schema（スキーマ）と、その作成・テーブルへの割り当て・DDL 出力への反映を扱います。

Schema 一覧は、ダイアログ内の他の一覧と同様にキーボードで操作できます。[[4. キーボードショートカット|JP‐4.-Keyboard-Shortcuts]] を参照してください。

---

## 9.1 Schema とは

データベース内でテーブルやその他のオブジェクトを論理的にグループ化する名前空間です。

**主な用途**

- **機能別の分離**: ユーザー管理、商品管理、注文管理など、機能ごとにスキーマを分ける
- **環境別の管理**: 開発、テスト、本番環境を同一データベース内で分離する
- **権限管理**: スキーマ単位でアクセス権限を制御する
- **名前の衝突回避**: 異なるスキーマ内であれば同じテーブル名を使用できる

**対応データベース**

| データベース | 対応 | 備考 |
|---|:---:|---|
| PostgreSQL | ○ | 既定は `public` スキーマ |
| MS SQL Server | ○ | 既定は `dbo` スキーマ |
| BigQuery | ○ | データセットとして扱われます |
| Snowflake | ○ | |
| MySQL / MariaDB | — | スキーマとデータベースを同義として扱うため未対応 |
| SQLite | — | スキーマの概念がありません |

> [!NOTE]
> 非対応のデータベースを選択している場合、設定メニューに「DB Schema」は表示されません。

## 9.2 Schema の作成・編集・削除

**作成**

1. 設定ボタン（⚙️）→「**DB Schema**」をクリックします。
2. 「**Add schema**」ボタンをクリックし、**Schema Name** と **Description** を入力します。
3. 「**OK**」ボタンをクリックします。

**編集**

Schema 一覧から対象の Schema を選択し、「**Edit schema**」ボタンをクリックします。

**並び替え**

「**Move forward**」「**Move backward**」ボタンで順序を調整できます。

**削除**

Schema 一覧から対象の Schema を選択し、「**Remove schema**」ボタンをクリックします。

> [!IMPORTANT]
> Schema を削除しても、その Schema に割り当てられていたテーブルは削除されません。テーブルの Schema 設定が空になるだけです。

**デフォルト Schema**

Schema 一覧の「**Default**」列でデフォルト Schema を指定できます。DDL 出力時、スキーマが未設定のテーブルにはこのデフォルト Schema が使用されます。

## 9.3 テーブルへの Schema 割り当て

1. 対象テーブルをダブルクリックしてテーブル編集ダイアログを開きます。
2. 「**Schema**」フィールドで割り当てたいスキーマを選択します。
3. 「**OK**」ボタンをクリックします。

> [!IMPORTANT]
> スキーマが 1 つも作成されていない場合、テーブル編集ダイアログに Schema フィールドは表示されません。先に Schema を作成してください。

## 9.4 DDL 出力時の Schema 反映

DDL エクスポートで「**Schemas**」オプションを有効にすると、スキーマ名を含む DDL が生成されます。

**PostgreSQL**

```sql
CREATE SCHEMA IF NOT EXISTS user_management;

CREATE TABLE user_management.users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    ...
);
```

**MS SQL Server**

```sql
CREATE SCHEMA user_management;

CREATE TABLE user_management.users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    ...
);
```

**BigQuery**

スキーマはデータセットとして扱われ、`データセット名.テーブル名` の形式で出力されます。

---

> 次のページ: [[10. 図の整理|JP‐10.-Organizing-Diagram]]
