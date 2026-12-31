# 《仿品一號》Claude 專用解謎指南

供 Claude CLI 透過 Unreal MCP 協作時使用：理解謎題、修改專案、以 PIE 健檢。

- 引擎：Unreal Engine 5.9，邏輯以 Blueprint 撰寫
- MCP：Epic 官方 Unreal MCP（Experimental）
- 內容來源：`解謎流程.pdf`，並於 2026-12-24～25 以藍圖與 PIE 對照過專案。正式階段的 `completion` 已由開發人員確認並寫入 `steps.md`（2026-12-25）

## 1. 讀哪一份

| 要做的事 | 檔案 |
|---|---|
| 查物件、道具、玻片的 ID 與識別方式 | `objects.md` |
| 查步驟、依賴關係、計算器解答、未決問題 | `steps.md` |
| 查 Checkpoint 組別、H 鍵提示的推進與擴充方式 | `checkpoints.md` |
| 查存檔內容、文件收集與關卡編號規則 | `save-system.md` |
| 執行 PIE 健檢、撰寫報告 | `healthcheck.md` |
| 查閱正式階段 `completion` 的確認紀錄 | `completion-candidates.md` |

## 2. 權威來源

| 內容 | 以誰為準 |
|---|---|
| 設計意圖：謎題該怎麼解、步驟依賴、哪些是必要物件 | 本指南 |
| 實作事實：資產路徑、變數名、function 名、數值 | 專案 |

兩者衝突時，回報衝突內容並等待開發人員決定，不修改任何一邊。

## 3. 狀態標記

| 標記 | 意義 | Claude 的處理方式 |
|---|---|---|
| `VERIFIED` | 已對照專案或經開發人員確認 | 可直接依據 |
| `UNVERIFIED` | 來自 PDF 或尚未填寫 | 使用前先到專案查證 |
| `OPEN` | 內容有矛盾或缺漏，見 `steps.md` 的未決問題 | 不假設答案；回報並詢問 |

查不到的值保留 `UNVERIFIED`，不填推測值。

## 4. 命名與識別

- 步驟與報告一律使用 `objects.md` 的 ID，不使用「盒子」「鑰匙」「玻片」等泛稱。
- 「這是什麼」以 Blueprint Class 為準；「操作哪個部位」以 Blueprint 內的 Component 名稱為準。
- 不以 Actor Label 或 `GetName()` 作為識別依據：前者僅限編輯器且可任意更改，後者可能帶流水號或變動。

| 識別類型 | 適用 | 識別方式 |
|---|---|---|
| `UNIQUE` | 場景中只有一個 | BP Class |
| `PLACED` | 場景擺放、同 Class 有多個 | BP Class＋Actor Tag `Puzzle.<ID>`。沒有 Tag 時，暫用 Class＋所在位置＋初始座標（註明容許誤差） |
| `POOLED` | 初始化時以物件池預先產生、共用同一 Class | BP Class＋狀態變數（來源、圖形） |
| `SPAWNED` | 執行中生成 | BP Class＋產出步驟＋狀態變數（來源、圖形） |

以座標比對時，只用進入 PIE 後、尚未互動前的初始座標。
`POOLED`、`SPAWNED` 物件若沒有可辨識來源的變數，標為 `OPEN` 並回報。

BP Class 的前綴（`O`、`S`、`R`、`K`、`G`、`E`）決定物件拿取後的去向與是否消耗，定義見 `objects.md` 第 0 節。撰寫步驟的 `consumes`、`produces` 時以此為準。

## 5. 步驟格式

```yaml
id: MAIN-XX              # 固定 ID，刪除後不重用、不重編
pdf_ref: 正式 N          # PDF 原步驟編號，供人工對照
requires: [MAIN-YY]      # 必須先完成的直接前置步驟
soft_requires: []        # 建議先做，但是否強制尚未確認
constraints: []          # 執行當下必須成立的狀態
target: [FURNACE.PRESS_TOP, FURNACE.BUTTON_COIN]  # 物件 ID.部位
action: [PULL, PRESS]    # 固定動詞，與 target 逐項對應、依序執行
uses: []                 # 從道具欄拿出來使用的道具，不一定會消耗
completion: UNVERIFIED   # 完成判定，展開格式見下方
expected: 出料門可開啟    # 完成後應觀察到的狀態
consumes: []             # 從道具欄移除的物件（`K` 類正確使用後消耗）
produces: []             # 新取得、解鎖或生成的物件（進入道具欄、閱讀介面，或解鎖功能）
input_check: MANUAL      # 僅列於需人工確認按鍵的步驟
open: [OPEN-NN]          # 相關未決問題
status: UNVERIFIED
```

省略的選填欄位代表「無」。沒有依賴關係的步驟可以交換順序。

### completion：完成判定

查到實作後，將 `UNVERIFIED` 展開為：

```yaml
completion:
  blueprint: /Game/...          # 負責判定的藍圖
  function: FunctionName        # 可呼叫的 function 或 Custom Event
  condition: Progress >= 1.0    # 滿足條件
  entry: CALL                   # CALL | SET_VAR | INTERACT | NONE
```

| `entry` | 條件的寫法 | 做法 |
|---|---|---|
| `CALL` | 獨立的 function / Custom Event | 直接呼叫，再檢查 `expected` |
| `SET_VAR` | 由變數控制，例如讀條進度 | 在 PIE 世界設定變數至門檻，等待藍圖自行判斷 |
| `INTERACT` | 由玩家互動推進，且可用模擬互動觸發 | 以實際或模擬互動觸發，再檢查 `condition` 與 `expected`。`function` 只供追查問題，不直接呼叫：會略過道具消耗或擺放 |
| `NONE` | 直接寫在 Tick 或 Input 事件的 Branch | 無法單獨執行；回報，並建議開發人員抽成 function |

Blueprint 只能從 function 或 Custom Event 進入，不能從圖表中間的節點開始執行。

### 固定動詞

| 動詞 | 意義 |
|---|---|
| `MOVE` | 角色移動 |
| `FOCUS` / `EXIT` | 進入／離開鎖定視角或介面 |
| `INSPECT` | 在調查介面旋轉、縮放道具 |
| `READ` | 開啟閱讀介面 |
| `OPEN` | 打開蓋子、門或抽屜 |
| `PICKUP` | 拿取物件；去向依 BP Class 前綴而定（道具欄、閱讀介面或解鎖功能） |
| `USE_ITEM` | 從道具欄拖曳道具，對目標使用 |
| `INSERT` | 將道具嵌入或放置於指定部位 |
| `ROTATE` | 旋轉機關 |
| `ADJUST` | 調整計算器的機關，使玻片符合解答 |
| `PRESS` | 按下按鈕或觸發開關 |
| `PULL` | 沿指定方向拖動手把或機構 |

需要新動詞時，先加入此表再使用。

## 6. 收錄範圍

| 分級 | 範圍 | 健檢 |
|---|---|---|
| **必要** | 所有必要步驟、按鍵教學、會推進教學的道具與文件（含教學階段的 `R` 類） | L1～L4，預設執行 |
| **`optional`（非推進道具）** | 可互動，但不是通關必要條件的物件，見 `objects.md` 第 6 節 | 預設不執行；收到追加指令才檢查，見 `healthcheck.md` 第 4 節 |
| **不收錄** | 純裝飾物件、氛圍描述、劇情文字、截圖、作弊鍵，以及目前不開放互動的物件（`objects.md` 第 8 節） | 不檢查 |

- 教學中取得的文件若會推進教學，即屬必要物件，不可標為 `optional`。
- 正式階段的 `R` 類不是通關條件：通關由計算器數值與 MAIN 步驟完成，不需收集文件。因此場景中**未登錄於本指南的 `R` 類一律視為 `optional`**，不逐一編 ID。
- 其他想納入追加檢查的物件，個別登錄於 `objects.md` 第 6 節。

## 7. MCP 工具對照

官方 MCP 預設以工具搜尋模式運作，提供 `list_toolsets`、`describe_toolsets`、`describe_tools`、`call_tool`。
**先以 `describe_tools` 確認名稱與參數，再呼叫。** 下表於 2026-12-24～25 在 UE 5.9 實際使用過。

| 用途 | 工具 | 狀態 |
|---|---|---|
| 啟動／停止 PIE | `EditorToolset.EditorAppToolset` 的 `StartPIE`／`StopPIE` | `VERIFIED` |
| 擷取 PIE 畫面 | `SceneCaptureToolset.SceneCaptureToolset` 的 `CaptureGameViewport` | `VERIFIED` |
| 讀取 log | `Engine.LogSubsystem` 的 `GetLogEntries`，單次最多 1000 筆；也可直接讀 `Saved/Logs/ImitationNo1.log` | `VERIFIED` |
| 讀寫 PIE 物件狀態、呼叫 function | `editor_toolset.toolsets.python_scripting.PythonScriptingTools` 的 `execute_python` | `VERIFIED` |
| 讀取、修改 Blueprint 節點圖 | `BlueprintToolsets.BlueprintDslToolset` 的 `Read`／`Edit`（修改時見下方限制） | `VERIFIED` |
| 模擬按鍵 | `InputToolset.InputToolset` 的 `ApplyInput`（Enhanced Input 動作）；`SlateInspectorToolset` 的 `PressKey`（送到 Widget） | `VERIFIED` |
| 模擬拖曳 | 按鍵工具不會觸發元件的 `OnClicked`。以 Python 廣播該元件的 `on_clicked`，再用 `PlayerController.set_mouse_location` 移動游標，並以 `ApplyInput` 按住 `IA_Survey` | `VERIFIED`；不等於實體滑鼠操作 |

使用限制：

- 找不到工具集時，先確認編輯器已啟用 All Toolsets 外掛並重新啟動。
- 工具一次執行一個，不要重疊呼叫。
- Claude Code 的單次呼叫約 120 秒逾時。將流程拆成多次呼叫，在同一個 PIE 階段內接續。
- 修改編輯器內容前先停止 PIE。
- `BlueprintDslToolset.Edit` 可能替原本沒有接線的分支多接執行線，而且讀回的文字看不出來。修改前先備份，修改後匯出節點圖比對執行接線。
- `Map_Stage1` 開著時編譯子物件藍圖，會影響關卡中的實例。編譯後再編譯一次所屬機台，並執行 `healthcheck.md` 第 1 節的「子物件樣板檢查」，確認後才存關卡。

## 8. 修改權限

| 對象 | Claude 可以 | 需先詢問 |
|---|---|---|
| 本指南 | 將 `UNVERIFIED` 補為查證後的值，並附上查證來源 | 改動設計意圖、步驟依賴、`OPEN` 的結論 |
| 專案（健檢期間） | 只讀取，以及改變 PIE 執行中的暫時狀態 | 任何會存檔的變更，包括加上 Actor Tag |
| 專案（開發任務） | 開發人員指定的範圍 | 範圍以外的變更 |

開發人員負責填入計算器數值、確認 `completion`，並在設計變更時同步更新本指南。

## 9. 首次使用：綁定專案

1. 確認第 7 節的工具名稱與參數。
2. 逐一查出 `objects.md` 的 BP Class 與 Component，並確認同 Class 的實例數量。
3. 列出需要 Actor Tag 的物件，交由開發人員加上。
4. 查出各步驟的 `completion`，將候選交由開發人員確認。
5. 整理 `steps.md` 的未決問題，連同查到的實作證據一併回報。
