# poker.jp トーナメントツール

ポーカーの大会やホームゲームを運営するための、無料の Web ツール集です。サーバーも会員登録も要りません。HTML ファイルをブラウザで開くだけで動きます。

## ツール

| ツール | ファイル | 使い方 | できること |
|---|---|---|---|
| ブラインドタイマー | [`tourney/blind-timer.html`](tourney/blind-timer.html) | [docs/blind-timer.md](docs/blind-timer.md) | レベルごとの残り時間、ブレイク、音、全画面表示 |
| ストラクチャー自動生成 | [`tourney/structure.html`](tourney/structure.html) | [docs/structure.md](docs/structure.md) | 人数と時間から、ブラインド表と初期チップ配分の目安を作る |
| トーナメント管理 | [`tourney/tournament.html`](tourney/tournament.html) | [docs/tournament.md](docs/tournament.md) | 参加者の登録、席決め、脱落、追加参加、テーブルのバランス調整、表示用画面 |
| ポイント配分表 | [`tourney/points.html`](tourney/points.html) | [docs/points.md](docs/points.md) | 参加人数から、順位ごとのポイント配分を作る |

「ストラクチャー自動生成」で作った表は、ボタン1つで「ブラインドタイマー」に渡せます。

## 使いはじめる

1. このリポジトリを取得します（`git clone`、または ZIP をダウンロード）。
2. `tourney/` の中の HTML をブラウザで開きます。
   - ファイルをダブルクリックするだけで使えます。
   - 「ストラクチャー自動生成」は「ブラインドタイマー」を開くので、2つは同じフォルダに置いてください。
3. Web サイトとして公開するときは、`tourney/` フォルダをそのままサーバーに置きます。
   - 各ページは `../index.html`（トップページ）と `../favicon.ico` を参照しています。必要に応じて書き換えるか、同じ場所に置いてください。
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

## 開発

JavaScript は、各 HTML の中に入っています（ビルド不要）。計算の部分は、HTML の中で `/*CORE*/` と `/*END*/` のコメントで囲んであり、画面（DOM）に依存しません。

```sh
npm test       # 単体テスト（Node 18 以上。外部パッケージは不要）
npm run doc    # doxygen のドキュメントを build/doxygen/html に作る（doxygen 1.9 以降が必要）
```

- `tests/` は、HTML から `CORE` 部分を取り出して Node で検査します。ブラウザは使いません。
- `npm run doc` は、`tools/extract-js.mjs` で HTML の中の `<script>` を `build/js/` に取り出してから、doxygen を実行します（doxygen は HTML の中の JavaScript を読めないためです）。
- コメントは doxygen 形式（`@brief` `@param` `@return` `@details`）で書いてあります。

### フォルダの構成

```
tourney/    ツール本体（4つの HTML）
docs/       各ツールの使い方
tests/      単体テスト
tools/      doxygen 用の取り出しスクリプト
Doxyfile    doxygen の設定
```

## ライセンス

[MIT No Attribution（MIT-0）](LICENSE)。著作権表示やライセンス文を残さなくても、自由に使い、改変し、再配布できます。無保証です。

Copyright (c) 2026 poker.jp
