# 存檔與文件收集

規格來源：「存檔與閱讀系統設計規格」v1.0（2026-12-30）與開發人員後續決定。
目前完成 3a（存檔資料、文件收集、設定存檔）、3b（主選單、關卡選擇、重玩）與 3c（`Map_Stage1` 關卡內還原），2026-12-31 PIE 查證。

## 1. 存檔檔案

| 資料 | 類別／檔名 | 內容 | 重置條件 |
|---|---|---|---|
| 永久檔案 | `BP_READDataSaving` | `AllREADStateMap`（實際收集過的文件）、`ClearedStages`（曾通關的關卡） | 不重置 |
| 周目進度 | `BP_RunDataSaving` | `bInProgress`、`CurrentStage`、`SaveVersion`，以及分類 Stage 的關卡內狀態（見第 6 節） | 按「新遊戲」並確認後 |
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
| `WBP_PauseGame.Text_QuitNote` | `bStageProgressSaved` 為 false 時顯示「※本關進度不會保留」。進入關卡時為 false，通過 `BP_S0005` 並完成第一次存檔後為 true |

## 6. `Map_Stage1` 關卡內還原

由放在關卡中的 `BP_StageSaveManager` 負責，各機台藍圖不含存檔邏輯。

- **開始存檔**：通過 `BP_S0005`（`TUT-18`）之後。在此之前離開，「繼續遊戲」從關卡開頭開始。
- **存檔時機**：每 0.25 秒比對一次狀態，有變化才寫檔。檢視物件、拖曳中不寫檔，維持上一次的狀態。
- **還原**：按「繼續遊戲」時，玩家出現在 `ContinueSpawn`，跳過教學，`BP_S0005` 維持關閉。
- **清空**：重新開始、進入下一關、新遊戲。重玩時不讀也不寫。

| 對象 | 記錄內容 |
|---|---|
| 道具欄 | 道具順序；玻片順序與數值；已取走的 `E`、`K` 類 |
| `BP_S9008` | 燭台、平台上的道具、是否提取過、輸出槽玻片 |
| `BP_S9001` | `BP_K1004` 是否裝上；左、右、輸出、計算器槽的玻片（計算器記調整後的數值） |
| `BP_S1006` | 鎔鑄進度、`BP_K1005`／`BP_K1006` 是否放入、兩側玻片 |
| `BP_S1007`、`BP_S1003` | 是否解鎖、道具是否已取走 |
| `BP_S9009` | 槽內玻片、是否完成認證 |
| H 提示 | `CompletedCheckPoints` |

`BP_S9008`、`BP_S9001` 的輸出槽有玻片時，滑台與拉柄還原為產出後的位置，取走玻片後才歸位。

鎔鑄動畫途中離開，視為該次鎔鑄已完成。`R` 類讀完後仍留在場景，不需還原。

### 新增機台或槽位

在 `BP_StageSaveManager` 的 `CaptureMachines` 加入擷取，並在 `RestoreStage` 加入還原。新的狀態也要寫入 `Signature`（使用 `AddFlag`、`CaptureSlotGlass` 會自動寫入），否則變化不會觸發存檔。

## 7. 測試時重置

關閉 PIE 後，刪除 `Saved/SaveGames` 中對應的 `.sav`。只刪 `BP_READDataSaving.sav` 會清空文件與通關紀錄，不影響設定。

要測試關卡內還原，請從 `Map_MainMenu` 開始 PIE。直接以 `Map_Stage1` 開始 PIE 等同重新開始，會清除該關的關卡內進度。
