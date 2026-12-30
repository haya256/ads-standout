# Ads Standout

DuckDuckGo・X(Twitter) の広告を枠線でハイライトするブラウザ拡張機能です。

## 対応サイト

- **DuckDuckGo** — 検索結果のスポンサーリンク
- **X (Twitter)** — タイムラインのプロモーションツイート

## インストール

### Chrome / Edge

1. このリポジトリをクローンまたはZIPでダウンロード
2. `chrome://extensions/`（Edgeは `edge://extensions/`）を開く
3. 「デベロッパーモード」をオン
4. 「パッケージ化されていない拡張機能を読み込む」→ このフォルダを選択

## 動作

- 広告要素を枠線で囲む
  - DuckDuckGo: オレンジがかった赤の枠
  - X (Twitter): グレーの枠
- 動的に追加される広告にも対応（MutationObserver）

## ライセンス

[MIT](LICENSE)
