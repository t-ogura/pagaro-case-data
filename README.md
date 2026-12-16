# Pagaro ケースデータ

KBDfans の Agar Mini ケースに入る 40 キーのキーボード「Pagaro」の、3D 印刷品、トッププレート、フォームのデータです。

組み立て手順は [pagaro-buildguide](https://github.com/t-ogura/pagaro-buildguide)、ファームウェアは [rmk-keyboard-pagaro](https://github.com/t-ogura/rmk-keyboard-pagaro) にあります。

## ライセンス

このリポジトリのデータは [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja) で提供します。

- 作者名の表示が必要です。
- 商用利用はできません。データ自体の販売、およびこのデータから出力・加工したものの販売を含みます。
- 改変したデータを配布する場合は、同じライセンスにしてください。

商用利用を希望する場合は個別にご相談ください。全文は [LICENSE](LICENSE) にあります。

## ファイル

`v0.1/` は、基板 v0.1 に合わせたデータです。どれも単位は mm です。STL は STEP から作ったもので、形は同じです。

### `print/`：3D 印刷品

| ファイル | 個数 | 使う所 |
|---|---|---|
| `trackball_case_v4` | 1 | トラックボールケース。センサーと LED 基板を収め、M2 × 4 mm のネジ 3 本で Main 基板に留めます |
| `amoled_mount_v2` | 1 | ディスプレイのエンクロージャー。AMOLED パネルを両面テープで貼り、M2 × 8 mm のネジ 4 本で MCU 基板と一緒に留めます |
| `amoled_button_v2` | 2 | エンクロージャーの上から、MCU 基板の BOOT と RESET を押すボタン。エンクロージャーの穴に入れるだけです |
| `knob_a_dome` | 2 | エンコーダのノブ |
| `spacer_2.5mm` | 4 | Main 基板と MCU 基板の間（H1〜H4） |

作者は黒の PETG で印刷しています。

### `plate/`：トッププレート（厚さ 1.5 mm）

| ファイル | 使うとき |
|---|---|
| `plate_1.5mm_sw14.0.step`、`plate_outline_sw14.0.dxf` | 板金などで注文するとき（スイッチの穴 14.0 mm） |
| `plate_1.5mm_sw14.1.step`、`.stl`、`plate_outline_sw14.1.dxf` | 3D 印刷するとき（スイッチの穴 14.1 mm） |

### `foam/`：フォーム（遊舎工房のレーザーカット用）

| ファイル | 厚さ | 使う所 |
|---|---|---|
| `foam_bottom_2mm.svg` | 2 mm | 基板とケースの底の間 |
| `foam_top_3mm.svg` | 3 mm | 基板とプレートの間。任意です（ビルドガイドでは、既製品のプレート用フォームを使っています） |

どちらも 500 × 100 mm のシートに並べた線だけのデータです。赤の線が内側の穴（先に切る）、青の線が外形（あとで切る）です。
[遊舎工房のレーザーカット](https://yushakobo.jp/lasercut/) に出すときは、遊舎工房のテンプレートをダウンロードし、
500 × 100 のシートの枠の中に、大きさを変えずにこの線を貼り付けてください（赤と青の色はそのまま使えます）。
