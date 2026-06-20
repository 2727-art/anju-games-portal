# ANJU GAMES

個人制作のブラウザゲームを公開する、ANJU GAMES公式ゲームポータルです。

現在は「MIRAGE LABYRINTH」を公開しています。
今後制作するブラウザゲームも、このポータルから案内します。

## 公開URL

ポータルサイト公開予定URL:

```text
https://portal.anjugames.workers.dev/
```

公開中のゲーム:

### MIRAGE LABYRINTH

深層探索型サバイバルゲーム。

```text
https://miragelabyrinth.anjugames.workers.dev/
```

ゲームはポータル内へ埋め込まず、ゲーム専用サイトへ通常リンクで移動します。

## プロジェクトの目的

このRepositoryは、ANJU GAMESのゲームポータルサイト専用です。

主な役割:

- 公開中のブラウザゲームを一覧表示する
- 各ゲームの概要を紹介する
- 各ゲームの公開ページへ案内する
- 今後制作するゲームを追加できる構成にする
- お知らせや更新情報を掲載できるようにする
- PCとスマートフォンの両方で閲覧できるようにする

ゲーム本体のソースコード、アセット、セーブデータ、ランキング処理は、このRepositoryでは管理しません。

## 基本方針

- ポータルサイトと各ゲームは別Repository、別Workerで管理する
- ゲームはiframeで埋め込まず、通常のリンクで開く
- フロントエンドフレームワークは使用しない
- HTML、CSS、JavaScriptで構築する
- npmはWranglerによるローカル確認とデプロイのためだけに使用する
- 外部フォント、外部JavaScriptライブラリ、広告、アクセス解析は初期版では使用しない
- Cookie、localStorage、ログイン、フォーム送信は初期版では使用しない
- 新しいゲームを追加しやすいHTML構造にする
- キーボード操作とスクリーンリーダーを考慮する
- 小さいスマートフォンでも横スクロールを発生させない
- `prefers-reduced-motion`に対応する

## 使用技術

- HTML5
- CSS3
- Vanilla JavaScript
- Cloudflare Workers Static Assets
- Cloudflare Workers Builds
- GitHub

フロントエンドのビルド工程はありません。
`public`ディレクトリ内の静的ファイルをCloudflare Workers Static Assetsで配信します。

## ファイル構成

```text
anju-games-portal/
├─ public/
│  ├─ index.html
│  ├─ 404.html
│  ├─ style.css
│  ├─ script.js
│  ├─ favicon.svg
│  ├─ robots.txt
│  └─ sitemap.xml
├─ AGENTS.md
├─ README.md
├─ package.json
├─ package-lock.json
├─ wrangler.jsonc
└─ .gitignore
```

### 主なファイル

- `public/index.html`
  - ポータルサイト本体
  - ヘッダー、ゲーム一覧、ABOUT、フッター
- `public/style.css`
  - レスポンシブレイアウトとデザイン
- `public/script.js`
  - 現在年の表示など、必要最小限の補助処理
- `public/404.html`
  - 存在しないURLへアクセスした場合のページ
- `public/favicon.svg`
  - ANJU GAMES用の簡易アイコン
- `wrangler.jsonc`
  - Cloudflare WorkerとStatic Assetsの設定
- `AGENTS.md`
  - Codexが作業するときの永続的な開発指示

## ローカル確認

依存関係をインストールします。

```bash
npm install
```

Cloudflare Workersのローカル開発サーバーを起動します。

```bash
npm run dev
```

Wranglerが表示したローカルURLをブラウザで開いてください。

静的ファイルだけを簡易確認する場合は、PythonのHTTPサーバーも使用できます。

```bash
python -m http.server 4173 --bind 127.0.0.1 --directory public
```

```text
http://127.0.0.1:4173/
```

`file://`による直接表示は使用しないでください。

## 構文確認

```bash
npm run check
```

変更後は、以下もブラウザで確認してください。

- ブラウザコンソールにエラーがない
- PCでレイアウトが崩れていない
- スマートフォン幅で横スクロールが発生しない
- キーボードのTabキーでリンクとボタンを操作できる
- フォーカス位置が視覚的に分かる
- 「MIRAGE LABYRINTH」のリンク先が正しい
- 404ページからトップページへ戻れる
- JavaScriptを無効化しても主要コンテンツとゲームリンクを利用できる

## Cloudflareへのデプロイ

Cloudflare Workers BuildsとGitHub Repositoryを接続します。

推奨設定:

```text
Worker name:
portal

Production branch:
main

Root directory:
/

Build command:
未設定

Deploy command:
npx wrangler deploy
```

`main`ブランチへ変更が反映されると、自動デプロイされる構成を想定しています。

`wrangler.jsonc`のWorker名と、Cloudflare Dashboard上のWorker名は、どちらも`portal`に統一してください。

公開予定URL:

```text
https://portal.anjugames.workers.dev/
```

## ゲームを追加する場合

新しいゲームを公開した場合は、`public/index.html`のゲーム一覧に新しいゲームカードを追加します。

ゲームカードには原則として次の情報を掲載します。

- 英語タイトル
- 日本語タイトル
- 短いゲーム説明
- 公開状態
- 対応端末
- ゲーム公開URL
- プレイボタン

ゲームタイトル、説明、URLをJavaScript内にだけ保持せず、検索エンジンやJavaScript無効環境でも読めるように、主要情報はHTMLへ直接記述します。

## セキュリティ

以下をGitHubへ登録しないでください。

- Cloudflare API Token
- Firebase秘密情報
- `.dev.vars`
- 個人情報
- 管理画面用認証情報
- その他の秘密鍵やアクセストークン

公開ゲームへのリンク以外に外部URLを追加する場合は、リンク先を確認してください。

## 関連Repository

MIRAGE LABYRINTH本体:

```text
https://github.com/2727-art/anjumemories
```

ANJU GAMESポータル:

```text
https://github.com/2727-art/anju-games-portal
```