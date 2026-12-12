# Extension Installer

閉域環境向けに配布用 JSON パッケージ（*-package.json）からフォルダ構成を含めて拡張機能を直接生成・更新する専用インストーラ拡張機能（Manifest V3）

- **配布形態**: ブラウザ拡張機能 (ZIP)
- **タグ規約**: `ext-installer@v<version>`

## 最新バージョン ダウンロード

- **最新バージョン**: `v1.0.0`（公開日: 2026-12-12）
- **配布ファイル**: [extension-installer-v1.0.0.zip](https://github.com/xmatsuda2053/toybox2/releases/download/ext-installer%40v1.0.0/extension-installer-v1.0.0.zip)
- **閉域環境向け 初回導入コピペ用テキスト**: [extension-installer-v1.0.0-bootstrap.txt](https://github.com/xmatsuda2053/toybox2/releases/download/ext-installer%40v1.0.0/extension-installer-v1.0.0-bootstrap.txt)
- **GitHub Release**: [ext-installer@v1.0.0](https://github.com/xmatsuda2053/toybox2/releases/tag/ext-installer%40v1.0.0)

## インストール・利用手順

1. 通常環境では `extension-installer-v<version>.zip` をダウンロードして任意のフォルダへ展開します（展開直下に `manifest.json` が配置されます）。
2. 外部接続が制限された閉域環境へ初回導入する場合は、`extension-installer-v<version>-bootstrap.txt` に記載された 4 ファイル（`manifest.json` / `background.js` / `installer.html` / `installer.js`）の内容をローカルの同一フォルダへ同名で保存します。
3. Chrome（`chrome://extensions`）または Edge（`edge://extensions`）を開き、「デベロッパー モード（開発者モード）」を有効にして「パッケージ化されていない拡張機能を読み込む」から上記フォルダを選択します。
4. 導入後はツールバーの Extension Installer アイコンをクリックしてタブを開き、各拡張機能の配布用 JSON（`*-package.json`）を読み込んで任意フォルダへ直接展開・更新できます。

## リリース履歴

| バージョン | 公開日 | ダウンロード | Release ページ |
| :--- | :--- | :--- | :--- |
| `v1.0.0` | 2026-12-12 | [extension-installer-v1.0.0.zip](https://github.com/xmatsuda2053/toybox2/releases/download/ext-installer%40v1.0.0/extension-installer-v1.0.0.zip)<br>[extension-installer-v1.0.0-bootstrap.txt](https://github.com/xmatsuda2053/toybox2/releases/download/ext-installer%40v1.0.0/extension-installer-v1.0.0-bootstrap.txt) | [ext-installer@v1.0.0](https://github.com/xmatsuda2053/toybox2/releases/tag/ext-installer%40v1.0.0) |

### 各バージョンの変更内容

#### v1.0.0 (2026-12-12)

### 初回リリース（v1.0.0）

- **閉域環境向け専用インストーラ拡張機能を追加** ([#745](https://github.com/xmatsuda2053/toybox2/issues/745))
  - 配布用 JSON パッケージ（`*-package.json`）のファイル選択・ドラッグ＆ドロップおよびテキスト直接貼り付けに対応し、File System Access API によりサブフォルダ構成を含めて拡張機能ファイルを直接生成・更新できる最小構成（4 ファイル）の Manifest V3 拡張機能を追加しました。
  - 書き出し前に全ファイルのパス正規化・バイト長確認・SHA-256 整合性検証を実施します。

---

[← Home（全アプリ一覧）へ戻る](Home)
