# 5. 制約とインデックス

> 前: [4. テーブルとカラム](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%904.-Tables-and-Columns) ／
> 次: [6. リレーションシップ](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%906.-Relationships)

カラム単位の制約（Primary Key / Not Null / Unique / Default Value / CHECK）は
[4. テーブルとカラム](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%904.-Tables-and-Columns) を参照してください。
このページでは、テーブル単位で定義する**複合一意制約**と**インデックス**を扱います。

## 5.1 複合一意制約（Unique constraint）

複数カラムの組み合わせが一意であることを保証する制約です。個別のカラムでは重複が許可されますが、指定したカラムの組み合わせは重複できません。

**使用例**

- **お気に入り登録の重複防止**: 同じユーザーが同じ商品を複数回登録できないようにする
- **予約の重複防止**: 同じリソースの同じ時間帯に複数の予約が入らないようにする
- **複合自然キー**: 複数のカラムで自然キーを構成する場合

> [!NOTE]
> BigQuery は一意制約に対応していないため、このタブは表示されません。

### 作成手順

1. **テーブル編集ダイアログを開く**: 対象テーブルをダブルクリックします。

2. **UNIQUE CONSTRAINT タブの選択**: ダイアログ内の「**UNIQUE CONSTRAINT (n)**」タブをクリックします。カラムが 2 つ以上定義されていないと選択できません。

    ![unique-constraint](images/5-01_unique-constraint-empty.png)

3. **新規制約の追加**: 追加ボタンをクリックします。

4. **制約の設定**:
   - **Physical Name**: 制約の名称を入力します（例: `uq_user_product`、`uq_room_datetime`）
   - **Description**: 制約の意図を記述します（任意）
   - **カラムの選択**: 左側のリストから対象カラムを選び、右側へ移動します。複数のカラムを選ぶと複合一意制約になります
   - **カラム順序**: 矢印ボタンで順序を調整します
   - **Sort Order**: カラムごとに `(Default)` / `ASC` / `DESC` を指定できます（MySQL / MariaDB / MS SQL Server / SQLite）

   ![edit-unique-constraint](images/5-02_edit-unique-constraint.png)

5. **制約の保存**: 「**OK**」ボタンをクリックします。

### 編集と削除

- **編集**: Unique constraint タブで対象の制約を選択し、編集操作を行います
- **削除**: 対象の制約を選択して削除ボタンをクリックします

> [!WARNING]
> 複合一意制約を削除すると、その制約によって保証されていたデータの一意性が失われます。削除前に影響範囲を確認してください。

### 設計時の考慮事項

- **命名規則**: `uq_` で始める命名を推奨します（例: `uq_email`、`uq_username_email`）
- **最小限のカラム**: 一意性を保証するために必要最小限のカラムで構成します
- **NULL 値の扱い**: NULL を含むカラムでは、データベースによって挙動が異なります
- **インデックスの自動作成**: 多くの DBMS では、一意制約に対して自動的にインデックスが作成されます

### 実践例

```
テーブル名: user_favorites
制約名     : uq_user_product
対象カラム : user_id + product_id
目的       : 同じユーザーが同じ商品を複数回お気に入り登録できないようにする
```

```
テーブル名: room_reservations
制約名     : uq_room_datetime
対象カラム : room_id + start_datetime
目的       : 同じ部屋の同じ時間帯に複数の予約が入らないようにする
```

```
テーブル名: product_prices
制約名     : uq_product_date
対象カラム : product_id + effective_date
目的       : 同じ商品の同じ有効日に複数の価格レコードが存在しないようにする
```

## 5.2 インデックス（Index）

### 作成手順

1. **テーブル編集ダイアログを開く**: 対象テーブルをダブルクリックします。
2. **INDEX タブの選択**: 「**INDEX (n)**」タブをクリックします。カラムが 1 つも定義されていないと選択できません。
3. **新規インデックスの追加**: 追加ボタンをクリックします。
4. **インデックスの設定**:
   - **Physical Name**: インデックス名（例: `idx_user_email`、`idx_order_date`）
   - **Description**: 意図の説明（任意）
   - **インデックスオプション**: `UNIQUE` / `FULLTEXT` / `SPATIAL`（データベースにより選択肢が変わります）
   - **CLUSTERED**: MS SQL Server のみ
   - **Index Type**: `(Default)` のほか、データベースが対応する種別を選択します
   - **対象カラム**: 左のリストから選んで右へ移動し、矢印ボタンで順序を調整します
   - **Sort Order**: カラムごとに `(Default)` / `ASC` / `DESC`
   - **Nulls Order**: カラムごとに `(Default)` / `FIRST` / `LAST`（PostgreSQL のみ）
5. **保存**: 「**OK**」ボタンをクリックします。

### データベース別の対応状況

| データベース | Index Type の選択肢 | オプション | CLUSTERED | Nulls Order |
|---|---|---|:---:|:---:|
| PostgreSQL | BTREE / HASH / GIST / SPGIST / GIN / BRIN | UNIQUE | — | ○ |
| MySQL | BTREE / HASH | UNIQUE / FULLTEXT / SPATIAL | — | — |
| MariaDB | BTREE / HASH | UNIQUE / FULLTEXT / SPATIAL | — | — |
| MS SQL Server | （選択肢なし） | UNIQUE | ○ | — |
| SQLite | （選択肢なし） | UNIQUE | — | — |
| BigQuery | インデックス非対応（タブが表示されません） | — | — | — |
| Snowflake | インデックス非対応（タブが表示されません） | — | — | — |

### 複合インデックスの設計原則

- **選択性の高いカラムを先頭に**: より多くの行を絞り込めるカラムを最初に配置します
- **検索頻度の考慮**: よく検索されるカラムを前方に配置します
- **最左前置マッチ**: 先頭から連続するカラムでのみインデックスが利用されます

### インデックス設計のトレードオフ

- 検索性能が向上する代わりに、`INSERT` / `UPDATE` / `DELETE` の性能は低下します
- インデックスはストレージ容量を消費します。類似するインデックスは統廃合を検討してください
- アプリケーションの読み書き比率と使用パターンの変化に応じて、定期的に見直します

## 5.3 キャンバス上での確認

- 複合一意制約に含まれるカラムには `+` が表示されます
- インデックスに含まれるカラムには `*` が表示されます

制約名・インデックス名はキャンバス上のテーブル下部に一覧表示され、マウスを乗せると物理名がツールチップで表示されます。

---

> 次のページ: [6. リレーションシップ](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%906.-Relationships)
