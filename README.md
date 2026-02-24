# 新プテロ会 公式サイト — セットアップ手順

## サイトの構造

```
shinptero-site/
├── index.html          ← トップページ
├── journal.html        ← 会誌ページ
├── rules.html          ← 会則・投稿規程
├── admission.html      ← 入会案内
├── about.html          ← 会の概要
├── css/
│   └── style.css       ← デザイン（全ページ共通）
└── README.md           ← この説明書
```

---

## 公開手順（GitHub Pages）

### ステップ1：GitHubアカウントを作る（5分）

1. https://github.com にアクセス
2. 「Sign up」をクリック
3. メールアドレス、パスワード、ユーザー名を入力
   - **ユーザー名は「shinptero」がおすすめ**（URLが `shinptero.github.io` になる）
4. メール認証を完了する

### ステップ2：リポジトリを作る（2分）

1. GitHubにログインした状態で、右上の「+」→「New repository」
2. 以下を入力：
   - Repository name: **`shinptero.github.io`**（この名前にすること！）
   - Description: 新プテロ会公式サイト
   - **Public** を選択
   - 「Add a README file」にチェックを**入れない**
3. 「Create repository」をクリック

### ステップ3：ファイルをアップロードする（3分）

1. 作成されたリポジトリのページで「uploading an existing file」のリンクをクリック
2. この `shinptero-site` フォルダの**中身すべて**をドラッグ＆ドロップ
   - index.html, journal.html, rules.html, admission.html, about.html
   - css フォルダ（中の style.css ごと）
3. 下の「Commit changes」をクリック

### ステップ4：公開を確認（1分）

1. リポジトリの「Settings」タブ → 左メニューの「Pages」
2. Source が「Deploy from a branch」、Branch が「main」になっていることを確認
3. 数分待つと、**https://shinptero.github.io** でサイトが公開される！

---

## 更新のやり方

### 方法A：GitHubの画面で直接編集（簡単）

1. GitHubのリポジトリページで編集したいファイルをクリック
2. 鉛筆マーク（Edit）をクリック
3. 内容を編集
4. 「Commit changes」をクリック
5. 数分で自動的に反映される

### 方法B：VS Codeで編集してアップロード（おすすめ）

1. VS Codeを開く
2. ローカルのファイルを編集して保存
3. GitHubのリポジトリページで、編集したファイルを削除→再アップロード
   （慣れてきたら「Git」という仕組みを覚えると、もっとスムーズにできる）

---

## よくある編集

### 最新情報を追加する
`index.html` を開いて、`<ul class="news-list">` の中に以下を追加：
```html
<li>
  <span class="news-date">2025.XX.XX</span>
  <span class="news-text"><span class="news-tag new">New</span><a href="journal.html">お知らせの内容</a></span>
</li>
```

### 会誌のバックナンバーを追加する
`journal.html` を開いて、`<div class="journal-item">` のブロックをコピーして編集する。

### PDFを公開する
1. GitHubにPDFファイルをアップロード（例：`pdf/shinptero_003.pdf`）
2. HTMLのリンクを `<a href="pdf/shinptero_003.pdf">PDF ダウンロード</a>` に変更

---

## 困ったら

- HTMLの書き方がわからない → Claudeに聞いてください
- デザインを変えたい → `css/style.css` を編集します（Claudeが手伝います）
- 独自ドメインを使いたい → GitHub Pagesの設定でカスタムドメインを設定できます
