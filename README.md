# poker.jp トーナメントツール

ポーカーの大会やホームゲームを運営するための、無料の Web ツール集です。サーバーも会員登録も要りません。HTML ファイルをブラウザで開くだけで動きます。

## ツール

| ツール | ファイル | 使い方 | できること |
|---|---|---|---|
| ブラインドタイマー | [`blind-timer.html`](blind-timer.html) | [blind-timer.md](blind-timer.md) | レベルごとの残り時間、ブレイク、音、全画面表示 |
| ストラクチャー自動生成 | [`structure.html`](structure.html) | [structure.md](structure.md) | 人数と時間から、ブラインド表と初期チップ配分の目安を作る |
| トーナメント管理 | [`tournament.html`](tournament.html) | [tournament.md](tournament.md) | 参加者の登録、席決め、脱落、追加参加、テーブルのバランス調整、表示用画面 |
| ポイント配分表 | [`points.html`](points.html) | [points.md](points.md) | 参加人数から、順位ごとのポイント配分を作る |

「ストラクチャー自動生成」で作った表は、ボタン1つで「ブラインドタイマー」に渡せます。

## 使いはじめる

1. このリポジトリを取得します（`git clone`、または ZIP をダウンロード）。
2. 使いたい HTML をブラウザで開きます。ファイルをダブルクリックするだけで使えます。
   - 「ストラクチャー自動生成」は「ブラインドタイマー」を開くので、`structure.html` と `blind-timer.html` は同じフォルダに置いてください。
3. Web サイトとして公開するときは、4つの HTML を同じフォルダ（poker.jp では `tourney/`）に置きます。
   - 各ページは、1つ上の階層の `../index.html`（トップページ）と `../favicon.ico` を参照しています。公開先に合わせて、置き場所かリンクを調整してください。ローカルで開くだけなら、この2つがなくても動きます（パンくずリンクとアイコンが出ないだけです）。
   - HTML 内の `canonical` や `og:` のURL（`https://poker.jp/...`）は、公開先に合わせて書き換えてください。

動作環境は、新しめの Chrome / Edge / Firefox / Safari です（iPhone・Android・PC）。インターネット接続は要りません。

## 保存されるデータ

入力した内容は、ブラウザの `localStorage` にだけ保存されます。どこにも送信しません。

| ツール | 保存キー |
|---|---|
| ブラインドタイマー | `pokerjp-blind-timer:v1` |
| ストラクチャー自動生成 | `pokerjp-structure:v1` |
| トーナメント管理 | `pokerjp-tournament:v1` |
| ポイント配分表 | `pokerjp-points:v2` |

ブラウザのデータを消すと、保存した内容も消えます。大切な大会の状態は、ツールの「書き出し／保存」機能でファイルにも残してください。

## 注意

- ポイントや点数は、現金や景品と交換しない、得点管理のためのものです。このツールは金銭の管理をしません。
- ブラインド表やポイント配分は、一般的な形を参考にした「目安」です。公式の基準や統計にもとづくものではありません。
- ブラウザの閲覧履歴やサイトデータの削除、プライベートブラウズでは、保存した内容が消えます。

## ソースコードについて

JavaScript と CSS は、各 HTML の中に入っています（ビルド不要）。関数には doxygen 形式のコメント（`@brief` `@param` `@return` `@details`）を付けてあります。

## ファイル一覧

```
README.md          このファイル
LICENSE            MIT-0 のライセンス文
blind-timer.html   ブラインドタイマー
blind-timer.md     その使い方
structure.html     ストラクチャー自動生成
structure.md       その使い方
tournament.html    トーナメント管理
tournament.md      その使い方
points.html        ポイント配分表
points.md          その使い方
```

## ライセンス

[MIT No Attribution（MIT-0）](LICENSE)。著作権表示やライセンス文を残さなくても、自由に使い、改変し、再配布できます。無保証です。

Copyright (c) 2026 poker.jp
