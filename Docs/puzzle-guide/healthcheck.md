# PIE 健檢流程

目標：確認解謎流程可以通關，且專案執行穩定。
健檢只回報問題，不修改專案。權限見 `README.md` 第 8 節。

## 1. 執行前確認

1. 已完成 `README.md` 第 9 節的綁定。未綁定的步驟記為 `BLOCKED`，不猜測 function 名稱硬跑。
2. 編輯器沒有未儲存的變更；若有，先告知開發人員。
3. 記錄引擎版本、關卡、專案版本（commit 或 changelist）。
4. 檢查機台子物件的樣板，方法見本節最後的「子物件樣板檢查」。有任何一項不符就停止健檢並回報：MAIN-07、13 會卡住。
5. 啟動 PIE，在任何互動之前記錄**基準狀態**：各物件的狀態變數、道具欄內容、`PLACED` 物件座標、log 既有的 Warning 與 Error。

### 子物件樣板檢查

**原因**：UE 5.9 中，`Map_Stage1` 開著時編譯子物件自己的藍圖（例如 `BP_CoreTA_Glass`、`BP_E1004`、`BP_S9003`），關卡實例的 `ChildActorTemplate` 可能被清空，或在 PIE 多生出一份失效的子物件；存檔後會留在關卡中，重開編輯器不會恢復（PIE 重現，2026-12-25）。

**啟動 PIE 前**，在編輯器執行，`null` 應為空：

```python
import unreal, re
null = []
for a in unreal.get_editor_subsystem(unreal.EditorActorSubsystem).get_all_level_actors():
    if not re.match(r'BP_S\d{4}', a.get_name()) or a.get_name().startswith('BP_S9002'): continue
    for c in a.get_components_by_class(unreal.ChildActorComponent):
        if c.get_name().startswith('CA_') or not c.get_editor_property('child_actor_class'): continue
        if not c.get_editor_property('child_actor_template'): null.append(a.get_name() + '.' + c.get_name())
{'null': null}
```

`CA_*` 預覽器、`BP_GlassRender*`、`BP_S9002` 的樣板長期為空且使用預設值，不列入。

**啟動 PIE 後**確認：

- `ZoomInToTake`：`COIN` = 1、`KEY_AMPOULE_BOX` = 1、`SLIDE_DEVELOP` = 2。
- `BP_CoreTA_Glass_S9008Extract`、`BP_CoreTA_Glass_S0005GlassL`、`BP_CoreTA_Glass_S0005GlassR`、`BP_S9002`、`BP_S9003` 各只有一個實例。

## 2. 執行一個步驟

1. 確認 `requires` 已完成，`constraints` 目前成立。
2. 依 `completion.entry` 觸發。`INTERACT` 以實際或模擬互動觸發，不直接呼叫 `completion.function`。`SET_VAR` 只能改 PIE 世界的物件，不可改編輯器世界或 Class 預設值。
3. 等待動畫或運鏡結束後再讀取狀態。`BP_S0005`、`BP_S9008`、`BP_S9009` 的運鏡與轉場，以各自 `FilmComponent.bFilmActive` 變為 `false` 為結束。以有上限的輪詢等待，逾時記為 `FAIL`。
4. 比對 `expected`、`consumes`、`produces`。
5. 讀取該步驟期間新增的 log。
6. 記錄結果，再進入下一步。

每次呼叫只執行數個步驟，避免逾時；PIE 保持執行，在下一次呼叫接續。
步驟失敗時擷取畫面，並停止執行依賴它的後續步驟，其餘分支繼續。

直接設定結果（例如直接把道具塞入道具欄、直接標記已通關）不算執行步驟。

## 3. 結果定義

| 結果 | 意義 |
|---|---|
| `PASS` | 邏輯層驗證符合預期，且沒有新的 Error |
| `FAIL` | 結果不符、逾時，或出現新的 Error／`Accessed None` |
| `BLOCKED` | 缺少綁定資料、前置步驟失敗，或受 `OPEN` 影響而無法判定 |
| `QUESTION` | 行為與推測不同，但設計意圖未明，需要開發人員判斷 |
| `MANUAL` | 等待人工確認 |

邏輯層的 `PASS` 只代表「條件成立後流程正確推進」，不代表玩家的實際按鍵、點擊或拖曳正常。

## 4. 健檢等級

依序執行。L1 未通過時，不執行 L2；L3、L4 只執行不受影響的項目。

預設範圍是 L1～L4。`optional` 只在開發人員指示時追加，見本節最後的「追加：optional（非推進道具）」。

### L1：主流程

依編號執行 `TUT-01`～`TUT-18`、`MAIN-01`～`MAIN-32`。MAIN-24～30 以建議路徑執行；MAIN-30 的判定只看四筆 `GlassValue`（`steps.md`「最終玻片的目標」）。

通過條件：抵達通關狀態，且全程沒有新的 Error 或 `Accessed None`。新的 Warning 列入報告，不單獨判定失敗。

### L2：交換順序

每種順序都從新的 PIE 階段開始，仍須符合 `requires` 與 `constraints`。

| ID | 順序 | 檢查重點 |
|---|---|---|
| ORD-01 | 需要用到時才取得道具、提取玻片 | 延後蒐集不影響流程 |
| ORD-02 | 先執行 MAIN-11、12，再執行 MAIN-10 | 鎔鑄器材料與玻片的放置順序 |
| ORD-03 | 先執行 MAIN-21、20，再執行 MAIN-19 | 第二次鎔鑄的放置順序 |
| ORD-04 | MAIN-09 延後到 MAIN-25 之前 | 酒瓶玻片可最後才提取 |
| ORD-05 | MAIN-24～27 以相反順序執行 | 最終調整不依賴順序 |
| ORD-06 | MAIN-24、25 在 MAIN-23 之前執行 | 未顯示最終圖形時能否先調整；用於確認 `soft_requires` |
| ORD-07 | 略過 MAIN-26、27、29，以 `SLIDE_COAL_COIN` 代替 `SLIDE_PAIR_2` 執行 MAIN-30 | 建議路徑以外的組合也能通關（2026-12-25 已實測通過） |
| ORD-08 | 改用其他配對，或逐片疊加（兩片合成後，再依序加入第三、第四片）做出最終玻片 | 只要四筆 `GlassValue` 符合就能通關；尚未實測 |

### L3：錯誤操作

每項都要檢查兩件事：錯誤操作被擋下，且**之後改用正確操作仍可繼續**，沒有卡關或遺失道具。

| ID | 操作 | 預期 | 依據 |
|---|---|---|---|
| NEG-01 | 前一片玻片未取出，再次提取 | 無法提取 | PDF |
| NEG-02 | `FURNACE.SLOT_COIN` 的玻片未取出，執行 MAIN-22 | 可正常完成鎔鑄，金幣側玻片之後仍可取回（MAIN-21） | 開發人員確認（2026-12-25），取代 PDF 註記 |
| NEG-03 | 燭台未點燃就提取 | 無法提取 | 推測 |
| NEG-04 | 沒有鑰匙，或以其他道具開啟 `BOX_TUTORIAL`、`BOX_AMPOULE` | 無法打開，道具不消耗 | 推測 |
| NEG-05 | 鎔鑄器只放材料，或只放玻片 | 不產出物件，材料不遺失 | 推測 |
| NEG-06 | 以未調整或調錯的玻片進行鎔鑄（金幣側、顯影側都要測） | 頂蓋壓不到底，按下按鈕沒有反應；材料不遺失，玻片可取回 | 開發人員確認需修正，已修正並實測（2026-12-25） |
| NEG-07 | 只放入一片玻片就合成 | 不產出合成玻片，原片不遺失 | 推測 |
| NEG-08 | 教學大門只嵌入一片玻片 | 大門不開啟 | 推測 |
| NEG-09 | 將錯誤的玻片置入驗證器並拉下手把 | 驗證失敗，玻片可取回 | 實測相符（2026-12-25） |
| NEG-10 | 教學大門左右對調嵌入（A 放右門、B 放左門） | 拒絕嵌入：出現錯誤碼 `800006` 的 NPC 對話，玻片留在道具欄，門不開（`WBP_DragGlass.CheckGlassSideResult`） | 開發人員：強制指定左右門 |
| NEG-11 | 依序將兩片各含一半解答的合成玻片置入驗證器，各拉一次手把 | 兩次都失敗，先前的配對結果不累計 | 開發人員確認需修正，已修正並實測（2026-12-25） |
| NEG-12 | 將正確的最終玻片置入驗證器後取回，再空拉手把 | 不通關 | 推測；實測相符（2026-12-25） |

依據為「推測」者，行為不符時記為 `QUESTION`；若造成卡關、遺失必要道具或出現 Error，則記為 `FAIL`。

### L4：重新開始

分別在 TUT-12（床頭盒解鎖，舊 TUT-07）、MAIN-13、MAIN-22 完成後，從暫停選單重新開始。

通過條件：

- 道具欄、機台、門、玻片狀態與基準狀態一致
- 沒有殘留的 `SPAWNED` 物件；`POOLED` 玻片全部回到物件池的初始狀態
- 重新開始是整個關卡重啟，玻片池應與首次初始化的結果相同：池中每片的 `GlassValue` 為空、`CurrentInsertedTA` 為空、未附著於任何 Actor。`GlassReturnToPool` 本身不清資料，不影響此判定（開發人員確認，2026-12-25）
- 重新開始後可再次完成 L1

### 追加：optional（非推進道具）

**觸發**：開發人員的指示中包含「追加檢查 optional」「追加檢查非推進道具」「健檢含 optional」或同義的說法時才執行；也可以只執行這一項。

**找出對象**：

1. 在 PIE 開始、尚未互動時，列出 `Map_Stage1` 中 BP Class 前綴為 `R`、且不是 `objects.md` 第 1 節 `DOC_*` 的實例。文件編號 `R1001`～`R1018` 中，場景未尋獲的就省略，不記為問題。
2. 加上 `objects.md` 第 6 節「個別登錄」的物件（`BP_S1005`、`BP_S1008`、`BP_S9003`）；場景未尋獲的同樣省略。`BP_S9003` 只確認 PIE 開始時 `AvailableREADList[S9003] = true`，不做下表的互動檢查。
3. 將清單（BP Class、Actor Label 僅供人工對照）列入報告，再開始檢查。

**每個物件檢查**：

| 檢查 | `R` 類 | 個別登錄的物件 |
|---|---|---|
| 互動後介面正常開啟 | 先進入 `WBP_Inspector` | 依該物件的說明 |
| 退出後狀態正確 | `BP_READManager.AvailableREADList` 的對應 Key 為 true，可在 `WBP_READCollection` 閱讀 | 依該物件的說明 |
| 不影響進度 | 解謎相關物件的狀態變數、道具欄內容，與互動前一致 | 同左 |
| 沒有錯誤 | 沒有新的 Error 或 `Accessed None` | 同左 |
| 再次互動 | 行為待開發人員確認；先記錄實際行為，不判定 | 同左 |

**執行方式**：

- 從新的 PIE 階段開始，記錄基準狀態後再檢查，避免與 L1 的進度混在一起。
- 需要先通過教學大門才能到達的物件，以 L1 的 TUT 步驟推進後再檢查。
- 互動的入口 function 尚未綁定時，記為 `BLOCKED`，不猜測 function 名稱。

**判定**：結果記為 `PASS`／`FAIL`／`BLOCKED`／`QUESTION`，另列一節。不影響「可通關」的結論。

## 5. 人工按鍵確認

帶有 `input_check: MANUAL` 的步驟由開發人員在 PIE 中依 `input` 欄位實際操作；Claude 在操作前後讀取狀態與 log。
結果獨立列出，不與邏輯層的 `PASS` 合併。

除了教學步驟，正式階段另抽測以下共用操作各一次：左鍵撿取、鎖定視角、道具欄拖曳、機關拖曳、離開視角。

## 6. 報告

每次另存為 `reports/YYYY-MM-DD_HHMM.md`，不覆蓋舊報告。

```markdown
# 健檢報告 YYYY-MM-DD HH:MM

- 引擎／關卡／專案版本：
- 執行範圍：L1 / L2 / L3 / L4 / optional（追加）
- 結論：可通關 / 不可通關 / 無法判定
- 未涵蓋的範圍：

## 摘要

| 等級 | PASS | FAIL | BLOCKED | QUESTION | MANUAL |
|---|---|---|---|---|---|

## 問題

### 1. <步驟或測試 ID>：<一句話描述>

- 結果：FAIL / QUESTION
- 重現步驟：
- 預期／實際：
- 相關藍圖與 function：
- log 節錄：
- 截圖：
- 可能原因：<註明為推測或已證實>

## 人工按鍵確認

| 步驟 | 按鍵 | 結果 | 確認者 |
|---|---|---|---|

## optional（僅在追加時填寫）

| BP Class | 結果 | 備註 |
|---|---|---|

## 指南需要更新的地方

| 位置 | 目前內容 | 專案實際情況 |
|---|---|---|
```

只有 L1 全部執行且通過時，結論才能寫「可通關」。有任何步驟為 `BLOCKED` 時，寫「無法判定」並列出原因。
