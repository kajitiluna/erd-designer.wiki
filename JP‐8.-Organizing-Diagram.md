# 8. 図の整理（Memo / Perspective / Schema）

> 前: [7. カラムの共有と再利用](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%907.-Column-Share-and-Group) ／
> 次: [9. エクスポート](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%909.-Export)

---

# Memo（メモ）

## 8.1 Memo の作成

ER 図上に自由なテキストノートを配置できます。設計時の注釈、将来の拡張計画、重要な制約事項などを記録するのに便利です。

1. 画面左の編集モードパネルから「**Memo**」を選択します。
2. キャンバス上で Memo を配置したい位置をクリックします。
3. 表示されたダイアログでメモの内容を入力します。
4. 「**OK**」ボタンをクリックして Memo を作成します。

**編集・移動・削除**

- **編集**: Memo をダブルクリックして直接編集します。編集後は Memo 以外の場所をクリックすると保存されます
- **移動**: Select モードで Memo をドラッグします
- **サイズ変更**: Memo の端をドラッグして幅と高さを調整します
- **削除**: Memo を選択してツールバーの削除アイコンをクリックするか、`Delete` / `Backspace` キーを押します

## 8.2 Memo のスタイル設定

Memo を選択すると、右下にツールバーが表示されます。

| アイコン | 機能 |
|---|---|
| 色セレクター | 背景色を変更します |
| フォントサイズ | テキストの大きさを選択します |
| **Set align** | テキストの配置（左寄せ・中央・右寄せなど）を設定します |
| **Perspective** | この Memo を含める Perspective を選択します（Perspective が 1 つ以上あるときのみ表示） |
| **To back** | 背景（Background）へ移動します |
| **To front** | 前景（Foreground）へ移動します |
| **Delete** | Memo を削除します |

## 8.3 前後関係（Foreground / Background）

**Foreground（前景）**

Memo が最前面に表示され、テーブルやリレーション線の上に重なります。

- 重要な注意事項やアラートの表示
- 特定のテーブルやリレーションに対するコメント
- TODO や課題の明示

**Background（背景）**

Memo が最背面に表示され、テーブルやリレーション線の下に配置されます。

- 関連するテーブル群のグルーピング（領域の区分け）
- セクションの見出しや分類
- 機能モジュール単位での視覚的な整理

> [!TIP]
> 背景メモを大きく広げてテーブル群を囲み、モジュール名を書いておくと、大規模な ER 図でも構造が読み取りやすくなります。

---

# Perspective（表示切り替え）

## 8.4 Perspective とは

ER 図内のテーブルとメモを機能別・目的別に論理的にグループ化し、表示を切り替える機能です。大規模な ER 図において、必要な情報だけを表示して作業効率を向上させることができます。

**利点**

- **情報の整理**: 大規模な ER 図を機能別・モジュール別に分類して表示できる
- **作業効率の向上**: 現在作業中の部分だけを表示して、画面の見通しを改善できる
- **フェーズ管理**: 開発フェーズごとに必要なテーブルセットを切り替えられる
- **プレゼンテーション**: 説明したい部分だけを表示して、わかりやすく提示できる

> [!NOTE]
> Perspective は表示の切り替え機能であり、テーブルやリレーションシップの定義そのものには影響しません。

## 8.5 Perspective の作成

1. **管理画面を開く**: タイトルパネルの設定ボタン（⚙️）→「**Perspective**」を選択します。
2. **新規追加**: 「**Add perspective**」ボタン（＋アイコン）をクリックします。
3. **情報の入力**:
   - **Name**: Perspective の名称（例: ユーザー管理、商品管理、Phase 1）
   - **Description**: 説明や用途（任意）
4. **テーブルとメモの選択**:
   - 左側の列に、ER 図内のすべてのテーブルとメモがリスト表示されます
   - 各 Perspective 列のチェックボックスで、含めたい要素を選択します
   - ひとつのテーブルを複数の Perspective に含めることもできます
5. **保存**: 「**OK**」ボタンをクリックします。

**管理画面の見え方**

複数の Perspective を並べて比較できます。

```
テーブル/メモ    | ユーザー管理 | 商品管理 | 注文管理
----------------|------------|---------|--------
users           |     ✓      |         |    ✓
products        |            |    ✓    |    ✓
orders          |            |         |    ✓
```

> [!TIP]
> 個別のテーブルや Memo を選択して表示されるツールバーの「**Perspective**」アイコンからも、
> その要素を含める Perspective を直接設定できます。管理画面を開かずに一つずつ振り分けたいときに便利です。

## 8.6 Perspective の編集・並び替え・削除

**編集**

1. 設定ボタン（⚙️）→「**Perspective**」を選択します。
2. 編集したい Perspective の列をクリックして選択します。
3. 「**Edit perspective**」ボタン（鉛筆アイコン）をクリックします。
4. 名前・説明の変更、含まれるテーブルやメモのチェックを変更します。
5. 「**OK**」ボタンをクリックします。

**並び替え**

「**Move forward**」「**Move backward**」ボタンで表示順序を調整できます。

**削除**

1. 削除したい Perspective を選択します。
2. 「**Remove perspective**」ボタン（ゴミ箱アイコン）をクリックします。

> [!IMPORTANT]
> Perspective を削除しても、ER 図内のテーブルやメモは削除されません。表示設定が削除されるだけです。

## 8.7 表示の切り替え

画面左のアクションパネルにある **Perspective** セレクターから、表示したい Perspective を選択します。

- 選択した Perspective に含まれるテーブルとメモのみがキャンバスに表示されます
- 「**(Default)**」を選ぶと、すべてのテーブルとメモが表示されます
- 既定以外を選択している間、セレクターは黄色く表示されます

**Show half-bounded line**

Perspective 選択中のみ有効になるスイッチです。

- **ON**: Perspective に含まれるテーブルと、含まれないテーブルの間のリレーション線も表示されます
- **OFF**: Perspective に含まれるテーブル同士のリレーション線のみが表示されます

他の機能との関連性を確認したいときに ON にすると便利です。

> [!IMPORTANT]
> Perspective を選択している間、Export メニューは無効になります。
> Perspective ごとの画像を出力したい場合は、既定の Perspective に戻してから
> 「**Export image as**」→「**PNG (All perspectives)**」を使用してください。
> interactive HTML には Perspective 切り替え機能が組み込まれているため、1 ファイルで全 Perspective を共有できます。

## 8.8 Perspective の活用例

**機能別**

```
Perspective 1: ユーザー管理  — users, roles, permissions, user_roles
Perspective 2: 商品管理      — products, categories, product_images, inventory
Perspective 3: 注文管理      — orders, order_items, payments, shipments
```

**開発フェーズ別**

```
Perspective 1: Phase 1（MVP）      — users, products, orders
Perspective 2: Phase 2（拡張機能） — Phase 1 + reviews, wishlists
Perspective 3: Phase 3（完全版）   — すべてのテーブル
```

**データ種別**

```
Perspective 1: マスターデータ       — categories, brands, users, stores
Perspective 2: トランザクションデータ — orders, order_items, payments, shipments
Perspective 3: 分析用データ         — sales_summary, user_analytics, product_metrics
```

**レビュー・プレゼンテーション用**

```
Perspective: ユーザーフロー説明用
- ユーザー登録から購入までの流れに関連するテーブルのみ表示
- users, authentication, cart, orders, payments
```

---

# Schema 管理

## 8.9 Schema とは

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

## 8.10 Schema の作成・編集・削除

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

## 8.11 テーブルへの Schema 割り当て

1. 対象テーブルをダブルクリックしてテーブル編集ダイアログを開きます。
2. 「**Schema**」フィールドで割り当てたいスキーマを選択します。
3. 「**OK**」ボタンをクリックします。

> [!IMPORTANT]
> スキーマが 1 つも作成されていない場合、テーブル編集ダイアログに Schema フィールドは表示されません。先に Schema を作成してください。

## 8.12 DDL 出力時の Schema 反映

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

> 次のページ: [9. エクスポート](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%909.-Export)
