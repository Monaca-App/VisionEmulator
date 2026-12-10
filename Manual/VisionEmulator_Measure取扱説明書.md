# VisionEmulator × Measure（寸法・面積・角度計測）取扱説明書

👉 [← VisionEmulator 操作説明書（総合）に戻る](./VisionEmulator操作説明書.Md)  
👉 [→ エラー挿入方法ガイド（場面別・拡張機能別）](./エラー挿入方法.md)  
👉 [→ VisionAddIn_Measure 取扱説明書（Excel 側リファレンス）](https://github.com/Monaca-App/VisionAddIn/blob/main/Manual/Inspect/Measure/Measure取扱説明書.Md)

---

> [!TIP]
> **基準ゲージや実物ワークが手元になくても、「幅・高さ・面積・傾き角度（`Vis_MeasureDim`）」の計測テストと誤差検証が PC 1 台で完結！**  
> 本書は、初めて **Monaca VisionEmulator** を使う方に向けて、 **Measure（寸法・面積・角度計測）** 拡張機能を仮想カメラ上で動かし、回転ズレ・ピンボケ・露出変動が寸法値に与える影響を事前に検証する手順を分かりやすく解説します。

---

## 目次

- [1. VisionEmulator × Measure でできること](#1-visionemulator--measure-でできること)
- [2. はじめての 5 ステップ（仮想カメラ起動〜Excel 寸法計測テスト）](#2-はじめての-5-ステップ仮想カメラ起動excel-寸法計測テスト)
- [3. 現場トラブル再現 ＆ 計測安定化レシピ](#3-現場トラブル再現--計測安定化レシピ)
- [4. オフライン精度ベンチマーク（混同行列・処理時間確認）](#4-オフライン精度ベンチマーク混同行列処理時間確認)
- [5. よくある質問（FAQ）・つまずき対策](#5-よくある質問faqつまずき対策)

---

## 1. VisionEmulator × Measure でできること

非接触の画像寸法計測では、「ワークが数度傾いたときに幅（`WIDTH`）や角度（`ANGLE`）がどう変化するか」「照明が暗くなったりピントが甘くなったときに寸法誤差がどれくらい出るか」を事前に把握しておくことが重要です。VisionEmulator を使えば、これらの条件を数値指定で自在に再現できます。

| 検証したいこと | 実機だけのテスト（従来の課題） | VisionEmulator を使ったテスト |
| :--- | :--- | :--- |
| **ワーク傾き角度（`ANGLE`）の追従確認** | 分度器でワークを正確に 5°・10° 傾けるのが大変 | `GeometricShift` の **回転（`-30°〜+30°`）** スライダーで正確に角度を与えて `ANGLE` 計測を検証 |
| **ピンボケによるエッジ太り・寸法誤差の確認** | レンズのフォーカスリングを手で回すため再現性がない | `GaussianBlur`（半径 `1〜10`）でぼけ量ごとの `WIDTH` / `HEIGHT` / `AREA` の変化を定量計測 |
| **Excel 公差判定シートの事前デバッグ** | 公差外れの不良品ワークをわざわざ加工して用意する必要がある | 露出・回転・欠陥注入で意図的に公差外れの値を発生させ、Excel の `PASS`/`FAIL` 判定とグラフ動作を事前確認 |

---

## 2. はじめての 5 ステップ（仮想カメラ起動〜Excel 寸法計測テスト）

### Step 1：仮想カメラチャネルを開いて配信方式を選ぶ

![仮想カメラチャネル詳細設定画面](./images/vision_emulator_channel_dialog.svg)

1. `VisionEmulator.exe` を起動し、チャネルを新規追加（または既存チャネルを編集）します。
2. **`[入力・出力ストリーム]`** タブで、動作モードに **`合成 HTTP MJPEG 配信（SyntheticHttpMjpeg）`**（または実写テスト画像を使う場合は **`画像フォルダ HTTP MJPEG 配信（FolderHttpMjpeg）`**）を選択し、ポート番号（例：`18103`）を確認します。

### Step 2：`[合成プリセット・ワーク生成]` タブで計測対象ワークを準備する
1. **`[合成プリセット・ワーク生成]`** タブで、明るい前景ワークが表示されるプリセット（例：`PcbComponentBoard` や単一 LED 表示、または現場ワーク画像フォルダ）を選びます。
2. **`[プレビュー更新]`** を押して、暗い背景に対してワークがくっきり映っていることを確認します。

![Measure 用 合成プリセット・ワーク生成画面イメージ](./images/vision_emulator_preset_measure.svg)

### Step 3：下部ドロップダウンから `[Measure] 拡張` タブを表示して設定する
1. 詳細設定ダイアログ左下の **「拡張機能タブ」** ドロップダウンから **`[Measure] 拡張`** を選択します。
2. オフライン評価対象と合格スコア閾値を確認し、 **`[保存 (OK)]`** をクリックします。

![Measure 拡張専用チューニングタブ](./images/vision_emulator_tab_measure.svg)

| 設定項目 | 説明 | 初心者向けのおすすめ設定 |
| :--- | :--- | :--- |
| **オフライン精度評価対象に含める** | ベンチマーク画面で `VisionAnalysis.Measure.dll` を使った自動評価に含めるか（保存キー：`measure.BenchmarkEnabled`） | チェック **ON**（既定） |
| **合格スコア閾値 (%)** | 良品（OK）と判定する最小評価スコア閾値（`0〜100`、保存キー：`measure.Threshold`） | まずは既定の **`80`** のままで OK |

### Step 4：配信開始して Excel（VisionAddIn）から 4 モード計測を実行する

![メイン画面からの配信開始イメージ](./images/vision_emulator_main_gui.svg)

1. メイン画面でチャネルを選択し、 **`配信開始`** をクリックします（`ツール(T)` → `映像比較モニター` で配信映像をリアルタイム確認できます）。

![リアルタイム映像・異常注入比較モニター](./images/vision_emulator_stream_monitor.svg)

2. Excel の VisionAddIn シートから `Vis_MeasureDim` を実行し、幅・高さ・面積・角度が返ってくることを確認します。

```csv
,PARAM, SCALE_MM_PX, Text, "校正係数(mm/px)", "0.025"
,SEQUENCE, 010, Cam_Open, "http://127.0.0.1:18103/snapshot.png"
,SEQUENCE, 020, Cam_SetROI, "ROI_PART", "0.15,0.15,0.70,0.70"
,SEQUENCE, 030, Cam_Capture
,SEQUENCE, 040, Vis_MeasureDim, "ROI_PART", "WIDTH", "$SCALE_MM_PX$"
,SEQUENCE, 042, Vis_MeasureDim, "ROI_PART", "HEIGHT", "$SCALE_MM_PX$"
,SEQUENCE, 044, Vis_MeasureDim, "ROI_PART", "AREA", "$SCALE_MM_PX$"
,SEQUENCE, 046, Vis_MeasureDim, "ROI_PART", "ANGLE", "$SCALE_MM_PX$"
,SEQUENCE, 050, Cam_PasteToCell, "B14", "320,240"
,SEQUENCE, 060, Cam_Close
```

- 結果セルへ **`OK: WIDTH=12.345mm`** / **`OK: AREA=104.933mm2`** / **`OK: ANGLE=0.000deg`** のように返却されます。

> [!NOTE]
> **サンプルファイル同梱**: 上記の接続・検査シーケンスは、サンプルフォルダ内の **VisionEmulator_Measure.csv**・**VisionEmulator_Measure_Sample.xlsx**・**$(System.Collections.Hashtable.Vemu)** としてそのまま実行できる形で同梱されています。

### Step 5：ライブスライダーで「回転・ぼけ・露出変化」を与えて変化を確認する

![手動トリガ・ライブワーク操作パネル](./images/vision_emulator_manual_trigger.svg)

1. **`ツール(T)` → `手動トリガ操作`** を開きます。
2. **回転スライダー** を `+10°` に動かしてから Excel で再計測すると、`ANGLE` の計測値が追従して変化することを確認できます。
3. **露出スライダー** や **ぼけスライダー** を動かし、公差内に収まる許容範囲を確認します。

---

## 3. 現場トラブル再現 ＆ 計測安定化レシピ

![光学異常・欠陥注入タブ画面イメージ](./images/vision_emulator_tab_fault.svg)

| 再現したい現場トラブル | VisionEmulator での設定手順 | Excel（VisionAddIn）側の確認・調整ポイント |
| :--- | :--- | :--- |
| **① ラベル・部品の斜め貼り角度テスト** | `手動トリガ操作` の **回転スライダー** を `-15°`〜`+15°` へ変更 | `Vis_MeasureDim(..., "ANGLE", ...)` の出力が Excel の公差数式（例：`±3.0°` 以内）で正しく `PASS`/`FAIL` になるか検証します。 |
| **② 照明劣化による寸法の細り・太り確認** | `[光学異常・欠陥注入]` タブで **`露出・照度変動（ExposureShift）`** を `-30` や `+30` に設定 | 輝度しきい値（`128`）付近で輪郭がどれくらい変動するかを把握し、実機照明の安定化要件を決めます。 |
| **③ ピントずれによるエッジぼやけ検証** | `[光学異常・欠陥注入]` タブで **`フォーカスぼけ（GaussianBlur）`** を半径 `2`〜`5` に設定 | ぼけが増えたときの `WIDTH` / `AREA` 誤差を確認し、カメラの AF ロックの重要性を検証します。 |

---

## 4. オフライン精度ベンチマーク（混同行列・処理時間確認）

![精度ベンチマーク・混同行列評価画面](./images/vision_emulator_benchmark.svg)

1. **`ツール(T)` → `精度ベンチマーク`** を開き、`[Measure] 拡張` が有効なチャネルを選択して **`[評価実行]`** をクリックします。
2. `VisionAnalysis.Measure.dll` で全フレームが一括評価され、判定精度と処理時間（Avg / P95 ms）を確認できます。

---

## 5. よくある質問（FAQ）・つまずき対策

| よくある疑問・トラブル | 原因と解決策 |
| :--- | :--- |
| **Q. 計測値が `0.000mm` になる** | 露出スライダーが暗すぎる（輝度 `128` 以上の画素がない）か、ROI 内にワークが入っていません。プレビューでワークが明るく映っているか確認してください。 |
| **Q. 校正係数（`mm/px`）は仮想カメラでは何を入れればいい？** | テスト時は `0.025` や `0.05`（既定値）などの仮の値を入れて動作確認し、実機カメラ導入時に定規・基準ゲージで求めた正確な係数へ差し替えます。 |
| **Q. 現場ワークの実写真で寸法テストをしたい** | 動作モードを **`画像フォルダ HTTP MJPEG 配信（FolderHttpMjpeg）`** にすると、実機で撮ったワーク画像を仮想カメラとして配信しながら校正係数や Excel 公差判定を検証できます。 |
| **Q. ライセンス未配置でも試せる？** | はい、起動から **10 分間** は全機能を試用できます。`VisionAddIn_Measure.License` をお持ちの場合はそのまま共用できます。 |
