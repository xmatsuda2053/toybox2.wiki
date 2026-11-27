# HubOffice

西暦・和暦変換や QR コード生成など、事務作業で役立つオフラインツールをサイドパネルで一元利用できる Chrome / Edge 向けブラウザ拡張機能（Manifest V3）

- **配布形態**: ブラウザ拡張機能 (ZIP)
- **タグ規約**: `ext-huboffice@v<version>`

## 最新バージョン ダウンロード

- **最新バージョン**: `v0.1.0`（公開日: 2026-11-27）
- **配布ファイル**: [huboffice-extension-v0.1.0.zip](https://github.com/xmatsuda2053/toybox2/releases/download/ext-huboffice%40v0.1.0/huboffice-extension-v0.1.0.zip)
- **GitHub Release**: [ext-huboffice@v0.1.0](https://github.com/xmatsuda2053/toybox2/releases/tag/ext-huboffice%40v0.1.0)

## インストール・利用手順

1. 下記のダウンロードリンクから `huboffice-extension-v<version>.zip` をダウンロードし、任意のフォルダへ展開します（展開直下に `manifest.json` が配置されます）。
2. Chrome（`chrome://extensions`）または Edge（`edge://extensions`）を開き、「デベロッパー モード（開発者モード）」を有効にします。
3. 「パッケージ化されていない拡張機能を読み込む（展開して読み込み）」をクリックし、展開したフォルダを選択します。
4. 既存バージョンからの更新時は、新しい展開フォルダで上書きしたうえで拡張機能一覧の更新ボタン（再読み込み）を押してください。

## リリース履歴

| バージョン | 公開日 | ダウンロード | Release ページ |
| :--- | :--- | :--- | :--- |
| `v0.1.0` | 2026-11-27 | [huboffice-extension-v0.1.0.zip](https://github.com/xmatsuda2053/toybox2/releases/download/ext-huboffice%40v0.1.0/huboffice-extension-v0.1.0.zip) | [ext-huboffice@v0.1.0](https://github.com/xmatsuda2053/toybox2/releases/tag/ext-huboffice%40v0.1.0) |

### 各バージョンの変更内容

#### v0.1.0 (2026-11-27)

### 初回運用テストリリース（v0.1.0）

事務作業で役立つオフラインツールをブラウザのサイドパネルで一元管理・切り替え利用できる Chrome / Edge 向け拡張機能 **HubOffice** の初回運用テスト版リリースです。

### 主な機能

- **西暦・和暦相互変換ツール** ([#590](https://github.com/xmatsuda2053/toybox2/issues/590), [#591](https://github.com/xmatsuda2053/toybox2/issues/591))
  - 西暦カレンダー選択および和暦入力（漢字フル表記・1 文字略記・英字略記・連続数字・年/年月のみ等）による双方向変換とワンクリックコピーに対応。
  - カレンダー選択（`datepicker-input`）では「日 ⇄ 月 ⇄ 年」ビュー切替・元号クイックジャンプ（令和〜明治）・西暦年直接入力に対応し、昭和・平成初期・明治等の日付も素早く選択可能。
- **QR コード生成ツール** ([#590](https://github.com/xmatsuda2053/toybox2/issues/590))
  - URL やテキストからオフラインで QR コードを即時生成し、複数サイズでの PNG ダウンロード・コピーに対応。
- **サイドパネル操作性とカスタマイズ** ([#590](https://github.com/xmatsuda2053/toybox2/issues/590), [#594](https://github.com/xmatsuda2053/toybox2/issues/594), [#595](https://github.com/xmatsuda2053/toybox2/issues/595))
  - ツール一覧ホーム画面、よく使うツールのピン留め機能、ショートカット（`Alt+Shift+O`）による Side Panel 開閉トグル、ライト／ダーク／システムテーマ切替を搭載。

---

[← Home（全アプリ一覧）へ戻る](Home)
