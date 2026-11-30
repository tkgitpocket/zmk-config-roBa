# CLAUDE.md

このファイルは、Claude Code (claude.ai/code) がこのリポジトリで作業する際のガイドです。

## 概要

これは自作分割キーボード **roBa** 用のZMKファームウェア設定である。右手側にPMW3610トラックボールセンサーを搭載し、左右とも Seeeduino XIAO BLE を使用する。ローカルのビルド環境は無く、ファームウェアは全て GitHub Actions 経由でビルドされる。

roBa標準（[kumamuk-git/zmk-config-roBa](https://github.com/kumamuk-git/zmk-config-roBa)）からのカスタマイズの詳細・経緯は [memos/](memos/) フォルダを参照。

## ファームウェアのビルド

ファームウェアはGitHub Actions上のZMKホスト型ワークフローを使い、push/PR時に自動でビルドされる。

```yaml
# .github/workflows/build.yml
uses: zmkfirmware/zmk/.github/workflows/build-user-config.yml@main
```

[build.yaml](build.yaml) のビルドマトリクスは3つの成果物を生成する:

- `xiao_ble//zmk` + `roBa_R`（`studio-rpc-usb-uart` スニペット付き）— 右手側（central）
- `xiao_ble//zmk` + `roBa_L` — 左手側（peripheral）
- `xiao_ble//zmk` + `settings_reset` — BLEボンド情報リセット用

キーマップ可視化SVGを再生成するには、GitHub Actionsで **Draw Keymap** ワークフローを手動実行する。`config/*.keymap` を読み込み、`keymap-drawer/` に出力する。

## アーキテクチャ

### 主要ファイル

| ファイル | 役割 |
|------|---------|
| [config/roBa.keymap](config/roBa.keymap) | キーマップ全体: レイヤー・コンボ・ビヘイビア・マクロ |
| [config/west.yml](config/west.yml) | ZMK依存関係マニフェスト（cormoran/zmk main+dya = ZMK 4系、cormoran版pmw3610ドライバ、DYA Studioモジュール、zmk-layout-shift v2） |
| [boards/shields/roBa/roBa.dtsi](boards/shields/roBa/roBa.dtsi) | 共通ハードウェア定義: kscanマトリクス（4行×11列）、エンコーダー、トラックボールリスナー |
| [boards/shields/roBa/roBa_L.overlay](boards/shields/roBa/roBa_L.overlay) | 左手側: col-gpios 6本、エンコーダー有効 |
| [boards/shields/roBa/roBa_R.overlay](boards/shields/roBa/roBa_R.overlay) | 右手側: col-gpios 5本、col-offset=6、SPI経由のPMW3610トラックボール |

### スプリット構成

- **右手側 = central**（`ZMK_SPLIT_ROLE_CENTRAL`）: USB接続、トラックボール、ZMK Studio RPC
- **左手側 = peripheral**: エンコーダーのみ
- マトリクスは全体で4行×11列。右手側オーバーレイは `col-offset = <6>` で列6〜10を担当

### レイヤー

このブランチ（`dya-studio-level2-default-keymap`）では、キーマップをroBaオリジナル（upstream/main）に戻し、カスタマイズはDYA Studioで行う方針。経緯・差分は [memos/default-keymap-for-dya-studio.md](memos/default-keymap-for-dya-studio.md) 参照。

| 番号 | 名称 | 用途 |
|--------|--------|---------|
| 0 | default_layer | ベースQWERTY |
| 1 | FUNCTION | ファンクションキー |
| 2 | NUM | 数字・記号 |
| 3 | ARROW | 矢印・ショートカット |
| 4 | MOUSE | マウスボタン（トラックボールAMLで自動起動、700ms） |
| 5 | SCROLL | トラックボールスクロールモード（`&lt 5` で起動） |
| 6 | layer_6 | Bluetooth・`&studio_unlock`・`&tog_ls_on` |

レイヤーを追加・並び替える場合は、`roBa.keymap` 側の数値と `roBa_R.overlay` の `trackball_listener` 内の `layers = <N>` を手動で整合させること。

### トラックボール

cormoran版PMW3610ドライバは `automouse-layer` / `scroll-layers` に非対応のため、`roBa_R.overlay` の `trackball_listener`（input-processor）でオリジナルの挙動を再現している。AML＝`zip_temp_layer 4 700`、スクロール＝レイヤー5で `SCROLL_CHAIN(1, 16)`。速度は `trackball_speed_rip` / `trackball_scroll_rip` でDYA Studioから調整できる。

### 日本語配列対応（zmk-layout-shift）

`&kp` はzmk-layout-shift v2によりUS配列キーコードをJIS配列OS向けに自動変換する。初回フラッシュ後はレイヤー6の `&tog_ls_on` を一度押すこと（設定は不揮発保存）。

### エンコーダー

`enc_page`（PageUp/Down、レイヤー0）と `enc_tab`（Ctrl+PageUp/Down、ARROWレイヤー）は `zmk,behavior-runtime-sensor-rotate`。DYA Studioでレイヤー別に上書きでき、未設定ならオリジナルのスクロール系動作。エンコーダーの `steps` は24（オリジナルは12）。

### DYA Studio / ZMK 4系

ZMK 4系（cormoran/zmk `main+dya`）でDYA Studio Level 2に対応。詳細は [memos/dya-studio-integration.md](memos/dya-studio-integration.md) 参照。`dya-studio-level2` ブランチ由来の他のmemos（Apple用レイヤー、BT自動切断、AML調整など）は、このブランチでは取り除いた機能の記録。
