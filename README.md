# Wplace-BlueMarble-PickerFix

Blue Marble (Wplace.live 用ユーザースクリプト) の非公式ローカル修正版です。
本家 [SwingTheVine/Wplace-BlueMarble](https://github.com/SwingTheVine/Wplace-BlueMarble) v0.95.0 を土台に、スポイト（カラーピッカー）の不具合だけを直した個人用の配布リポジトリで、本家とは分離してあります。

## 修正内容（v0.95.1）

- 本家 Issue #526 相当：Wplace 1.7.20 以降、スポイトが違う色／透明を拾う問題
  - 原因：Blue Marble が全 fetch に 3000×3000 の焼き込みタイルを返し、スポイトは 1000×1000 前提で座標を読むためズレていた
  - 修正：スポイト向けには 1000×1000 タイルを返し、タイル以外の画像 fetch は横取りしない。描画に失敗した場合も元のタイルを返して固まらないようにした

## インストール

Tampermonkey で `BlueMarble-PickerFix-0.95.1.user.js` を開いてインストールしてください。
`@updateURL` / `@downloadURL` はこのリポジトリ自身を向いているので、更新チェックで本家版に置き換わることはありません。

## ライセンス

本家と同じ MPL-2.0（`LICENSE.txt` 参照）。原作者は SwingTheVine です。
