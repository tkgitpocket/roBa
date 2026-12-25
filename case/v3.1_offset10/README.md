# roBa v3系 改造ケース（1cmオフセット・25mmトラックボール対応）

[kumamuk-git/roBa](https://github.com/kumamuk-git/roBa) の配布ケースをもとにした改造版です。
右は、25mmボールと、センサーを親指側へ10mmずらすオフセット基板の組み合わせに合わせています。左も同じ固定方式、リセットカバー、USB-Cのくぼみにそろえています。

オリジナルから何を変えたかは [CHANGES.md](CHANGES.md) に記録しています。

## 状態

| 部品 | 状態 |
|---|---|
| MX右 リセットカバー | 試着済み。問題なし |
| MX右 上フレーム・プレート | 1つ前の版で試着済み。現在の版（マイコンの窓の段を斜面に変更、プレートのボールケース側を1.3延長）は未印刷 |
| ボトムB（ラッチ） | 1つ前の版で試着済み。現在の版（ピンヘッダーの逃げ、手前のひさし、元のねじ穴の削除）は未印刷 |
| ボトムA（ねじ） | 試作済み。現在の版は未印刷（ボトムBの予備） |
| LP右 上フレーム・スイッチプレート | 1つ前の版で試着済み（プレートの入りがやや固い、ボールケース側がきつい）。両方を直した現在の版は未印刷 |
| MX左 ボトム・リセットカバー | 試着済み。はめ込み、リセット、電池の収まりとも問題なし |
| MX左 上フレーム | 1つ前の版で試着済み。現在の版（マイコンの窓の段を斜面に変更）は未印刷 |
| MX左 プレート | オリジナルのまま |
| LP左 上フレーム・スイッチプレート | 未印刷。ボトムとリセットカバーはMX左と共通 |

強度の試験はしていません。使う前に、電池を入れない状態で奥まで閉まるか、当たる所がないかを確かめてください。

## 組み合わせ

### 右

| 部品 | MX右 | LP右 | STEP | 3MF |
|---|---|---|---|---|
| 上フレーム（MX） | ○ | | `MX_R_top_frame` | あり |
| スイッチプレート（MX） | ○ | | `MX_R_key_plate` | あり |
| 上フレーム（LP） | | ○ | `LP_R_top_frame` | あり |
| スイッチプレート（LP） | | ○ | `LP_R_key_plate` | あり |
| ボトムB（ラッチ） | ○ | ○ | `R_bottom_B_latch` | あり |
| ボトムA（ねじ・Bの代わり） | ○ | ○ | `R_bottom_A_screw` | なし |
| リセットカバー | ○ | ○ | `R_reset_cover` | あり |

### 左

| 部品 | MX左 | LP左 | STEP | 3MF |
|---|---|---|---|---|
| 上フレーム（MX） | ○ | | `MX_L_top_frame` | あり |
| スイッチプレート（MX・オリジナルのまま） | ○ | | `MX_L_key_plate` | あり |
| 上フレーム（LP） | | ○ | `LP_L_top_frame` | あり |
| スイッチプレート（LP） | | ○ | `LP_L_key_plate` | あり |
| ボトム（ラッチ） | ○ | ○ | `L_bottom_latch` | あり |
| リセットカバー（左専用） | ○ | ○ | `L_reset_cover` | あり |

- `step/`：完成形のCADデータ
- `3mf/`：印刷データ（Bambu Lab A1 mini、0.4mmノズル、PLAを想定。向きとサポートは設定済み）
- `src/`：設計の元データ（テキスト形式のCAD言語 Partdown）。寸法と変更理由のコメント入り

ボトムAには M1.4×5 の平頭ねじを2本使います。

## 印刷

- 向きは3MFのまま使います（自動の向き調整は使わない）。
- サポートが必要なのは、MX左右の上フレーム、MX右のプレート、LP左右の上フレームです。LP左右のプレートは上面を下にして、サポートなしで印刷します。
- ボトムのリング溝は、天井が宙に渡して印刷されます。荒れる場合はブリッジの流量を上げ、速度を下げると改善しました。

## src/ の元になるファイル

`src/` の各部品は、次のSTEPを読み込んで加工しています。元のSTEPは `src/` に含めていません。

| src | 読み込むSTEP | 出典 |
|---|---|---|
| `case_bottom_latch` `case_bottom_screw` | `bottom_r_lp_coropit_1704a8.step` | `case/v3/forLP/forCOROPIT/bottom_R_LP_COROPIT.stp` |
| `case_top_lp`（`key_plate_lp` は同じSTEPの寸法で描き起こし） | `top_r_lp_coropit.step` | `case/v3/forLP/forCOROPIT/top_R_LP_COROPIT.stp` |
| `case_top_lp_left`（`key_plate_lp_left` は同じSTEPの寸法で描き起こし） | `top_l_lp.step` | `case/v3/forLP/top_L_LP.stp` |
| `key_plate` | `top_r_plate.step` | `case/v3.1/top_R_plate.stp` |
| `case_top_mx` | `top_r_frame_offset10.step` | `case/v3.1/top_R_frame.stp` を10mmオフセット用に加工したもの（未収録） |
| `case_top_left` | `top_l_frame.step` | `case/v3.1/top_L_frame.stp` |
| `key_plate_left` | `top_l_plate.step` | `case/v3.1/top_L_plate.stp` |
| `case_bottom_left` | `bottom_l.step` | `case/v3/bottom_L.stp` |

## ライセンス

オリジナルと同じ [GPL-3.0](../../LICENSE) です。元のデザインは kumamuk-git 氏によるものです。
