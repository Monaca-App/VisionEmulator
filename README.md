<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# VisionEmulator - 仮想カメラ・映像生成＆光学異常注入エミュレータ

👉 [← VisionAddIn 統合本体に戻る](https://github.com/Monaca-App/VisionAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Stream](https://img.shields.io/badge/Stream-HTTP%20MJPEG%20%2F%20Folder%20%2F%20Pipe-green.svg)]()
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-6--Window%20GUI%20%2F%20CLI-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Active%20(v0.9.7)-brightgreen.svg)]()

## 📖 概要

**VisionEmulator** は、実機カメラ・リング照明・検査治具・不良ワーク（欠品・極性反転・異物付着・LED 異常消灯・7 セグ異常値・掠れ印字等）が手元にない開発デスクや CI サーバ上で、PC 1 台で **ドライバ不要のマルチ出力仮想カメラ配信（HTTP MJPEG / 静止画 API / ウォッチフォルダ / Named Pipe）** 、 **5 種類の合成テストワーク映像リアルタイム生成** 、 **6 大光学異常・擬似欠陥の動的注入** 、 **外部トリガ連動の良品／不良品シナリオ送出** 、および **正解ラベル（Ground Truth）付き 2×2 混同行列ベンチマーク＆自動回帰テストパック生成** を実現する独立型の **仮想カメラ・外観検査デバッグエミュレータ** です。

Excel 外観検査アドイン **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** や `Vision.exe` の実機レス開発・しきい値チューニングはもちろん、Python（`cv2.VideoCapture` / `requests`）・C#/.NET・Web ブラウザ・LabVIEW・外部画像検査ソフトなど、 **あらゆる画像処理クライアントの対向検証・夜間回帰テスト基盤** として単体で活用できます。

> [!NOTE]
> **詳細マニュアルのご案内**  
> 本ツールは全 7 配信／評価モード・全 6 画面 GUI・フル機能 CLI に対応しています。詳細操作・合成ワーク生成・光学異常注入・混同行列ベンチマーク・CLI 実行手順については **[VisionEmulator 操作説明書](./Manual/VisionEmulator操作説明書.Md)** 、内部仕様の詳細は **VisionEmulator設計仕様書.Md** をご参照ください。

> [!IMPORTANT]
> ### 💡 本製品最大の設計思想・特長
> **「実機カメラ・不良ワーク不要の机上外観検査デバッグ ＆ 正解ラベル付き見逃し率 0% 検証ゲート」**
>
> * **管理者権限・仮想カメラドライバ一切不要**: OS カーネルドライバを入れずに HTTP MJPEG（`/mjpeg`）・静止画 API（`/snapshot.png`）・外部トリガ API（`/api/trigger`）・ウォッチフォルダ・Named Pipe で配信できるため、セキュリティ制限の厳しい社内 PC でも即座に利用できます。
> * **1 画面詰め込みを排した単機能 6 画面マルチウィンドウ設計**: メインダッシュボード・ビフォー／アフター映像比較モニター・手動トリガ＆ライブスライダー操作・チャネル設定・混同行列ベンチマーク・自動回帰パック生成を用途別に独立分離。GDI+ `Bitmap` 即時解放により 1,000 フレーム超の連続配信でもメモリリークゼロを保証します。
> * **無駄のない 2 段階ライセンス ＆ `VisionAddIn` ライセンス完全共用**: 本体ライセンス（`VisionEmulator.License`）のみで全 7 配信モード・5 種合成ワーク・6 大光学異常注入・シナリオ制御・自動回帰パック生成が利用でき、さらに既存の **`VisionAddIn_*.License`（全 7 種）を配置するだけで追加費用なしに該当機能のリアルタイム判定重畳と混同行列ベンチマークが自動解放** されます（未認証時は 10 分間の期間限定版として全機能を試用可能）。

```mermaid
flowchart LR
    subgraph Sources ["入力フレームソース"]
        Syn["5種合成ワークジェネレータ ／ LED / 7Seg / Barcode / PCB / 銘板OCR"]
        Files["実機採取画像フォルダ / 実機UVCカメラ中継"]
    end

    subgraph EmuCore ["Monaca VisionEmulator 映像生成・異常注入基盤"]
        Scn["シナリオ＆トリガ制御 ／ 良品・不良品ステップ ＋ 正解ラベル付与"]
        Fault["6大光学異常・擬似欠陥注入 ／ 露出・ぼけ・ズレ・ノイズ・欠品マスク・瞬断"]
        Out["ドライバ不要マルチ出力 ／ HTTP MJPEG / Snapshot / Folder / Named Pipe"]
        Bmk["精度ベンチマーク評価 ／ 混同行列 TP・FP・TN・FN ＆ 見逃し率レポート"]
    end

    subgraph Clients ["対向クライアント ＆ Vision 拡張 (全7種)"]
        ExtVis["VisionAddIn (Excel VSTO) / Vision.exe ／ Python OpenCV / ブラウザ / 外部検査ソフト"]
        Addons["VisionAnalysis.*.dll 全7種 ／ Barcode / Color / Inspect / 7Seg / Ocr / Measure / AI"]
    end

    Syn --> Scn
    Files --> Scn
    Scn --> Fault
    Fault --> Out
    Out <-->|HTTP / File / Pipe| ExtVis
    Fault -.-> Bmk
    Bmk <-->|動的ロード・評価| Addons
```

---

## ✨ 主な機能・特徴

### 1. あらゆる検査クライアントへつながる全 7 種類の仮想カメラ配信モード
* **HTTP MJPEG ＆ 静止画 API（`SyntheticHttpMjpeg` / `FolderHttpMjpeg`）**: `http://127.0.0.1:<port>/mjpeg` および `/snapshot.png` でリアルタイム映像を配信。`VisionAddIn`・OpenCV（`cv2.VideoCapture`）・Web ブラウザから標準 URL 指定だけで即座に接続できます（既定ループバック限定バインドで外部公開を防止）。
* **ウォッチフォルダ ＆ Named Pipe（`SyntheticWatchFolder` / `NamedPipeFrameBridge`）**: 指定フォルダへの原子的リネーム書出（`Cam_Open("FILE:<dir>")` ゼロ設定連携）や、ポート競合を回避した Windows 標準 Named Pipe フレーム配信に対応します。
* **実機カメラ異常重畳 ＆ トリガ同期（`CameraFaultProxy` / `TriggerStepSequence`）**: 実機 UVC カメラ映像へのリアルタイム光学異常重畳や、`POST /api/trigger` に同期した 1 ワーク 1 撮像のステップ進行を再現できます。

### 2. 画像ファイル不要の 5 種合成テストワークジェネレータ
* **LED インジケータパネル（`LedIndicatorPanel`）**: 1〜8 個の LED について赤・緑・青・黄・白・消灯および指定周期（ms）での点滅・デューティ比をリアルタイム合成。
* **7 セグメント計器（`SevenSegMeter`）**: 固定値・連番・サイン波・ランダム数値、桁数（1〜6 桁）、小数点位置、極性（`LIGHT_ON_DARK` / `DARK_ON_LIGHT`）を自在に描画。
* **バーコード／QR ラベル（`BarcodeLabelWork`）**: 連番マクロ（`LOT2026-$SEQ:0000$`）による動的コード生成・回転・サイズ変更。
* **部品実装基板（`PcbComponentBoard`）**: 基準基板上の部品実装有無（欠品模擬）・極性マーク反転・コネクタ嵌合ズレ量（px）を制御。
* **液晶・銘板印字（`NameplateOcrTarget`）**: 品番・ロット・製造日のテキスト描画、コントラスト・文字掠れ率（%）を調整。

### 3. 検査アルゴリズムの限界を見極める 6 大光学異常・擬似欠陥注入
* **露出・照度変動（`ExposureShift`）**: 工場の西日や照明劣化を模擬する輝度オフセット（-80〜+80）・ホワイトバランスズレ。
* **フォーカスぼけ（`GaussianBlur`）**: レンズ焦点ズレやワーク搬送ブレを模擬する平滑化・モーションブラー。
* **位置ズレ・回転（`GeometricShift`）**: コンベア停止位置バラつきを模擬する X/Y 平行移動（±px）・回転（±deg）・拡大縮小。
* **センサーノイズ・ハレーション（`SensorNoiseGlare`）**: 高ゲインノイズや金属ワークの局所白飛び反射を重畳。
* **擬似欠陥オーバーレイ（`SyntheticDefectOverlay`）**: 指定 ROI 内へ欠品マスク・異物スポット・傷ライン・LED 消灯を動的描画し、正解ラベルを自動で `NG` へ切替。
* **フレームドロップ・切断（`FrameDropDisconnect`）**: 応答遅延・黒フレーム・HTTP 503 / Pipe 強制切断によるカメラ瞬断耐性検証。
* **発生方式の柔軟な切替（毎回 / 周期 N 回に 1 回 / ランダム確率 %）**: HTTP `/snapshot.png` 要求ごとに異常注入を評価し、「毎回 100%」「3 回に 1 回だけ NG」「ランダム 33% で異常」といった現場再現テストを即座に構成できます（異常パターン・発生方式プルダウンとも日英多言語対応）。

### 4. 正解ラベル付き混同行列ベンチマーク ＆ 自動回帰テストパック生成
* 導入済みの `VisionAnalysis.*.dll`（全 7 拡張）を動的ロードし、正解ラベル付きデータセット全件を一括評価して **TP（正検出）・TN（正良品）・FN（不良見逃し）・FP（良品過検出）・見逃し率・平均／P95 処理時間** を算出・CSV / HTML レポート出力します。
* 現場ラインで蓄積した撮像画像フォルダと `VisionAddIn` 判定ログ CSV から、相対パス＋正解ラベル付きの回帰テスト定義（`*.vemu.xml`）を自動生成し、CLI の `benchmark --max-escape-rate 0.0` で夜間 CI 回帰ゲートへそのまま組み込めます。

---

## 🔀 全 7 種類の仮想カメラ動作モード詳細

| モード識別子 | モード名称 | 入力ソース | 出力インタフェース | 主な用途・動作イメージ |
| :--- | :--- | :--- | :--- | :--- |
| `SyntheticHttpMjpeg` | **合成ワーク HTTP 配信** | 5 種合成ジェネレータ | HTTP `/mjpeg` ＋ `/snapshot.png` | カメラ・画像不要で `VisionAddIn` や OpenCV へリアルタイムライブ配信。 |
| `FolderHttpMjpeg` | **画像フォルダ HTTP 再生** | ローカル静止画フォルダ | HTTP `/mjpeg` ＋ `/snapshot.png` | 現場で採取した実機画像群を仮想 IP カメラとして循環再生・異常注入。 |
| `SyntheticWatchFolder` | **ウォッチフォルダ出力** | 合成ワーク / 画像フォルダ | 指定フォルダへ最新 PNG 原子的書出 | `VisionAddIn` の `Cam_Open("FILE:<dir>")` とゼロ設定でシームレス連携。 |
| `NamedPipeFrameBridge` | **Named Pipe 配信** | 合成ワーク / 画像フォルダ | `\\.\pipe\MonacaVisionEmu_*` | ポート競合やファイアウォール制約を受けない高速ローカル IPC 配信。 |
| `CameraFaultProxy` | **実機カメラ異常中継** | 実機 UVC / RTSP 入力 | HTTP / Folder / Named Pipe | 実機カメラ映像へ露出変動・ぼけ・擬似欠陥をリアルタイム重畳中継。 |
| `TriggerStepSequence` | **トリガステップ同期** | 合成 / 画像（シナリオ駆動） | HTTP `POST /api/trigger` 同期更新 | Excel 1 ステップ実行に連動して良品／不良品を厳密に 1 枚ずつ送出。 |
| `OfflineBenchmarkRunner` | **オフライン一括ベンチマーク** | 正解ラベル付き回帰パック | `VisionAnalysis.*` 直接評価 | 配信なしで数百〜数千枚の混同行列・見逃し率を高速自動評価。 |

---

## 🔌 評価連携可能な Vision 拡張（全 7 種）と 2 段階ライセンス相互共用

各機能に対応する **[VisionAddIn エクステンション](https://github.com/Monaca-App/VisionAddIn)** のライセンスファイルが有効な環境（または 10 分間の期間限定版動作中）では、比較モニター上へのリアルタイム判定オーバーレイ・混同行列ベンチマーク・機能別専用タブが自動解放されます。

| グループ | 対象 Vision アドオン | 評価対象コマンド | 共用可能な拡張ライセンス |
| :---: | :--- | :--- | :--- |
| **Read** | **[VisionAddIn_Barcode](https://github.com/Monaca-App/VisionAddIn_Barcode)** | `Vis_ReadBarcode` | `VisionAddIn_Barcode.License` |
| **Read** | **[VisionAddIn_7Seg](https://github.com/Monaca-App/VisionAddIn_7Seg)** | `Vis_Read7Seg` | `VisionAddIn_7Seg.License` |
| **Read** | **[VisionAddIn_Ocr](https://github.com/Monaca-App/VisionAddIn_Ocr)** | `Vis_Ocr` | `VisionAddIn_Ocr.License` |
| **Inspect** | **[VisionAddIn_Color](https://github.com/Monaca-App/VisionAddIn_Color)** | `Vis_CheckColor` | `VisionAddIn_Color.License` |
| **Inspect** | **[VisionAddIn_Inspect](https://github.com/Monaca-App/VisionAddIn_Inspect)** | `Vis_CheckPresence` / `Vis_DiffCheck` | `VisionAddIn_Inspect.License` |
| **Inspect** | **[VisionAddIn_Measure](https://github.com/Monaca-App/VisionAddIn_Measure)** | `Vis_MeasureDim` | `VisionAddIn_Measure.License` |
| **AI** | **[VisionAddIn_AI](https://github.com/Monaca-App/VisionAddIn_AI)** | `Vis_OnnxInfer` | `VisionAddIn_AI.License` |

---

## 🖥️ 6 画面分割 GUI の構成と操作方法

> [!TIP]
> **📘 全 6 画面の詳細操作マニュアル**  
> 各ウィンドウのボタン操作・合成ワーク詳細・光学異常注入・混同行列レポートの見方については、 **[VisionEmulator 操作説明書](./Manual/VisionEmulator操作説明書.Md)** をご覧ください。

### 画面 ① メイン画面（`VisionEmulatorMainForm`）

**目的**：登録済みの仮想カメラチャネルの一覧管理・一括配信制御・各独立ツール画面の起動を行うダッシュボードです。

![VisionEmulator メイン画面イメージ](./Manual/images/vision_emulator_main_gui.svg)

| 操作項目（ツールバーは 32×32 機能別専用アイコン＋ツールポップアップ） | 配置場所 | 機能説明 |
| :--- | :---: | :--- |
| **追加 / 編集 / 削除** | 上部ツールバー左 | 新規の仮想カメラチャネルを作成、選択中チャネルの設定編集ダイアログを開く、または確認後に削除します。 |
| **全配信 / 全停止** | 上部ツールバー中央左 | 「有効」チェックが ON の全仮想カメラチャネルを一括で配信開始・一括停止します。 |
| **映像比較モニター** | 上部ツールバー中央 | 独立モードレスのビフォー／アフター映像比較モニター画面（画面 ③）を開き前面表示します。 |
| **手動トリガ操作** | 上部ツールバー中央右 | 独立モードレスの手動トリガ・ライブワーク操作パネル画面（画面 ④）を開きます。 |
| **精度ベンチマーク** | 上部ツールバー右 | 独立モードレスの検査精度ベンチマーク・混同行列評価画面（画面 ⑤）を開きます。 |
| **自動回帰パック** | 上部ツールバー右端 | 実機画像・判定ログからの自動回帰テストセット生成画面（画面 ⑥）を開きます。 |
| **`有効` チェックボックス / 行ダブルクリック** | 仮想カメラ一覧グリッド | チェックで一括配信対象を切替、任意の行をダブルクリックして設定画面を開きます。 |
| **`設定(S)` ➔ `設定(S)...` / `設定エラー履歴(H)...`** | 上部メニューバー | シリーズ共通設定ダイアログ（UI 言語の日本語／English 切替・共通環境設定）およびエラー履歴ダイアログを表示します。 |

### 画面 ② 仮想カメラチャネル詳細設定（`VisionChannelConfigDialog`）

**目的**：入力フレームソース（合成ワーク／画像フォルダ／実機カメラ）、出力インタフェース（HTTP MJPEG／フォルダ／Named Pipe）、および光学異常・シナリオ条件を設定する画面です。

![仮想カメラチャネル詳細設定画面イメージ](./Manual/images/vision_emulator_channel_dialog.svg)

| 操作項目 | 配置場所 | 機能説明 |
| :--- | :---: | :--- |
| **`動作モード ▾`** | 上部共通ヘッダ | 全 7 動作モード（HTTP MJPEG / ウォッチフォルダ / Named Pipe / 実機中継 / トリガ同期 / オフラインベンチマーク）を切り替えます。 |
| **基本 4 タブ ＋ `[機能別] 評価` タブ** | 上部タブバー | `入力・出力ストリーム` / `合成プリセット・ワーク生成` / `光学異常・欠陥注入` / `シナリオ・トリガ` およびライセンス有効な機能別タブを切り替えます。 |
| **入力種別 / 解像度 / FPS / 背景パターン** | 左：入力フレームソース | 合成ワーク種別・画像フォルダ・解像度（例 `1280x720`）・フレームレート・タイムスタンプ重畳を設定します。 |
| **出力方式 / バインド / ポート / JPEG 品質** | 右：仮想カメラ出力 | 出力プロトコル・ループバックバインド（既定 `127.0.0.1`）・ポート番号・圧縮品質を設定します。 |
| **異常パターン・発生方式（毎回 / 周期 / ランダム）** | 光学異常タブ | 7 種異常パターン（多言語表示）と発生方式（毎回 100% / 周期 N 回に 1 回 / ランダム確率 %）・露出・位置ズレ量を設定します。 |
| **`保存 (OK)` / `キャンセル`** | 画面右下フッタ | 変更内容を確定保存して閉じるか、元設定を保持したまま破棄して閉じます。 |

### 画面 ③ リアルタイム映像・異常注入比較モニター（`VisionStreamMonitorForm`）

**目的**：異常注入前の元フレームと異常注入・ROI 判定重畳後の配信フレームを左右並列でリアルタイム比較し、期待ラベルとの一致・不一致を監視する画面です。

![リアルタイム映像・異常注入比較モニター画面イメージ](./Manual/images/vision_emulator_stream_monitor.svg)

| 操作項目 | 配置場所 | 機能説明 |
| :--- | :---: | :--- |
| **`チャネル ▾` / `ズーム ▾`** | 上部ツールバー左 | プレビュー表示および履歴追跡する仮想カメラチャネルと表示倍率（フィット / 100% / 200%）を切り替えます。 |
| **`✓ ROI枠表示` / `✓ 判定重畳 ON`** | 上部ツールバー中央左 | 配信フレーム（右プレビュー）上への ROI 矩形枠および `VisionAnalysis.*` 判定結果オーバーレイ表示を ON/OFF します。 |
| **`⏸ 一時停止`** | 上部ツールバー右 | ライブプレビューの更新を一時停止し、異常注入前（左）と注入後（右）のフレームを静止画として精査します。 |
| **`📷 PNG保存`** | 上部ツールバー右端 | 現在表示中の配信フレーム（アノテーション付き）を PNG 画像ファイルとして保存します。 |
| **フレーム履歴行クリック** | 下部 7 列グリッド | 選択フレームの期待ラベル・実測判定（TP/TN/FP/FN）・注入異常詳細を確認します。 |

### 画面 ④ 手動トリガ・ライブワーク操作パネル（`VisionManualTriggerForm`）

**目的**：配信を止めずに 1 ステップずつの手動トリガ送出や、露出・ぼけ・位置ズレ・LED 色・7 セグ数値・`F1`〜`F8` ワーク状態のライブ変更を行って検査境界を確認する画面です。

![手動トリガ・ライブワーク操作パネル画面イメージ](./Manual/images/vision_emulator_manual_trigger.svg)

| 操作項目 | 配置場所 | 機能説明 |
| :--- | :---: | :--- |
| **`⚡ 次フレーム送出 (Space)`** | 上部トリガバー左 | シナリオを厳密に 1 ステップ進めて次フレームを送出します（`Space` キー対応）。 |
| **`⏮ シナリオ先頭へ`** | 上部トリガバー中央左 | 実行中のシナリオおよび連番カウンタを先頭ステップへリセットします。 |
| **`✓ 即座に良品化` / `✕ 即座にNG注入`** | 上部トリガバー中央 | 進行中シナリオを一時上書きし、即座に正常良品フレームまたは不良 NG フレームを送出します。 |
| **ライブ光学異常スライダー（全 6 種）** | 左ペイン | 配信を止めずに露出オフセット・X 位置ズレ・Y 位置ズレ・ガウスぼけ・回転角・ノイズ強度の 6 スライダーをリアルタイム調整します（`↺ すべて標準値へ戻す` 付き）。 |
| **合成ワーク状態変更ボタン / 入力欄** | 右ペイン | LED 色 5 種（`GREEN` / `RED` / `YELLOW` / `BLUE` / `OFF`）、7 セグ数値（`＋0.10 加算`）、QR 文字列（`連番 +1`）、および欠品チェック（`部品欠品` チェックボックス）を即時変更します。 |
| **`F1` 〜 `F8` クイックワークスロット** | 下部スロットバー | `F1: 良品標準` / `F2: LED 消灯` / `F3: 露出 +50` / `F4: 部品欠品` / `F5: 反射ノイズ` ほか全 8 パターンをワンキーで切り替えます。 |

### 画面 ⑤ 検査精度ベンチマーク・混同行列評価（`VisionBenchmarkForm`）

**目的**：正解ラベル付き回帰パック全件を `VisionAnalysis.*` で一括評価し、2×2 混同行列（TP/FP/TN/FN）・不良見逃し率・処理時間統計を定量レポート化する画面です。

![検査精度ベンチマーク・混同行列評価画面イメージ](./Manual/images/vision_emulator_benchmark.svg)

| 操作項目 | 配置場所 | 機能説明 |
| :--- | :---: | :--- |
| **`評価対象パック` / `拡張アドオン ▾`** | 上部コントロールバー左 | 評価する回帰パック（`*.vemu.xml`）と評価対象の `VisionAnalysis.*` アドオンを選択します。 |
| **`▶ 一括評価実行`** | 上部コントロールバー中央 | パック内全フレームを一括評価し、KPI カード・2×2 混同行列（TP/FP/TN/FN）・不一致一覧を更新します。 |
| **`📄 CSV/HTMLレポート出力`** | 上部コントロールバー右端 | 混同行列・見逃し率・処理時間統計・不一致フレーム詳細を CSV または HTML レポートとして出力します。 |
| **不一致フレーム項目クリック** | 右ペイン一覧 | 過検出（FP）や見逃し（FN）が発生した該当フレームと原因（白飛び・位置ズレ等）を特定します。 |

### 画面 ⑥ 自動回帰テストセット生成（`AutoRegressionPackForm`）

**目的**：本番ラインで採取した画像フォルダと `VisionAddIn` 判定ログ CSV を自動紐付けし、相対パス＋正解ラベル付きの回帰テストパック（`*.vemu.xml`）を 1 クリック生成する画面です。

![自動回帰テストセット生成画面イメージ](./Manual/images/vision_emulator_regression_pack.svg)

| 操作項目 | 配置場所 | 機能説明 |
| :--- | :---: | :--- |
| **`📂 フォルダ選択` / `📂 CSV選択`** | Step 1 バー左 | 本番ラインで採取した画像アーカイブフォルダと `VisionAddIn` 判定ログ CSV を指定します。 |
| **`✨ 自動紐付け・解析`** | Step 1 バー右端 | 画像ファイルと判定ログを自動照合し、相対パス・ROI・期待ラベル（Ground Truth）の一覧を生成します。 |
| **`含める` チェックボックス（`☑`）** | Step 2 グリッド | 回帰テストパックへ収録する良品・不良品画像を個別に取捨選択します。 |
| **`💾 *.vemu.xml へ保存` / `▶ 回帰チャネル即時登録`** | 画面右下フッタ | 相対パス形式の回帰パックファイルへ保存するか、メイン画面へ回帰チャネルとして即時登録します。 |

---

## ⌨️ コマンドライン（CLI）モードの使い方

| サブコマンド | 役割・動作内容 | 実行例 |
| :--- | :--- | :--- |
| `list` | 登録済み仮想カメラチャネルおよび導入済み `VisionAnalysis.*` 一覧を表示 | `VisionEmulator.exe list` |
| `add` | 仮想カメラチャネル定義を追加・保存 | `VisionEmulator.exe add --name LedCam --mode SyntheticHttpMjpeg --preset LedIndicatorPanel --port 18080` |
| `generate` | 指定プリセット・異常注入条件の合成テスト画像を生成 | `VisionEmulator.exe generate --preset SevenSegMeter --value 12.34 --out test_7seg.png` |
| `benchmark` | 回帰パックを一括評価し混同行列を出力（許容見逃し率超過時は終了コード `1`） | `VisionEmulator.exe benchmark --pack regression.vemu.xml --addon color --max-escape-rate 0.0` |
| `import` / `export` | 回帰パック・チャネル構成定義ファイル（`*.vemu.xml`）の入出力 | `VisionEmulator.exe import --file line1.vemu.xml` |
| `run` | 指定構成で全有効仮想カメラをヘッドレス配信稼働 | `VisionEmulator.exe run --config line1.vemu.xml --timeout-ms 60000` |
| `test` | 合成生成・異常注入・HTTP MJPEG 折り返し・1,000 枚 GDI 解放確認の内蔵 E2E 診断 | `VisionEmulator.exe test` |

### CLI 実行例（PowerShell / コマンドプロンプト）

```powershell
# 1. LED インジケータ合成ワークを HTTP MJPEG (ポート 18080) で配信するチャネルを追加
VisionEmulator.exe add --name LedCam --mode SyntheticHttpMjpeg --preset LedIndicatorPanel --port 18080

# 2. 7セグメント計器 (12.34) の合成テスト画像を 1 枚生成
VisionEmulator.exe generate --preset SevenSegMeter --value 12.34 --out test_7seg_1234.png

# 3. 回帰パック 500 枚を一括ベンチマーク（不良見逃し率 0.0% 超で終了コード 1 を返し CI ブロック）
VisionEmulator.exe benchmark --pack line1_regression_500.vemu.xml --addon color --max-escape-rate 0.0

# 4. 自己診断テスト（GDI 1,000 フレームリーク検証含む）を実行し、60 秒間ヘッドレス配信
VisionEmulator.exe test
VisionEmulator.exe run --config line1_regression_500.vemu.xml --timeout-ms 60000
```

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11（64bit / 32bit） |
| **ランタイム** | .NET Framework 4.8（Windows 10 / 11 標準搭載） |
| **必要権限** | **標準ユーザー権限で動作**（管理者権限不要、仮想カメラカーネルドライバ導入・OS 再起動不要） |
| **対向接続可能ソフト** | ・ **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)**（Excel 32bit / 64bit 全 7 機能拡張対応）・ **Vision.exe** ・ **[TermAddIn](https://github.com/Monaca-App/TermAddIn)**<br>・Python（`cv2.VideoCapture` / `requests`）、C# / .NET、Web ブラウザ（Edge / Chrome）、LabVIEW、外部画像検査ソフト |
| **ディスプレイ** | 推奨解像度：**Full HD (1920 × 1080) 以上**（Per-Monitor v2 高 DPI スケーリング完全対応） |

---

## 🚀 セットアップ・起動手順

<a href="https://github.com/Monaca-App/VisionEmulator/raw/main/Setup/VisionEmulator_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`VisionEmulator_Setup.zip`](https://github.com/Monaca-App/VisionEmulator/raw/main/Setup/VisionEmulator_Setup.zip)）が直接ダウンロードされます。展開後、`VisionEmulator\setup.exe`（または `VisionEmulator.Setup.msi`）を実行してください。

### インストール・起動ステップ
1. 配布アーカイブ **[`VisionEmulator_Setup.zip`](https://github.com/Monaca-App/VisionEmulator/raw/main/Setup/VisionEmulator_Setup.zip)** を展開し、 **`VisionEmulator/`** フォルダ内の **`setup.exe`** （または **`VisionEmulator.Setup.msi`** ）を実行します。
   * ※ インストール時は管理者権限（UAC 承認）が必要です（仮想カメラドライバの導入や OS 再起動は一切行われません）。
   * ※ 既定のインストール先は `C:\Program Files (x86)\Monaca_App_Store\Monaca VisionEmulator\` です。
2. 10 分間の試用制限を解除して継続利用する場合は、`VisionEmulator.License`（および精度ベンチマーク連携時は対応する `VisionAddIn_<Feature>.License`）をライセンスフォルダ（推奨：`%USERPROFILE%\Desktop\Monaca\License\`）へ配置します。
3. スタートメニューまたはインストールフォルダ内の **`VisionEmulator.exe`** を起動します（通常運用は標準ユーザー権限で動作します）。

### ⚠️ インストール・初回起動時にセキュリティ確認が表示される場合
* **Microsoft Defender SmartScreen（「Windows によって PC が保護されました」）が表示された場合**:
  画面内の **「詳細情報」** をクリックし、右下に表示される **「実行」** ボタンを押して起動してください。
* **ダウンロードしたファイルがブロックされている場合**:
  実行前にファイル（`setup.exe` / `VisionEmulator.Setup.msi` / ZIP 等）を右クリックして **「プロパティ」** を開き、「全般」タブ下部の **「許可する」**（または「ブロックの解除」）にチェックを入れて **「OK」** を押してから実行してください。

### アンインストール手順
* 稼働中の `VisionEmulator.exe` を終了した上で、Windows の「設定」>「アプリ」>「インストールされているアプリ」から **`Monaca VisionEmulator`** を選択してアンインストールしてください。

---

## 🔰 クイックスタート（カメラなしで LED・外観検査を試す 4 ステップ）

### ステップ 1：仮想カメラチャネルを作成して配信を開始する
1. **`VisionEmulator.exe`** を起動し、上部ツールバーの **[＋ 追加]** をクリックします。
2. 動作モード `SyntheticHttpMjpeg`（プリセット：`LedIndicatorPanel`、解像度：`1280x720`、ポート：`18080`）を設定して保存し、**[▶ 全配信]** ボタンを押します。

### ステップ 2：`VisionAddIn` や OpenCV から仮想カメラへ接続する
1. **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** から `Cam_Open("HTTP:http://127.0.0.1:18080/snapshot.png")`（または `SyntheticWatchFolder` 時は `Cam_Open("FILE:<出力先>")`）を実行し、`Vis_CheckColor` で LED 判定を実行します。
2. Python（OpenCV）から `cv2.VideoCapture("http://127.0.0.1:18080/mjpeg")` でもそのままリアルタイム映像を取得できます。

### ステップ 3：手動トリガ ＆ ライブスライダーで境界条件を検証する
1. **[🎥 映像比較モニター]** と **[🎛 手動トリガ操作]** を並べて開きます。
2. `F1`（良品 GREEN）と `F2`（LED 消灯 NG）をワンキー切替し、さらに露出スライダーを `-50` 〜 `+70` へ動かして、西日や照明変動で誤判定が発生する境界値を確認します。

### ステップ 4：混同行列ベンチマークで見逃し率 0% を確認する
1. **[📈 精度ベンチマーク]** を開き、正解ラベル付き回帰パック（`*.vemu.xml`）に対して **[▶ 一括評価実行]** を押します。
2. 2×2 混同行列で不良見逃し率（Escape Rate）が `0.00%` であることを確認し、不一致フレーム（過検出など）があれば原因を確認してレポートを保存します。

---

## ⚙️ 設定ファイル・プロファイル管理

* **チャネル自動永続化・回帰パック定義**: `%LOCALAPPDATA%\Monaca\VisionEmulator\channels.vemu.xml`（個別回帰パックは任意の `*.vemu.xml` へ保存・読込可能）
  * 仮想カメラチャネル一覧・合成ワークパラメータ・光学異常注入ルール・シナリオ（正解ラベル付き）が XML 形式で自動保存されます（すべての外部画像パスは相対パス管理・XXE 防止 `DtdProcessing.Prohibit` 準拠）。
* **共通設定ファイル**: `%USERPROFILE%\Desktop\Monaca\Setting.xml`（`<Table_Collection Table="VisionEmulator" Comment="--">`）
  * 全 6 フォーム（`VisionEmulatorMainForm`, `VisionChannelConfigDialog`, `VisionStreamMonitorForm`, `VisionManualTriggerForm`, `VisionBenchmarkForm`, `AutoRegressionPackForm`）のウィンドウ位置・サイズ・DPI 配置のみ自動保存されます。

---

## 💳 ライセンス・購入プラン（VisionEmulator）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時でも、起動から **10 分間の期間限定版** として全機能を動作確認できます。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

### 1. 本体ライセンス（`VisionEmulator.License`）料金プラン

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥98,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_emulator) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥8,800** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_emulator) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥3,000** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_emulator) |

### 2. 機能別 Vision 拡張ライセンス（`VisionAddIn` と完全共用）

以下の全 7 種の画像検査・読取・AI 評価連携は、 **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** 用の各エクステンションライセンスを **追加購入なしでそのまま共用** できます。

| 対象機能（エクステンション） | 対応ライセンスファイル | 価格プラン（一括 / 月額 / 週額・税別） | お申込み |
| :--- | :--- | :---: | :---: |
| **[VisionAddIn_Color](https://github.com/Monaca-App/VisionAddIn_Color)** | `VisionAddIn_Color.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_color) |
| **[VisionAddIn_Inspect](https://github.com/Monaca-App/VisionAddIn_Inspect)** | `VisionAddIn_Inspect.License` | **¥98,000** / ¥8,800 / ¥3,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_inspect) |
| **[VisionAddIn_Measure](https://github.com/Monaca-App/VisionAddIn_Measure)** | `VisionAddIn_Measure.License` | **¥98,000** / ¥8,800 / ¥3,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_measure) |
| **[VisionAddIn_Barcode](https://github.com/Monaca-App/VisionAddIn_Barcode)** | `VisionAddIn_Barcode.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_barcode) |
| **[VisionAddIn_7Seg](https://github.com/Monaca-App/VisionAddIn_7Seg)** | `VisionAddIn_7Seg.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_7seg) |
| **[VisionAddIn_Ocr](https://github.com/Monaca-App/VisionAddIn_Ocr)** | `VisionAddIn_Ocr.License` | **¥98,000** / ¥8,800 / ¥3,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_ocr) |
| **[VisionAddIn_AI](https://github.com/Monaca-App/VisionAddIn_AI)** | `VisionAddIn_AI.License` | **¥196,000** / ¥17,600 / ¥6,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_ai) |

### 📋 ご購入・ライセンス発行の流れ
1. **メールアドレス確認**: お申込みリンクから、ライセンスファイルを受信するメールアドレスを入力して送信します。
2. **決済案内メールの受信**: 送信用メールアドレス **「sales@monaca-app-store.com」** より決済リンクのご案内メールが即時届きます。
3. **Stripe 決済**: ご希望プランのボタンをクリックし、カード情報とともにご利用 PC の **「PC名」** および **「ユーザー名」** を入力して決済を完了します。
4. **ライセンス自動配信・配置**: 届いた暗号署名入りライセンスファイル（`VisionEmulator.License` 等）を `%USERPROFILE%\Desktop\Monaca\License\` へ配置して起動すると制限が解除されます。

* ※ サブスクリプションプランは自動更新しません。更新時は再度申し込んでください。

> [!IMPORTANT]
> **2 段階ライセンス（本体は `user_name` のみ照合・PC 間移動可 ／ 機能別拡張は `pc_name`＋`user_name` 双方照合）**  
> 本ツールは **第 1 段階：本体ライセンス（`VisionEmulator.License`）** と **第 2 段階：機能別拡張ライセンス（`VisionAddIn_<Feature>.License` 全 7 種）** の 2 段階ライセンスを採用します。第 1 段階の本体ライセンスのみ「ログインユーザー名（`user_name`）」だけで照合し `pc_name` による端末ロックを行わないため同一ユーザーでの PC 間移動が可能です。一方、第 2 段階の機能別拡張ライセンス（`VisionAddIn_<Feature>.License`）は `VisionAddIn` と同一の **`pc_name` ＋ `user_name` 双方照合** となります（未認証・期限切れ時は **10 分間の期間限定版** として試用可能）。

### 🔍 `PC_Name` および `User_Name` の確認方法
ライセンス発行時に必要となる `PC_Name` と `User_Name` は、コマンドプロンプトまたは PowerShell で以下を実行して確認できます。

```cmd
whoami
```

* **`\` の手前** ➔ **`PC_Name`**（例：`DESKTOP-ABC1234`）
* **`\` の後ろ** ➔ **`User_Name`**（例：`taro`）

### 🔑 ライセンスファイルの配置先（探索優先順位）
発行された `VisionEmulator.License`（および精度ベンチマーク連携用の `VisionAddIn_<Feature>.License`）は、以下のいずれかへ配置するだけで自動認識されます（推奨：`%USERPROFILE%\Desktop\Monaca\License\`）。

1. カレントディレクトリ
2. デスクトップ `Monaca\License\`（または `Monaca\` 直下）
3. `Setting.xml` 配置ディレクトリ
4. `VisionEmulator.exe` 実行ディレクトリ

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **連携製品・姉妹ツール**: [VisionAddIn](https://github.com/Monaca-App/VisionAddIn) ／ [TermAddIn](https://github.com/Monaca-App/TermAddIn) ／ [SeqAnalyzer](https://github.com/Monaca-App/SeqAnalyzer)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: 不具合報告や機能要望は、GitHub の Issue までお気軽にお寄せください。
