# フェアバリュードリル

M&Aバリュエーション学習用のスマホ優先SPAです。EV/EBITDA、株式価値、DCF、フェアネス判定の基礎を毎朝短時間で練習できます。

## セットアップ

```bash
npm install
npm run dev
```

開発サーバーには、起動した PC からだけ接続できます。スマホで確認する時だけ `npm run dev -- --host` で起動します（同じネットワークのほかの端末からも接続できるようになるため、確認が終わったら停止します）。

進捗は使っているブラウザの `localStorage` にだけ保存されます。ログイン、サーバー、共有データベースはありません。

## ビルド

```bash
npm run build
```

## GitHub Pages デプロイ

この設定は GitHub リポジトリ名が `fairvalue-drill` である前提です。

```bash
npm run deploy
```

公開URL:

```text
https://cjosephkang-lab.github.io/fairvalue-drill/
```
