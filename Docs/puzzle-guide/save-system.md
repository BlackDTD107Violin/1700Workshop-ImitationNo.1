# 存檔與文件收集

規格來源：「存檔與閱讀系統設計規格」v1.0（2026-12-30）與開發人員後續決定。
目前完成 3a（存檔資料、文件收集、設定存檔）與 3b（主選單、關卡選擇、重玩），2026-12-31 PIE 查證。`Map_Stage1` 關卡內還原（3c）尚未實作，因此「繼續遊戲」目前從該關開頭開始。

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

| 函式 | 用途 | 呼叫處 |
|---|---|---|
| `LoadRunData`、`SaveRunData` | 讀寫周目進度；重玩中或沒有進行中的周目時不寫入 | 遊戲啟動、其他存檔函式 |
| `StartNewRun` | 開始新周目，立即覆蓋舊進度 | `WBP_MainMenu.PrepareNewGame` |
| `HasActiveRun`、`CanContinue` | 有進行中的周目；且目前關卡的地圖已在 `StageLevels` 中 | `WBP_MainMenu` |
| `CompleteStage(Stage)` | 記錄通關，主線同時移到下一關（內部呼叫 `EnterStage`） | `BP_CoreHUDStage0`、`BP_StageManager` 的 `MarkStageCleared` |
| `HasClearedStage`、`IsStageCleared` | 是否有通關紀錄 | `WBP_MainMenu` |
| `GetREADCount(Stage)`、`IsREADCollected(Code)` | 收集數、是否已收錄 | `WBP_MainMenu`、`WBP_Inspector.UpdateREADCheck` |
| `GetStageLevel`、`GetLevelAfterClear`、`OpenStageLevel` | 取得並開啟關卡地圖 | `WBP_MainMenu`、`BP_CoreHUDStage0` |
| `GetCurrentStageIndex` | 由關卡名稱取得編號 | `BP_READManager`、`MarkStageCleared` |

`bIsReplay` 為 true 時（關卡選擇重玩），文件與通關紀錄照常寫入永久檔案，周目進度不變。回到主選單時重設為 false。

### 新增關卡

地圖依 `Map_Stage<編號>` 命名，並依編號順序加入 `BP_GameInstance.StageLevels`。在加入之前，通關前一關後「繼續遊戲」維持停用。另外，`WBP_Stage1Clear` 目前固定回主選單，要直接銜接 `Map_Stage2` 時需再修改。

## 5. 主選單與介面規則

| 位置 | 規則 |
|---|---|
| `Button_Continue` | `CanContinue` 為 false 時停用 |
| `Button_NewGame` | 有進行中的周目時先顯示 `Page_NewGameConfirm`，否則直接開始 |
| `Button_Chapter`、`Button_ChapterBtn_0`～`5` | 有通關紀錄才能選；選擇後進入重玩 |
| `ChapterREAD_1`～`5` | 已通關才顯示「已收集／總數」 |
| 通關後 | 主線：序章進入 `Map_Stage1`，`Map_Stage1` 回主選單。重玩：一律回主選單 |
| `WBP_Inspector.READCheck` | 拿起 `R` 類時，若先前已收錄就顯示 |
| `WBP_PauseGame.Text_QuitNote` | `bStageProgressSaved` 為 false 時顯示「※本關進度不會保留」。3c 完成前一律為 false |

## 6. 測試時重置

關閉 PIE 後，刪除 `Saved/SaveGames` 中對應的 `.sav`。只刪 `BP_READDataSaving.sav` 會清空文件與通關紀錄，不影響設定。
