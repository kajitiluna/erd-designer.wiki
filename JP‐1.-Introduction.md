# ERD Designer 利用マニュアル

<!-- https://docs.github.com/ja/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts -->
> [!NOTE]
> 本マニュアルは作成中のため、誤った記載が含まれている可能性があります。

#### マニュアル目次

- [1. はじめに](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%901.-Introduction)
- [2. クイックスタートガイド](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%902.-Quick-Start)
- [3. 基本操作とインターフェース](https://github.com/kajitiluna/erd-designer/wiki/JP%E2%80%903.-Manual)


## 1. はじめに

### 1.1 ERD Designerとは

ERD Designer（Entity Relationship Diagram Designer）は、データベースのエンティティ関係図（ER図）を設計するための Web ベースのツールです。このツールを使用することで、データベースのテーブル構造とテーブル間のリレーションシップを、グラフィカルなインターフェースを通じて直感的に設計することができます。

本ツールは、Eclipse 用の ER モデリングツールとして広く使用されていた [ERMaster](https://ermaster.sourceforge.net/index.html) からインスピレーションを得て開発されており、現代的な Web 技術を活用してより使いやすく進化させたものです。アプリケーション開発プロジェクトの初期段階において、データベース設計を効率的かつ正確に行うことを主な目的としています。

### 1.2 主な特徴と利点

**グラフィカルな設計環境**

ERD Designer では、マウス操作によってテーブルを配置し、ドラッグ&ドロップでリレーションシップを作成できます。これにより、複雑なデータベース構造でも視覚的に理解しやすい形で設計を進めることができます。

**多様な出力形式への対応**

設計した ER 図は、PNG 画像ファイルとして出力できます。テーブル定義の内容は、テーブル定義書として Excel ファイルで出力可能です。
また、DDL（Data Definition Language）ファイルの自動生成機能により、設計内容を実際のデータベースに反映する際の作業を大幅に効率化できます。

**カラムモデルの再利用機能**

カラムの定義内容は自動的にカラムモデルとして登録され、複数のテーブル間で再利用することができます。これにより、設計の一貫性を保ちながら、作業効率を向上させることができます。

**ローカル保存 (オンラインツールの場合のみ)**

作成した ER 図のデータは、すべてブラウザのローカルストレージに保存されます。データがオンライン上のサーバーに送信されることはないため、機密性の高いプロジェクトでも安心してご利用いただけます。

> [!IMPORTANT]
> ブラウザのローカルストレージに保存するため、作成した ER 図のデータを異なるブラウザ間や異なるマシン間で共有されません。作成元から `erd` ファイルを出力して、別のブラウザにてインポートすることで、ブラウザ間やマシン間で引き渡すことは可能です。

> [!CAUTION]
> ブラウザのローカルストレージに保存するため、**ブラウザのキャッシュをクリアすると、作成した ER 図のデータは削除されます**。キャッシュクリアの操作にはご注意ください。

> [!TIP]
> 下記で説明する **Google Drive App** モードを利用する場合は、事前に指定されたファイルのみ Google Drive 上のファイルを更新します。作成した ER 図のデータを Google Drive 以外の外部のサーバに送信することはありません。


### 1.3 ツールの利用モード・前提条件

**利用可能なモード**

ERD Designer は、用途や環境に応じて3つの利用モードを提供しています：

1. **オンラインツール** : [kajitiluna.github.io/erd-designer](https://kajitiluna.github.io/erd-designer) にアクセスすることで、ブラウザ上ですぐに利用を開始できます。インストール作業は不要で、最も手軽に始められる方法です。

2. **Google Drive App** : [ERD Designer - Google Workspace Marketplace](https://workspace.google.com/marketplace/app/erd_designer/952307856491) からインストールすることで、Google Drive 上で ERD Designer の作業内容を記録する erd ファイルを保存・管理できます。チームでの共有やバックアップが容易になります。

**前提条件とターゲットユーザー**

- **技術的前提条件** : モダンなWebブラウザ（Chrome、Firefox 等）での動作を想定しています。
- **知識的前提条件** : データベース設計の基礎知識（テーブル、カラム、主キー、外部キー、正規化、リレーションシップ等）をお持ちのソフトウェアエンジニアを対象としています。
- **利用場面** : 新規アプリケーション開発におけるデータベース設計フェーズでの利用を想定しています。
