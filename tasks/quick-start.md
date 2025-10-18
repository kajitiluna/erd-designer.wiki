# ドキュメント更新作業 - クイックスタートガイド

**最終更新**: 2025年10月18日

このガイドは、別セッションでドキュメント更新作業を再開する際に、素早く作業を始められるようにするためのものです。

---

## 📁 ファイル構成

```
erd-designer.wiki/
├── tasks/                              # 作業計画ディレクトリ
│   ├── documentation-update-plan.md    # 全体計画(このファイルを最初に読む)
│   ├── feature-investigation.md        # 機能調査テンプレート
│   ├── outdated-content.md            # 修正箇所リスト
│   ├── document-structure.md          # 新構成案
│   ├── screenshots-needed.md          # スクリーンショット管理
│   └── quick-start.md                 # このファイル
├── JP‐1.-Introduction.md              # 更新対象
├── JP‐2.-Quick-Start.md               # 更新対象
├── JP‐3.-Manual.md                    # 更新対象
└── images/                            # スクリーンショット格納
```

---

## 🚀 作業開始の手順

### Step 1: 現状把握 (5分)

1. **メインの計画書を読む**
   ```bash
   # tasks/documentation-update-plan.md を開く
   ```
   - 更新の目的と方針を確認
   - 全体のステップを把握

2. **進捗を確認**
   - 各計画書のチェックボックスを確認
   - どこまで完了しているかを把握

### Step 2: 作業項目の選択 (2分)

以下のステップから、次に取り組む項目を選択:

1. ✅ **ステップ1: 機能調査** → `feature-investigation.md`
2. ✅ **ステップ2: 修正箇所特定** → `outdated-content.md`
3. ✅ **ステップ3: 構成最適化** → `document-structure.md`
4. 📝 **ステップ4-6: ドキュメント更新** → 各MDファイル
5. 📸 **ステップ7: スクリーンショット** → `screenshots-needed.md`
6. ✅ **ステップ8: 整合性確認** → 全ドキュメント

**推奨**: 未完了の最小番号のステップから開始

### Step 3: 作業実施 (本作業)

選択したステップに応じて作業を実施

---

## 📋 各ステップの作業方法

### ステップ1: 機能調査

**目的**: 最新機能を正確に把握

**手順**:
1. `tasks/feature-investigation.md` を開く
2. 各機能セクションの「調査メモ」を埋める
3. ソースコードを確認しながら記載
4. 完了したらチェックボックスにチェック

**参考ファイル**:
```
src/features/editor/ExportDdlView.tsx      # DDL Export
src/features/editor/ImportFromDdlView.tsx  # DDL Import
src/features/editor/DbSchemaView.tsx       # Schema管理
src/features/canvas/StickyMemoView.tsx     # Memo機能
src/features/MainView.tsx                  # メインビュー
```

**完了基準**:
- [ ] すべての「TODO」コメントが解決
- [ ] 各機能の仕様が明確
- [ ] 制限事項が把握できている

---

### ステップ2: 修正箇所特定

**目的**: 古い記述をすべて洗い出す

**手順**:
1. `tasks/outdated-content.md` を開く
2. 各ドキュメント(JP-1, JP-2, JP-3)を読む
3. 問題点をリストに追加
4. 優先度を設定

**完了基準**:
- [ ] JP-1の全セクションを確認
- [ ] JP-2の全セクションを確認
- [ ] JP-3の全セクションを確認
- [ ] 優先度が設定されている

---

### ステップ3: 構成最適化

**目的**: ユーザーにとって最適な構成を設計

**手順**:
1. `tasks/document-structure.md` を開く
2. 提案されている新構成を確認
3. 必要に応じて調整
4. 最終的な構成を決定

**完了基準**:
- [ ] 3つのドキュメントの役割が明確
- [ ] セクション構成が決定
- [ ] 情報の流れが論理的

---

### ステップ4-6: ドキュメント更新

**一般的な手順**:

1. **バックアップ作成**
   ```bash
   cd erd-designer.wiki
   cp JP‐1.-Introduction.md JP‐1.-Introduction.md.bak
   # 同様に他のファイルもバックアップ
   ```

2. **セクション単位で更新**
   - 一度に全部を更新しない
   - セクションごとに更新→確認を繰り返す

3. **チェックリストで確認**
   ```markdown
   - [ ] 内容が正確か
   - [ ] 最新の機能が反映されているか
   - [ ] わかりやすい文章か
   - [ ] 用語が統一されているか
   - [ ] リンクが正しいか
   ```

4. **コミット**
   ```bash
   git add JP‐1.-Introduction.md
   git commit -m "Update JP-1: Add DDL Import and Schema features"
   ```

#### ステップ4: JP-1を更新

**ファイル**: `JP‐1.-Introduction.md`

**参照**:
- `tasks/documentation-update-plan.md` のステップ4
- `tasks/outdated-content.md` のJP-1セクション
- `tasks/document-structure.md` のJP-1構成案

**重点項目**:
- [ ] 1.2: DDLインポート機能を追加
- [ ] 1.2: Schema管理機能を追加
- [ ] 1.3: Google Drive Appの変更点を明記
- [ ] 1.3: 前提条件を具体化

#### ステップ5: JP-2を更新

**ファイル**: `JP‐2.-Quick-Start.md`

**参照**:
- `tasks/documentation-update-plan.md` のステップ5
- `tasks/outdated-content.md` のJP-2セクション
- `tasks/document-structure.md` のJP-2構成案

**重点項目**:
- [ ] 2.3: 編集モードの紹介を追加
- [ ] 2.4: エクスポートを再構成
- [ ] 2.5: インポート機能を新規追加

#### ステップ6: JP-3を更新

**ファイル**: `JP‐3.-Manual.md`

**参照**:
- `tasks/documentation-update-plan.md` のステップ6
- `tasks/outdated-content.md` のJP-3セクション
- `tasks/document-structure.md` のJP-3構成案

**重点項目**:
- [ ] 3.2: MEMOモードの説明を拡充
- [ ] 第7章: Memo機能を新規追加
- [ ] 第8章: Schema管理を新規追加
- [ ] 第11章: Import機能を新規追加
- [ ] 第12章: ベストプラクティスを新規追加

---

### ステップ7: スクリーンショット

**目的**: 必要な画像をすべて揃える

**手順**:
1. `tasks/screenshots-needed.md` を開く
2. Phase 1(高優先度)から撮影開始
3. 撮影した画像を`images/`に保存
4. ドキュメントに挿入
5. チェックボックスにチェック

**撮影環境の準備**:
```bash
# アプリケーションを起動
cd erd-designer
npm run dev
# ブラウザで http://localhost:5173 を開く
```

**完了基準**:
- [ ] Phase 1の画像がすべて揃っている
- [ ] 画像が適切にドキュメントに挿入されている
- [ ] 代替テキストが設定されている

---

### ステップ8: 整合性確認

**目的**: ドキュメント全体の品質を保証

**手順**:
1. `tasks/documentation-update-plan.md` のステップ8を参照
2. 全ドキュメントを通読
3. チェックリストに基づいて確認
4. 問題があれば修正

**確認項目**:
```markdown
- [ ] 用語が統一されているか
- [ ] 表記ルールが一貫しているか
- [ ] リンクがすべて機能するか
- [ ] スクリーンショットが適切か
- [ ] 初心者でも理解できるか
- [ ] 技術的に正確か
```

---

## 🎯 各セッションの推奨作業時間

### 短時間セッション (30分-1時間)

- 機能調査の1セクション
- JP-1の1セクション更新
- スクリーンショット撮影 (Phase 1の一部)

### 中時間セッション (1-2時間)

- 機能調査の完了
- JP-2の全体更新
- スクリーンショット撮影 (Phase 1完了)

### 長時間セッション (2-4時間)

- JP-3の大セクション(1章分)更新
- ドキュメント全体の整合性確認
- スクリーンショット撮影 (Phase 1-2完了)

---

## 📝 作業時のTips

### 1. 定期的にコミット

```bash
# セクションごとにコミット
git add JP‐2.-Quick-Start.md
git commit -m "Update JP-2 Section 2.3: Add edit modes explanation"

# 30分ごとにコミットすることを推奨
```

### 2. 変更点をメモ

作業中に気づいた点をメモ:
```markdown
## 作業メモ (YYYY-MM-DD HH:MM)

- JP-2 2.3: 編集モードの説明を追加
- 確認が必要: GRABモードの正確な動作
- TODO: Memo機能のスクリーンショット撮影
```

### 3. 用語集を参照

`tasks/documentation-update-plan.md` の用語集を参照して、用語を統一

### 4. 不明点はソースコードで確認

```bash
# 機能の実装を確認
grep -r "Export DDL" src/features/
```

---

## ⚠️ 注意事項

### やってはいけないこと

❌ 一度に複数ドキュメントを同時更新  
✅ 1ファイルずつ、セクションごとに更新

❌ 確認せずに大量の変更をコミット  
✅ 小さな変更を頻繁にコミット

❌ 古い情報を残したまま新情報を追加  
✅ 古い情報を削除してから新情報を追加

### 困ったときは

1. **機能の仕様が不明**
   → `src/`ディレクトリのソースコードを確認

2. **構成が決まらない**
   → `tasks/document-structure.md` の提案を参照

3. **用語が統一できない**
   → `tasks/documentation-update-plan.md` の用語集を参照

4. **優先度が不明**
   → `tasks/outdated-content.md` の優先度を参照

---

## ✅ 完了チェックリスト

### 全体の進捗

```markdown
- [ ] ステップ1: 機能調査完了
- [ ] ステップ2: 修正箇所特定完了
- [ ] ステップ3: 構成最適化完了
- [ ] ステップ4: JP-1更新完了
- [ ] ステップ5: JP-2更新完了
- [ ] ステップ6: JP-3更新完了
- [ ] ステップ7: スクリーンショット完了
- [ ] ステップ8: 整合性確認完了
```

### 最終確認

```markdown
- [ ] すべての機能が記載されている
- [ ] 古い情報が削除されている
- [ ] 用語が統一されている
- [ ] リンクが正しく機能する
- [ ] スクリーンショットが最新
- [ ] 初心者でも理解できる
- [ ] 技術的に正確
```

---

## 🔄 次回セッション開始時

1. このファイル(`quick-start.md`)を開く
2. 「完了チェックリスト」で進捗確認
3. 「各ステップの作業方法」から次の作業を選択
4. 作業開始!

---

## � 別セッションでの依頼文の例

### 基本の依頼文（推奨）

```
erd-designer.wiki/tasks/quick-start.md を確認して、
ドキュメント更新作業を進めてください。

現在の進捗を確認し、次に取り組むべきステップから作業を開始してください。
```

### 特定ステップから開始する場合

```
erd-designer.wiki のドキュメント更新作業を進めます。
tasks/quick-start.md のステップ[番号]から作業を開始してください。
```

### 進捗確認のみの場合

```
erd-designer.wiki/tasks/ の作業計画について、
現在の進捗状況を確認して報告してください。
```

### より詳細な依頼が必要な場合

以下の要素を含めて依頼してください:

1. **作業の目的**: 何を達成したいか
   - 例: 「JP-1を更新したい」「機能調査を完了させたい」

2. **参照ファイル**: どのファイルを見るべきか
   - 例: 「tasks/outdated-content.md を参照」

3. **具体的な内容**: 何を更新/追加/削除するか
   - 例: 「DDLインポート機能の説明を追加」

4. **完了基準**: どうなったら完了か
   - 例: 「チェックリストが全て埋まる」

**依頼文の例**:
```
JP‐1.-Introduction.md を更新してください。

参照: tasks/documentation-update-plan.md のステップ4

重点項目:
- DDLインポート機能を1.2に追加
- Schema管理機能を1.2に追加
- Google Drive Appの変更点を1.3に明記
```

---

## �📞 サポート

- **GitHub Issues**: https://github.com/kajitiluna/erd-designer/issues
- **リポジトリ**: https://github.com/kajitiluna/erd-designer

Happy documenting! 📚✨

