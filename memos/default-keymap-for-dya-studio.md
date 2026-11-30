# キーマップをオリジナルに戻す（dya-studio-level2-default-keymap）

`dya-studio-level2` から派生。カスタマイズ（レイヤー・コンボ・記号配置）をDYA Studioで行うため、`config/roBa.keymap` と `boards/shields/roBa` をupstream/main（kumamuk-git）に戻した。

## 戻したもの
- キーマップ全体（レイヤー0〜6）。レイヤー7〜11、`mo2`〜`moI`、`out_bt_*`、`long/medium_hold_mod_tap`、`mouse_scroll` 系は削除（`scroll_up_down` はenc_page/enc_tabに置換）。
- 静的コンボはオリジナルの5つも削除（DYA Studioで定義する）。
- `roBa.dtsi`、`roBa_L.overlay`、`Kconfig.*`、`roBa.zmk.yml`（改行コードをLFに統一）。

## 残したもの
- DYA関連一式（west.yml、`roBa_R.conf`/`roBa_L.conf`、ドライバ設定、速度用runtime-input-processor、`SCROLL_CHAIN`）。
- zmk-layout-shift（`&kp` のJIS変換）。オリジナルの記号コードを今の記号配置と同じJIS出力にするために必要。
- エンコーダー `steps = <24>`（12では回転量が足りないため）。
- BTレイヤーに `&studio_unlock`（`STUDIO_LOCKING=y`のため）と `&tog_ls_on`。
- 各レイヤーの `display-name`。

## 作り直したもの
- `trackball_listener`: 旧ドライバの `automouse-layer`/`scroll-layers` の代わりに、AML 700ms（レイヤー4）とスクロール（レイヤー5、1/16）をprocessorで再現。MOUSE_CTRL・slow/fastスクロール用リスナーは削除。
- エンコーダー: `inc_dec_kp` を runtime-sensor-rotate（既定値は同じPageUp/Down）に置換。
