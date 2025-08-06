# ERD Designer 利用マニュアル

<!-- https://docs.github.com/ja/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts -->
> [!NOTE]
> 本マニュアルは作成中のため、誤った記載が含まれている可能性があります。

#### マニュアル目次

- [1. はじめに](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%901.-Introduction)
- [2. クイックスタートガイド](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%902.-Quick-Start)
- [3. 基本操作とインターフェース](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%903.-Manual)


## 2. クイックスタートガイド

### 2.1 新規作成

ERD Designer で新しい ER 図を作成する手順をご説明します。

1. **ツールへのアクセス** :  Webブラウザで[kajitiluna.github.io/erd-designer](https://kajitiluna.github.io/erd-designer)にアクセスします。

  <img width="685" height="593" alt="2_1 start" src="https://github.com/user-attachments/assets/82f6a7ae-2a52-455c-81d5-1f005f0f4344" />

  > [!NOTE]
  > ERD Designer はブラウザの IndexedDB を使用してドキュメントをローカルに保存するため、IndexedDB の使用許可に関する通知が表示される場合があります。


2. **新規作成の開始** : スタート画面に表示される「**CREATE NEW ER DIAGRAM**」ボタンをクリックします。

3. **プロジェクト設定** : 表示されるダイアログで以下の項目を設定します。
   - **Diagram name** : プロジェクト名やシステム名など、わかりやすい名前を入力します（例 : 「ECサイト_ユーザー管理」）
   - **Database** : 対象となるデータベース管理システムを選択します（PostgreSQL, MySQL, MS SQL Server）

4. **作成完了** :「**START DESIGN ER DIAGRAM.**」ボタンをクリックすると、新しい ER 図のキャンバスが表示され、設計作業を開始できます。

   <img width="905" height="552" alt="2_2 canvas" src="https://github.com/user-attachments/assets/65eba159-9fd1-4484-b7a7-544f1ed5794a" />


### 2.2 最初の ER 図作成（5分で完了）

実際にサンプルの ER 図を作成しながら、基本的な操作方法を習得しましょう。ここでは、シンプルなブログシステムのデータベース設計を例に説明します。

**ステップ1 : ユーザーテーブルの作成（1分）**

1. 左操作メニューから「**TABLE**」を選択します
2. キャンバス上の空いている場所でクリックします
3. テーブル名入力欄に「users」と入力します

   <img width="900" height="550" alt="2_3 add-table" src="https://github.com/user-attachments/assets/bb16647f-de07-4970-a627-2f6e3db7af2e" />

4. 「**OK**」をクリックして、テーブル作成を確定します。もしくは、テキストフィールドにフォーカスされているときにEnterキーを押下しても構いません。


**ステップ2 : ユーザーテーブルのカラム定義（2分）**

1. 作成した「users」テーブルをダブルクリックして、テーブル編集ダイアログを開きます
2. 「**Add Column**」ボタンをクリックして、以下のカラムを順次追加します

   ```
   user_id: データ型 INT, Primary Key, NOT NULL
   username: データ型 VARCHAR(50), NOT NULL, UNIQUE
   email: データ型 VARCHAR(255), NOT NULL, UNIQUE
   password_hash: データ型 VARCHAR(255), NOT NULL
   created_at: データ型 TIMESTAMP, DEFAULT CURRENT_TIMESTAMP
   updated_at: データ型 TIMESTAMP, DEFAULT CURRENT_TIMESTAMP
   ```

   <img width="932" height="653" alt="2_4 add-columns" src="https://github.com/user-attachments/assets/f1da7533-05fd-4e19-938b-45cbb6b81d84" />


3. 各カラムの設定が完了したら、「**OK**」ボタンをクリックして変更を保存します

**ステップ3 : 投稿テーブルの作成とリレーション設定（2分）**

1. 再度キャンバス上で右クリックし、「**Add Table**」から「posts」テーブルを作成します
2. postsテーブルに以下のカラムを追加します

   ```
   post_id: データ型 INT, Primary Key, NOT NULL
   user_id: データ型 INT, NOT NULL（外部キー用）
   title: データ型 VARCHAR(200), NOT NULL
   content: データ型 TEXT
   published: データ型 BOOLEAN, DEFAULT FALSE
   created_at: データ型 TIMESTAMP, DEFAULT CURRENT_TIMESTAMP
   updated_at: データ型 TIMESTAMP, DEFAULT CURRENT_TIMESTAMP
   ```

3. **リレーションシップの作成** : users テーブルから（マウスボタンを押したまま）posts テーブルに向かってドラッグします
4. リレーション設定ダイアログが表示されるので、「users.user_id」と「posts.user_id」の関連付けを確認し、「**OK**」をクリックします

### 2.3 基本操作の概要

ERD Designer の基本的な操作方法をマスターすることで、効率的にER図を作成できるようになります。

**キャンバス操作**

- **テーブルの移動** : テーブルの任意の場所をクリックしてドラッグすることで、自由に位置を変更できます
- **ズーム機能** : 画面右下部のズームコントロールにて調整できます
- **パン（画面移動）** : 右クリックまたは中央ボタン（ホイールボタン）を押しながらドラッグすることで、表示範囲を移動できます

**テーブル操作の詳細**

- **テーブルの追加** : Table 作成モード時に、キャンバス上でクリックします
- **テーブルの選択** : テーブルをクリックすることで選択状態となり、テーブルの右下に操作アイコンが表示されます
- **テーブルの編集** : テーブルをダブルクリックすることで、テーブル名やカラム定義の編集ダイアログが開きます
- **テーブルの削除** : 削除対象のテーブルを選択（クリック）してからDeleteキーを押します。関連するリレーションシップも自動的に削除されます

**リレーションシップ操作の詳細**

- **リレーションシップの作成** : リレーション作成モード時に、親テーブル（参照される側）から子テーブル（参照する側）に向かってドラッグすることで作成します
- **リレーションシップの選択** : 関係を表す線をクリックすることで選択状態となり、マウスカーソルの近くに操作アイコンが表示されます
- **リレーションシップの編集** : 関係を表す線をダブルクリックすることで、カーディナリティや参照整合性の設定を変更できます
- **リレーションシップの削除** : 関係線を選択してDeleteキーを押すことで削除できます

### 2.4 SQLスクリプトの生成と出力

設計した ER 図から実際のデータベースを構築するための SQLス クリプトを生成する方法を説明します。

**DDL生成の基本手順**

1. **エクスポート機能へのアクセス** : メニューバーの「**Export**」メニューから「**Export DDL**」を選択します

2. **DDL生成オプションの設定** : 表示されるダイアログで以下のオプションを選択します
   - **Tables** : CREATE TABLE 文を含める（通常はON）
   - **Indexes** : インデックス作成文を含める（パフォーマンス向上のため推奨：ON）
   - **Foreign Keys** : ALTER TABLE 文による外部キー制約の追加を含める（推奨：ON）
   - **Comments** : テーブルやカラムのコメント文を含める（ドキュメント化のため推奨：ON）

3. **DDL生成の実行** : 「**EXPORT DDL**」ボタンをクリックすると、設定に応じた SQL スクリプトが生成され、ファイルのダウンロードが始まります
