# ANJU GAMES Portal Instructions

このRepositoryはANJU GAMESのブラウザゲームポータル専用です。ゲーム本体Repositoryではありません。

## 作業ルール

- 作業開始時にAGENTS.mdとREADME.mdを読む。
- このRepositoryはゲーム本体ではなくポータル専用として扱う。
- HTML、CSS、Vanilla JavaScriptの静的構成を維持する。
- 明示的な依頼なしにフレームワークを追加しない。
- 明示的な依頼なしに外部ライブラリを追加しない。
- 明示的な依頼なしにアクセス解析、Cookie、localStorage、Firebaseを追加しない。
- ゲームをiframeで埋め込まない。
- ゲームURLを推測で変更しない。
- 外部サイトの画像を直リンクしない。
- API Tokenや秘密情報をコミットしない。
- PCとスマートフォンの両方で表示確認する。
- セマンティックHTMLとアクセシビリティを維持する。
- キーボードフォーカスを消さない。
- `prefers-reduced-motion`に対応する。
- 関係のない大規模リファクタリングを行わない。
- 完了時に変更ファイル、検証結果、未確認事項を日本語で報告する。

## 技術方針

- Cloudflare Workers Static Assetsで公開するビルド不要の静的サイトにする。
- npmはWranglerの実行とローカル確認のためだけに使用する。
- `public/`配下のHTML、CSS、JavaScriptを直接配信する。
- Workerの`main`や`fetch` handlerを追加しない。
- ゲーム本体のコード、画像、音声、セーブデータ、ランキング処理をこのRepositoryへ持ち込まない。
