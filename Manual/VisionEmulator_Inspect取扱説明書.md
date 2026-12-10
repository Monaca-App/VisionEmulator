# VisionEmulator × Inspect（部品有無・外観差分検査）取扱説明書

👉 [← VisionEmulator 操作説明書（総合）に戻る](./VisionEmulator操作説明書.Md)  
👉 [→ エラー挿入方法ガイド（場面別・拡張機能別）](./エラー挿入方法.md)  
👉 [→ VisionAddIn_Inspect 取扱説明書（Excel 側リファレンス）](https://github.com/Monaca-App/VisionAddIn/blob/main/Manual/Inspect/Inspect/Inspect取扱説明書.Md)

---

> [!TIP]
> **不良基板や欠品ワークを用意せずに「部品有無（`Vis_CheckPresence`）」「外観差分（`Vis_DiffCheck`）」を徹底テスト！**  
> 本書は、初めて **Monaca VisionEmulator** を使う方に向けて、 **Inspect（部品有無・外観差分検査）** 拡張機能を仮想カメラ上でシミュレートし、良品マスター登録・位置ズレ許容範囲の確認・欠品検出テストを PC 1 台で行う手順を分かりやすく解説します。

---

## 目次

- [1. VisionEmulator × Inspect でできること](#1-visionemulator--inspect-でできること)
- [2. はじめての 5 ステップ（仮想基板カメラ起動〜Excel 連携テスト）](#2-はじめての-5-ステップ仮想基板カメラ起動excel-連携テスト)
- [3. 現場トラブル再現 ＆ しきい値チューニングレシピ](#3-現場トラブル再現--しきい値チューニングレシピ)
- [4. オフライン精度ベンチマーク（混同行列・見逃し率 0% 確認）](#4-オフライン精度ベンチマーク混同行列見逃し率-0-確認)
- [5. よくある質問（FAQ）・つまずき対策](#5-よくある質問faqつまずき対策)

---

## 1. VisionEmulator × Inspect でできること

部品有無チェックや外観差分検査は、「ワークのわずかな位置ズレや照明変化で良品を NG にしないこと（過検出防止）」と「欠品・逆挿し・異物を確実に NG にすること（見逃し防止）」のバランス調整が肝心です。VisionEmulator なら、その境界値を机上で何度でも安全にテストできます。

| 検証したいこと | 実機だけのテスト（従来の課題） | VisionEmulator を使ったテスト |
| :--- | :--- | :--- |
| **部品欠品・極性反転・異物の再現** | わざわざ部品を外した不良基板を作る必要がある | 合成プリセット **`部品実装基板ワーク（PcbComponentBoard）`** や `SyntheticDefectOverlay` で瞬時に欠品・異物を再現 |
| **位置ズレ許容幅のテスト** | ワークを手で少しずつずらして試すため再現性がない | `GeometricShift`（X/Y `±80px`、回転 `±30°`）で 1px 刻みにスコア低下カーブを調査 |
| **実機採取画像の繰り返し再生** | ラインを止めないと過去 NG 画像を再テストできない | **`画像フォルダ HTTP MJPEG 配信（FolderHttpMjpeg）`** で現場の良品・不良品画像を仮想カメラとして循環再生 |

---

## 2. はじめての 5 ステップ（仮想基板カメラ起動〜Excel 連携テスト）

### Step 1：仮想カメラチャネルを開いて配信方式を選ぶ

![仮想カメラチャネル詳細設定画面](./images/vision_emulator_channel_dialog.svg)

1. `VisionEmulator.exe` を起動し、チャネルを新規追加（または既存チャネルを編集）します。
2. **`[入力・出力ストリーム]`** タブで、動作モードに **`合成 HTTP MJPEG 配信（SyntheticHttpMjpeg）`** を選択し、ポート番号（例：`18102`）を確認します。  
   ※ 手元に現場で撮った基板写真がある場合は **`画像フォルダ HTTP MJPEG 配信（FolderHttpMjpeg）`** を選んでフォルダを指定することもできます。

### Step 2：`[合成プリセット・ワーク生成]` タブで仮想基板ワークを作る
1. **`[合成プリセット・ワーク生成]`** タブを開き、合成プリセットに **`部品実装基板ワーク（PcbComponentBoard）`** を選択します。
2. 初期ワーク値を正常状態（良品レイアウト）にし、 **`[プレビュー更新]`** を押して基板イメージが表示されることを確認します。

![Inspect 用 合成プリセット・ワーク生成画面イメージ](./images/vision_emulator_preset_inspect.svg)

### Step 3：下部ドロップダウンから `[Inspect] 拡張` タブを表示して設定する
1. 詳細設定ダイアログ左下の **「拡張機能タブ」** ドロップダウンから **`[Inspect] 拡張`** を選択します。
2. 評価設定を確認して **`[保存 (OK)]`** をクリックします。

![Inspect 拡張専用チューニングタブ](./images/vision_emulator_tab_inspect.svg)

| 設定項目 | 説明 | 初心者向けのおすすめ設定 |
| :--- | :--- | :--- |
| **オフライン精度評価対象に含める** | ベンチマーク画面で `VisionAnalysis.Inspect.dll` を使った自動評価に含めるか（保存キー：`inspect.BenchmarkEnabled`） | チェック **ON**（既定） |
| **合格スコア閾値 (%)** | 良品（OK）と判定する最小一致スコア閾値（`0〜100`、保存キー：`inspect.Threshold`） | まずは既定の **`80`** のままで OK |

### Step 4：配信開始して Excel（VisionAddIn）から良品基準取得〜検査を実行する

![メイン画面からの配信開始イメージ](./images/vision_emulator_main_gui.svg)

1. メイン画面でチャネルを選択し、 **`配信開始`** をクリックします（`ツール(T)` → `映像比較モニター` で配信映像をリアルタイム確認できます）。

![リアルタイム映像・異常注入比較モニター](./images/vision_emulator_stream_monitor.svg)

2. まず正常状態で `Cam_CaptureRef`（または画像保存）を使って良品マスターを登録し、その後 `Vis_CheckPresence` と `Vis_DiffCheck` を実行します。

```csv
,SEQUENCE, 010, Cam_Open, "http://127.0.0.1:18102/snapshot.png"
,SEQUENCE, 020, Cam_SetROI, "ROI_CONN", "0.20,0.30,0.25,0.25"
,SEQUENCE, 025, Cam_SetROI, "ROI_AREA", "0.10,0.10,0.80,0.80"
; 良品状態のフレームを基準画像としてメモリ保持
,SEQUENCE, 030, Cam_CaptureRef
; 検査フレームを取得して部品有無と外観差分を判定
,SEQUENCE, 035, Cam_Capture
,SEQUENCE, 040, Vis_CheckPresence, "ROI_CONN", "", "0.80"
,SEQUENCE, 045, Vis_DiffCheck, "ROI_AREA", "", "3.0"
,SEQUENCE, 050, Cam_PasteToCell, "B12", "320,240"
,SEQUENCE, 060, Cam_Close
```

- 良品同士の比較であれば `OK:1.00`（`Vis_CheckPresence`）および `OK:0.0%`（`Vis_DiffCheck`）が返ります。

> [!NOTE]
> **サンプルファイル同梱**: 上記の接続・検査シーケンスは、サンプルフォルダ内の **VisionEmulator_Inspect.csv**・**VisionEmulator_Inspect_Sample.xlsx**・**$(System.Collections.Hashtable.Vemu)** としてそのまま実行できる形で同梱されています。

### Step 5：擬似欠陥・位置ズレを注入して NG 検出を確認する

![手動トリガ・ライブワーク操作パネル](./images/vision_emulator_manual_trigger.svg)

1. **`ツール(T)` → `手動トリガ操作`** を開き、 **`[強制 NG]`** または **Xズレ / ぼけスライダー** を動かします。
2. Excel 側で `Cam_Capture` → `Vis_CheckPresence` / `Vis_DiffCheck` を再実行し、 **`NG:0.41`** や **`NG:12.4%`** として確実に検出できることを確認します。

---

## 3. 現場トラブル再現 ＆ しきい値チューニングレシピ

![光学異常・欠陥注入タブ画面イメージ](./images/vision_emulator_tab_fault.svg)

| 再現したい現場トラブル | VisionEmulator での設定手順 | Excel（VisionAddIn）側の確認・調整ポイント |
| :--- | :--- | :--- |
| **① 部品欠品・異物付着の確実な検出テスト** | `[光学異常・欠陥注入]` タブで **`擬似欠陥オーバーレイ（SyntheticDefectOverlay）`** を選び、 **`周期発生（3回に1回）`** に設定 | 3 回目にだけ `NG` が返ることを確認し、正常時と不良時のスコア差が十分広いか確認します。 |
| **② 治具ガタによる位置ズレ耐性テスト** | `手動トリガ操作` の **Xズレ / Yズレ** を `±5px`, `±10px`, `±20px` と段階的に動かす | `Vis_DiffCheck`（差分）は位置ズレに敏感なため、治具で抑えられるズレ量と許容差分率（`Param3`）の適正値を見極めます。 |
| **③ 照明変動時の `CheckPresence` vs `DiffCheck` 比較** | `手動トリガ操作` の **露出スライダー** を `±20` 動かす | 正規化相互相関（`Vis_CheckPresence`）が照明変動に強いことを体感し、用途に応じたコマンド選択を最適化します。 |

> [!TIP]
> 時系列シナリオ（良品 3 枚 → 欠品 1 枚 → 良品 3 枚）や外部 HTTP トリガ連携の詳細は [エラー挿入方法.md](./エラー挿入方法.md) を参照してください。

---

## 4. オフライン精度ベンチマーク（混同行列・見逃し率 0% 確認）

![精度ベンチマーク・混同行列評価画面](./images/vision_emulator_benchmark.svg)

1. **`ツール(T)` → `精度ベンチマーク`** を開きます。
2. `[Inspect] 拡張` が有効なチャネルを選択して **`[評価実行]`** をクリックすると、`VisionAnalysis.Inspect.dll` による一括評価が走り、TP / TN / FP / FN と見逃し率（%）が算出されます。
3. 現場で採取した良品・NG 画像フォルダから **`ツール(T)` → `自動回帰パック生成`** で回帰パック（`*.vemu.xml`）を作っておくと、しきい値変更のたびに「見逃し率 0%」を自動検証できます。

![自動回帰テストセット生成画面](./images/vision_emulator_regression_pack.svg)

---

## 5. よくある質問（FAQ）・つまずき対策

| よくある疑問・トラブル | 原因と解決策 |
| :--- | :--- |
| **Q. `Vis_DiffCheck` で常に `NG` が出てしまう** | VisionEmulator 側の `[光学異常・欠陥注入]` が ON のまま基準画像を撮ってしまったか、位置ズレ・ノイズ注入が有効になっています。まず異常注入 `なし` で基準画像（良品）を登録してください。 |
| **Q. `Vis_CheckPresence` でテンプレート画像ファイルを毎回指定しないとダメ？** | ファイルパス（`Param2`）を省略しても、直前に `Cam_CaptureRef` で基準フレームを撮像していれば自動的にその画像と比較されます。 |
| **Q. 現場で撮った写真を使ってテストしたい** | 動作モードを **`画像フォルダ HTTP MJPEG 配信（FolderHttpMjpeg）`** に切り替え、現場写真のフォルダを指定すれば、本物のワーク画像にさらに露出変動やぼけを重ねてテストできます。 |
| **Q. ライセンス未配置でも試せる？** | はい、起動から **10 分間** は全機能を試用できます。`VisionAddIn_Inspect.License` をお持ちの場合はそのまま共用できます。 |
