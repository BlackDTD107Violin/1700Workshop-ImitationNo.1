# Checkpoint 與 H 鍵提示

Checkpoint 只決定 H 鍵顯示哪一組提示，不影響解謎條件、不解鎖物件，也不是還原點。
來源：藍圖查證與 PIE（2026-12-27）；組別與文件的對應由開發人員確認。

## 1. 組別對照

| 組 | 固定 ID | 完成條件 | 對應步驟 | 回報者 | 連帶完成前面的組 | 提示列 |
|---|---|---|---|---|---|---|
| 0 | `ExtractorIgnited` | 點燃提取器燭台 | MAIN-06 | `BP_S9008.PlayFilm_Activate` | 是 | 1～3 |
| 1 | `ExtractorManual` | 取得 `BP_R1011` | — | `BP_READManager` | 否 | 4～6 |
| 2 | `FirstExtract` | 首次提取玻片 | MAIN-07～09 中最先執行者 | `BP_S9008.PlayFilm_Create` | 是 | 7～9 |
| 3 | `CalculatorManual` | 取得 `BP_R1009`（`BP_S9001` 的 Child Actor） | — | `BP_READManager` | 否 | 10～12 |
| 4 | `CoinCast` | 鎔鑄金幣與鑰匙，出料門解鎖 | MAIN-13 | `BP_S1006.FusionDoorUnlock` | 是 | 13～15 |
| 5 | `CombineManual` | 取得 `BP_R1013` | — | `BP_READManager` | 否 | 16～18 |
| 6 | `LensCast` | 鎔鑄 `SLIDE_DEVELOP`，出料門解鎖 | MAIN-22 | `BP_S1006.FusionDoorUnlock` | 是 | 19～21 |
| 7 | `LensInstalled` | 將 `SLIDE_DEVELOP` 嵌入計算器 | MAIN-23 | `BP_S9001.InteractiveUnlocked` | 是 | 22～24 |
| 8 | `CertifyManual` | 取得 `BP_R1012`，或驗證成功播放運鏡 | MAIN-32 | `BP_READManager`、`BP_S9009.Play Film Setup` | 否 | 25～27 |

「組」是該列在資料表中的順序，插入或刪除列後會改變。藍圖與存檔一律使用固定 ID，不使用組號。

## 2. 規則

- H 鍵顯示**順序最前面的未完成組**。全部完成後，維持顯示最後一組。
- 「連帶完成前面的組」為「是」時，排在前面的組會一起完成。因此玩家沒有拿文件，提示也不會停在舊的組。
- 文件只完成自己那一組。提早取得時不會跳組，輪到該組時自動略過。
- 顯示的組有改變時，提示計時、已解鎖的提示數與目前頁數才會重設；組沒有改變時不受影響。
- 正式階段的 `R` 類仍不是通關條件（`README.md` 第 6 節），沒有取得文件不算健檢失敗。
- `BP_S1006` 的兩個回報在出料門解鎖動畫結束時送出，與玩家是否仍在鎖定視角無關（2026-12-27 修正；先前提早離開視角會漏報）。

## 3. 資料與藍圖

| 項目 | 路徑／名稱 |
|---|---|
| 組別資料表 | `/Game/Project/DataTable/DT_CheckPointTable`（結構 `F_CheckPointStruct`） |
| 資料表來源檔 | `Documents/DT_CheckPointTable.csv` |
| 提示文字 | `/Game/Project/DataTable/DT_GameHintTable`（中、英、日） |
| 管理者 | `/Game/Project/Core/GameSystem/BP_GameHintManager` |
| 進度變數 | `CompletedCheckPoints`：`Array<Name>`，已完成的固定 ID |
| 目前顯示的組 | `CheckPoint`：Integer，由 `RefreshCheckPoint` 計算，不要直接設定 |
| 機台回報 | `CompleteCheckPoint(CheckPointID)` |
| 文件回報 | `BP_READManager.StoreREAD Data` → `CompleteCheckPointByItem(ItemCode)`，比對 `TriggerItems` |

資料表欄位：

| 欄位 | 說明 |
|---|---|
| 列名 | 固定 ID；列的上下順序就是推進順序 |
| `HintRows` | `DT_GameHintTable` 的列名，依顯示順序填寫 |
| `TriggerItems` | 取得其中任一道具就完成此組，填 `OBJSerialCode`（例如 `R1011`）；只由機台回報的留空 |
| `bCompletePrevious` | 完成此組時，是否連帶完成前面的組 |
| `Note` | 備註，遊戲中不使用 |

## 4. 增減或調整組別

1. 需要新的提示文字時，先在 `DT_GameHintTable` 新增列。
2. 在 `DT_CheckPointTable` 新增、刪除或移動列。每組填三句提示：提示介面固定三格，少於三句會重複最後一句，超過三句需要修改介面。
3. 由文件觸發的組，填 `TriggerItems` 即可。由機台觸發的組，在機台藍圖呼叫 `CompleteCheckPoint` 並填入固定 ID。
4. 更改固定 ID 時，同步修改呼叫該 ID 的機台藍圖。找不到的 ID 不會有任何效果，也不會中斷遊戲。
5. 資料表與 CSV 不會自動同步，修改其中一邊後要更新另一邊，並更新本檔第 1 節。

## 5. 查證範圍

以下已在 PIE 通過（2026-12-27）：

- 依序推進、完全不拿文件、先取得全部文件、重複回報、未知 ID、中段臨時插入一組
- 第 0 組由 `BP_S9008.InteractiveUnlocked` 觸發，並可切換三句提示
- 第 4、6 組由 `BP_S1006.FusionDoorUnlock` 觸發；留在視角內與提早離開都會回報

尚未驗證：

- 第 0、4、6 組以外，是直接呼叫 `CompleteCheckPoint` 或 `StoreREAD Data` 測試，沒有從機台操作或拿取文件開始
- 第 4、6 組沒有從放入材料、按下按鈕開始的完整操作
- 英文與日文提示
