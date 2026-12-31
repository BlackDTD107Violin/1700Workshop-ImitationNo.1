# 存檔與文件收集

規格來源：「存檔與閱讀系統設計規格」v1.0（2026-12-30）與開發人員後續決定。
目前完成 3a（存檔資料、文件收集、設定存檔，2026-12-31 PIE 查證）。主選單與重玩（3b）、`Map_Stage1` 關卡內還原（3c）尚未實作。

## 1. 存檔檔案

| 資料 | 類別／檔名 | 內容 | 重置條件 |
|---|---|---|---|
| 永久檔案 | `BP_READDataSaving` | `AllREADStateMap`（實際收集過的文件）、`ClearedStages`（曾通關的關卡） | 不重置 |
| 周目進度 | `BP_RunDataSaving` | `bInProgress`、`CurrentStage`、`SaveVersion`；關卡內狀態於 3c 加入 | 按「新遊戲」並確認後 |
| 設定 | 類別 `BP_SettingDataSaving_Custom`，檔名 `BP_DataSaving_Custom` | 音量、畫面、操作、語言 | 不重置 |

檔案不存在或損壞時會建立預設內容。`SaveVersion` 與 `BP_GameInstance.RunSaveVersion` 不同時，視為沒有進度，永久檔案不受影響。

## 2. 關卡編號

`Map_Stage<編號>`：`Map_Stage0`（序章）= 0，`Map_Stage1` = 1。`DT_READInfoTable.Chapter` 使用相同編號。畫面上只顯示章節名。

## 3. 文件規則

- 閱讀介面顯示 `Chapter` ≤ 目前關卡，且「預設解鎖」或「曾經收集」的文件。`AvailableREADStateMap` 由此計算，不是收集紀錄。
- 收集數只計 `DT_READInfoTable` 中的 `R` 類，同一編號有多列時算一份。第 1 關共 16 份。
- `BP_R1009` 設計特殊，暫不列入 `DT_READInfoTable`，不計數（開發人員決定，2026-12-31）；仍會完成 `CalculatorManual`。
- `S1005`、`S1008` 取得後永久解鎖，`S9003`～`S9006` 預設解鎖，都不計數。
- `R1011`～`R1013` 自 2026-12-31 起改為預設未解鎖，須在場景中取得。

## 4. `BP_GameInstance` 的函式（分類 SaveData）

| 函式 | 用途 | 接線狀態 |
|---|---|---|
| `LoadRunData`、`SaveRunData` | 讀寫周目進度；重玩中或沒有進行中的周目時不寫入 | 讀取已接在遊戲啟動時 |
| `StartNewRun`、`HasActiveRun` | 開始新周目、判斷能否繼續 | 3b |
| `EnterStage`、`CompleteStage`、`IsStageCleared` | 更新目前關卡、記錄通關 | 3b |
| `GetREADCount(Stage)`、`IsREADCollected(Code)` | 收集數、是否已收錄 | 3b |
| `GetCurrentStageIndex` | 由關卡名稱取得編號 | `BP_READManager` 使用中 |

`bIsReplay` 為 true 時（關卡選擇重玩），文件與通關紀錄照常寫入永久檔案，周目進度不變。

## 5. 測試時重置

關閉 PIE 後，刪除 `Saved/SaveGames` 中對應的 `.sav`。只刪 `BP_READDataSaving.sav` 會清空文件與通關紀錄，不影響設定。
