# 解謎步驟

欄位定義見 `README.md` 第 5 節，物件 ID 見 `objects.md`。
所有步驟都做邏輯層驗證；帶有 `input_check: MANUAL` 的步驟，另需人工確認按鍵。
`consumes` 與 `produces` 依 PDF 推得，實際道具增減待查證。

## 1. 流程總覽

- 教學階段 `TUT-01`～`TUT-18` 強制依序，依 `BP_TutorialManager.CurrentStep` 線性推進；玩家無法提前取得後段物件（OPEN-09）。
- 正式階段依 `requires` 展開，沒有依賴關係的步驟可交換。
- 計算器抽屜會自動關閉，所以每個調整步驟（MAIN-11、16、17、24～27）都要先依序開啟 `CALCULATOR.DRAWER_HANDLE`、`CALCULATOR.DRAWER`。離開抽屜視角後，抽屜與把手會自動復位；放入的玻片要等抽屜關好，四個機關才會啟用。因此調整的順序是：開抽屜 → 放入玻片 → 離開視角 → 進入面板視角調整 → 再開一次抽屜取回玻片（DSL `BP_S9001.SpiralDrawerCloseAndUpdate`＋PIE，2026-12-25）。

```mermaid
flowchart TD
  MAIN01["MAIN-01 取得蠟燭"]
  MAIN02["MAIN-02 取得隕石"]
  MAIN03["MAIN-03 取得金塊"]
  MAIN04["MAIN-04 取得酒瓶"]
  MAIN05["MAIN-05 取得煤炭"]
  MAIN06["MAIN-06 點燃提取器燭台"]
  MAIN07["MAIN-07 提取隕石玻片"]
  MAIN08["MAIN-08 提取煤炭玻片"]
  MAIN09["MAIN-09 提取酒瓶玻片"]
  MAIN10["MAIN-10 放入金塊"]
  MAIN11["MAIN-11 調整隕石玻片（製作金幣）"]
  MAIN12["MAIN-12 隕石玻片置入鎔鑄器"]
  MAIN13["MAIN-13 鎔鑄金幣與鑰匙"]
  MAIN14["MAIN-14 取得安剖瓶"]
  MAIN15["MAIN-15 提取金幣玻片"]
  MAIN16["MAIN-16 調整煤炭玻片（製作顯影玻片）"]
  MAIN17["MAIN-17 調整金幣玻片（製作顯影玻片）"]
  MAIN18["MAIN-18 合成煤炭與金幣玻片"]
  MAIN19["MAIN-19 放入安剖瓶"]
  MAIN20["MAIN-20 合成玻片置入鎔鑄器"]
  MAIN21["MAIN-21 取回隕石玻片"]
  MAIN22["MAIN-22 鎔鑄顯影玻片"]
  MAIN23["MAIN-23 顯示最終圖形"]
  MAIN24["MAIN-24 最終調整：隕石玻片"]
  MAIN25["MAIN-25 最終調整：酒瓶玻片"]
  MAIN26["MAIN-26 最終調整：煤炭玻片"]
  MAIN27["MAIN-27 最終調整：金幣玻片"]
  MAIN28["MAIN-28 最終合成：第一組"]
  MAIN29["MAIN-29 最終合成：第二組"]
  MAIN30["MAIN-30 最終合成：最終玻片"]
  MAIN31["MAIN-31 置入驗證器"]
  MAIN32["MAIN-32 驗證並通關"]
  MAIN01 --> MAIN06
  MAIN02 --> MAIN07
  MAIN06 --> MAIN07
  MAIN05 --> MAIN08
  MAIN06 --> MAIN08
  MAIN04 --> MAIN09
  MAIN06 --> MAIN09
  MAIN03 --> MAIN10
  MAIN07 --> MAIN11
  MAIN11 --> MAIN12
  MAIN10 --> MAIN13
  MAIN12 --> MAIN13
  MAIN13 --> MAIN14
  MAIN13 --> MAIN15
  MAIN06 --> MAIN15
  MAIN08 --> MAIN16
  MAIN15 --> MAIN17
  MAIN16 --> MAIN18
  MAIN17 --> MAIN18
  MAIN14 --> MAIN19
  MAIN18 --> MAIN20
  MAIN13 --> MAIN21
  MAIN19 --> MAIN22
  MAIN20 --> MAIN22
  MAIN22 --> MAIN23
  MAIN21 --> MAIN24
  MAIN23 -.-> MAIN24
  MAIN09 --> MAIN25
  MAIN23 -.-> MAIN25
  MAIN22 --> MAIN26
  MAIN23 -.-> MAIN26
  MAIN22 --> MAIN27
  MAIN23 -.-> MAIN27
  MAIN24 --> MAIN28
  MAIN25 --> MAIN28
  MAIN26 --> MAIN29
  MAIN27 --> MAIN29
  MAIN28 --> MAIN30
  MAIN29 --> MAIN30
  MAIN30 --> MAIN31
  MAIN31 --> MAIN32
```

## 2. 教學階段

教學依 `BP_TutorialManager` 的 18 個步驟重新編號（開發人員決定，2026-12-24），`TUT-NN` 的 NN 等於 `BP_TutorialManager.CurrentStep`。舊編號（TUT-01～13）記在 `legacy_ref`，新舊對照見本節最後。

共通實作（來源：DSL＋PIE，2026-12-24）：

- 進度：`BP_TutorialManager.CurrentStep`（PIE 初始值 2，步驟 1 在開場運鏡 `OnEyelidFinished` → `ShowFirstTutorialStep` 時顯示），`TotalSteps = 18`。
- 推進：`BP_TutorialManager.ShowNextTutorialStep`。進入新步驟時，依 `REF_TutorialStepStruct` 解鎖 `UnlockItemSerialCode` 中的物件（`OnUnlockItemInteract`），並加入 `UnlockIMC` 的輸入對應。超過 18 步時呼叫 `BP_CoreHUD.EndTutor`。
- 讀條：`DT_TutorialInfoTable.Timer` 決定類型。`Auto` 型由 `WBP_Tutorial.AutoTimer` 累積到 `StepTimeLimit`（8.0 秒）；`Manual` 型由 `UpdatePickItemProgress` 以「已拿取數 / 要求數」驅動 `ManualTimer`，到 1.0 完成；`None` 型由下表的事件直接推進。
- 判斷步驟是否完成：`CurrentStep` 大於該步驟編號。
- 下表 `completion.function` 是推進的入口。健檢時應以實際互動觸發；直接呼叫 `ShowNextTutorialStep` 屬「直接設定結果」，不算執行步驟（`healthcheck.md` 第 2 節）。

### TUT-01 移動

```yaml
id: TUT-01
legacy_ref: TUT-01
pdf_ref: 教學 1
requires: []
target: [UI_TUTORIAL]
action: [MOVE]
completion:
  blueprint: /Game/Project/Widget/WBP_Tutorial
  function: UpdateTimer（Tick）／AcclerateTimer（移動輸入加速 2.5 倍）
  condition: AutoTimer >= StepTimeLimit (8.0) → OnTimerFinished
  entry: SET_VAR
expected: 讀條完成，CurrentStep 變為 2
input_check: MANUAL
input: WASD 移動、滑鼠轉視角、Shift 加速
status: VERIFIED
```

Timer = `Auto`。`WBP_Tutorial.Tick` 在 `bAutoTimerEnable` 時持續累加，不輸入也會在 8 秒後完成；輸入只是加速。PIE 讀值時 `CurrentStep` 已是 2，應是這個原因。完成定義：滿足計時條件即可，不操作也算完成（OPEN-10 已關閉）。TUT-03 同理。

### TUT-02 遊戲互動：拿取教學書本

```yaml
id: TUT-02
legacy_ref: TUT-02（前半）
pdf_ref: 教學 2
requires: [TUT-01]
target: [BOOK_TUTORIAL]
action: [PICKUP]
completion:
  blueprint: /Game/Project/Core/GameSystem/BP_TutorialManager
  function: UpdatePickItemProgress（由 BP_O0001.EnterInspector → AC_TutorialComponent.TutorialItemPickup 呼叫）
  condition: 拿取 RequestItemSerialCode = [O0001] 全部 → ManualTimer >= 1.0
  entry: CALL
expected: 進入調查介面，讀條完成
input_check: MANUAL
input: 左鍵拿取
status: VERIFIED
```

Timer = `Manual`。進入此步驟時解鎖 `O0001`。書本退出調查介面後即 Destroy，不進道具欄。

### TUT-03 道具調查

```yaml
id: TUT-03
legacy_ref: TUT-02（中段）
pdf_ref: 教學 2
requires: [TUT-02]
target: [UI_INSPECT]
action: [INSPECT]
completion:
  blueprint: /Game/Project/Widget/WBP_Tutorial
  function: UpdateTimer／AcclerateTimer（調查介面輸入，WBP_Inspector.OnAccleratedTimer）
  condition: AutoTimer >= StepTimeLimit (8.0)
  entry: SET_VAR
expected: 讀條完成
input_check: MANUAL
input: 左鍵長壓拖曳旋轉；滾輪縮放
status: VERIFIED
```

Timer = `Auto`。

### TUT-04 退出／關閉調查介面

```yaml
id: TUT-04
legacy_ref: TUT-02（後半）
pdf_ref: 教學 2
requires: [TUT-03]
target: [UI_INSPECT]
action: [EXIT]
completion:
  blueprint: /Game/Project/Core/GameSystem/BP_TutorialManager
  function: ReceiveExitInpector（綁定 WBP_Inspector.OnExitInspector）
  condition: CurrentStep == 4 時退出調查介面
  entry: CALL
expected: 退出調查介面後教學推進
input_check: MANUAL
input: 右鍵或畫面標示的按鍵放下
status: VERIFIED
```

Timer = `None`。進入此步驟時加入 `IMC_TutorialUIExit`。

### TUT-05 遊戲互動：鎖定手提箱視角

```yaml
id: TUT-05
legacy_ref: TUT-03
pdf_ref: 教學 3
requires: [TUT-04]
target: [SUITCASE]
action: [FOCUS]
completion:
  blueprint: /Game/Project/Core/GameSystem/BP_TutorialManager
  function: CheckCurrentTargetSTAND（由 BP_S0001.ZoomIn → AC_TutorialComponent.TutorialSTANDInteract 呼叫）
  condition: CurrentStep == 5 且 OBJSerialCode == RequestInteractStand (S0001)
  entry: CALL
expected: 進入手提箱鎖定視角
input_check: MANUAL
input: 左鍵鎖定視角
status: VERIFIED
```

Timer = `None`。進入此步驟時解鎖 `S0001`。

### TUT-06 任務指引：取得手提箱文件

```yaml
id: TUT-06
legacy_ref: TUT-04（前半）
pdf_ref: 教學 4
requires: [TUT-05]
target: [SUITCASE.LID, DOC_SUITCASE_1, DOC_SUITCASE_2]
action: [OPEN, PICKUP, PICKUP]
completion:
  blueprint: /Game/Project/Core/GameSystem/BP_TutorialManager
  function: UpdatePickItemProgress（由 BP_R0001／BP_R0002 呼叫 TutorialItemPickup）
  condition: 拿取 [R0001, R0002] 全部 → ManualTimer >= 1.0
  entry: CALL
expected: 兩份文件加入閱讀介面（AvailableREADList 的 R0001、R0002 = true）
produces: [DOC_SUITCASE_1, DOC_SUITCASE_2]
input_check: MANUAL
input: 左鍵長壓拖曳開蓋
status: VERIFIED
```

Timer = `Manual`。`R` 類在退出調查介面時才寫入 `AvailableREADList`。

### TUT-07 退出／關閉：離開手提箱視角

```yaml
id: TUT-07
legacy_ref: TUT-04（後半）
pdf_ref: 教學 4
requires: [TUT-06]
target: [SUITCASE]
action: [EXIT]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S0001
  function: ZoomOut（BI_CoreOBJ_InteractInterface）
  condition: 第一次離開視角（bAlreadyZoomOut 為 false）→ ShowNextTutorialStep
  entry: CALL
expected: 離開鎖定視角後教學推進
input_check: MANUAL
input: 右鍵離開視角
status: VERIFIED
```

Timer = `None`。進入此步驟時加入 `IMC_TutorialRMB`。`BP_S0001.ZoomOut` 以 `bAlreadyZoomOut` 確保只推進一次。

### TUT-08 閱讀：開啟閱讀介面

```yaml
id: TUT-08
legacy_ref: TUT-05（前半）
pdf_ref: 教學 5
requires: [TUT-07]
target: [UI_READING]
action: [READ]
completion:
  blueprint: /Game/Project/Core/GameSystem/BP_TutorialManager
  function: ReceiveUIInteract（綁定 BP_FirstPersonCharacter.OnInteractUI）
  condition: CurrentStep == 8 且輸入 Tag 屬於 GamePlayTags_Collections
  entry: CALL
expected: 閱讀介面開啟後教學推進
input_check: MANUAL
input: R 開啟閱讀介面
status: VERIFIED
```

Timer = `None`。進入此步驟時加入 `IMC_TutorialRead`。

### TUT-09 閱讀：關閉閱讀介面

```yaml
id: TUT-09
legacy_ref: TUT-05（後半）
pdf_ref: 教學 5
requires: [TUT-08]
target: [UI_READING]
action: [EXIT]
completion:
  blueprint: /Game/Project/Core/GameSystem/BP_TutorialManager
  function: ReceiveExitReadCollection（綁定 WBP_READCollection.OnExitREADCollection）
  condition: CurrentStep == 9 時關閉閱讀介面
  entry: CALL
expected: 閱讀介面關閉後教學推進
input_check: MANUAL
input: R、右鍵或 Esc 關閉；A／D 或點擊 PagePrev／PageNext 翻頁（首頁、末頁不銜接）；滾輪捲動資訊
status: VERIFIED
```

Timer = `None`。

### TUT-10 任務指引：取得床頭盒鑰匙

```yaml
id: TUT-10
legacy_ref: TUT-06
pdf_ref: 教學 6
requires: [TUT-09]
target: [WARDROBE.DRAWER_UPPER_RIGHT, KEY_TUTORIAL_BOX]
action: [OPEN, PICKUP]
completion:
  blueprint: /Game/Project/Core/GameSystem/BP_TutorialManager
  function: UpdatePickItemProgress（由 BP_K0001 呼叫 TutorialItemPickup）
  condition: 拿取 [K0001] → ManualTimer >= 1.0
  entry: CALL
expected: 鑰匙進入道具欄（Data_ITEM 含 K0001）
produces: [KEY_TUTORIAL_BOX]
input_check: MANUAL
input: 左鍵鎖定抽屜視角；左鍵長壓拖曳抽屜；左鍵拿取
status: VERIFIED
```

Timer = `Manual`。進入此步驟時解鎖 `S0002`。衣櫃有兩個鎖定視角：門（`Widget Trigger_Door`）與抽屜（`Widget Trigger_Drawer`），鑰匙在抽屜視角拿取（PIE，2026-12-25）。

### TUT-11 任務指引：鎖定床頭盒視角

```yaml
id: TUT-11
legacy_ref: TUT-07（前半）
pdf_ref: 教學 7
requires: [TUT-10]
target: [BOX_TUTORIAL]
action: [FOCUS]
completion:
  blueprint: /Game/Project/Core/GameSystem/BP_TutorialManager
  function: CheckCurrentTargetSTAND（由 BP_S0003.ZoomIn 呼叫）
  condition: CurrentStep == 11 且 OBJSerialCode == S0003
  entry: CALL
expected: 進入床頭盒鎖定視角
status: VERIFIED
```

Timer = `None`。進入此步驟時解鎖 `S0003`。

### TUT-12 使用道具：解鎖床頭盒

```yaml
id: TUT-12
legacy_ref: TUT-07（後半）
pdf_ref: 教學 7
requires: [TUT-11]
target: [BOX_TUTORIAL.KEYHOLE, BOX_TUTORIAL.LOCK, BOX_TUTORIAL.LID]
action: [USE_ITEM, OPEN, OPEN]
uses: [KEY_TUTORIAL_BOX]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S0003
  function: InteractiveUnlocked（BI_CoreOBJ_InteractInterface，由 BP_FirstPersonCharacter.KEY Match with Current TA 呼叫）
  condition: 鑰匙 OBJSerialCode 與 KEY_TA 的 KEY_MatchCode 相符 → ShowNextTutorialStep
  entry: CALL
expected: 床頭盒解鎖並可打開
consumes: [KEY_TUTORIAL_BOX]
input_check: MANUAL
input: 左鍵長壓，從道具欄拖曳鑰匙到鎖上
status: VERIFIED
```

Timer = `None`。教學推進發生在鑰匙配對成功時，不需要等開鎖、開蓋。

### TUT-13 任務指引：取得翡流金與文件

```yaml
id: TUT-13
legacy_ref: TUT-08
pdf_ref: 教學 7
requires: [TUT-12]
target: [DISC_JADE, DOC_BOX_TUTORIAL]
action: [PICKUP, PICKUP]
completion:
  blueprint: /Game/Project/Core/GameSystem/BP_TutorialManager
  function: UpdatePickItemProgress（由 BP_K0002、BP_R0003 呼叫）
  condition: 拿取 [K0002, R0003] 全部 → ManualTimer >= 1.0
  entry: CALL
expected: 翡流金進入道具欄，文件加入閱讀介面
produces: [DISC_JADE, DOC_BOX_TUTORIAL]
status: VERIFIED
```

Timer = `Manual`。`K0002` 的 PIE 初始值為 `bCanTake = false`。

### TUT-14 任務指引：嵌入翡流金

```yaml
id: TUT-14
legacy_ref: TUT-09
pdf_ref: 教學 8
requires: [TUT-13]
target: [BOOKSHELF_WALL.DIAL, BOOKSHELF_WALL.DIAL]
action: [INSERT, ROTATE]
uses: [DISC_JADE]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S0004
  function: InteractiveUnlocked（翡流金配對成功時）
  condition: 配對成功 → ShowNextTutorialStep
  entry: CALL
expected: 圓盤順時針旋轉到位，露出內部文件
consumes: [DISC_JADE]
input_check: MANUAL
input: 從道具欄拖曳翡流金到圓盤；左鍵長壓拖曳旋轉
status: VERIFIED
```

Timer = `None`。進入此步驟時解鎖 `S0004`。教學在嵌入時就推進，之後的旋轉不是推進條件。

### TUT-15 任務指引：取得書櫃文件與大門玻片

```yaml
id: TUT-15
legacy_ref: TUT-10、TUT-11
pdf_ref: 教學 8、9
requires: [TUT-14]
target: [DOC_BOOKSHELF, BOOKSHELF_WALL.SLIDE_HOLDER_L, SLIDE_DOOR_A, BOOKSHELF_WALL.SLIDE_HOLDER_R, SLIDE_DOOR_B, BOOKSHELF_WALL]
action: [PICKUP, OPEN, PICKUP, OPEN, PICKUP, EXIT]
completion:
  blueprint: /Game/Project/Core/GameSystem/BP_TutorialManager
  function: UpdatePickItemProgress（由 BP_R0004、BP_G0001、BP_G0002 呼叫）
  condition: 拿取 [G0001, G0002, R0004] 全部 → ManualTimer >= 1.0
  entry: CALL
expected: 文件加入閱讀介面，兩片玻片進入道具欄（Data_GLASSunite）
produces: [DOC_BOOKSHELF, SLIDE_DOOR_A, SLIDE_DOOR_B]
input_check: MANUAL
input: 左鍵長壓拖曳拉出托盤；左鍵拿取
status: VERIFIED
```

Timer = `Manual`。`G0001`、`G0002` 的 PIE 初始值為 `bCanTake = false`。三者的拿取順序不受限：玻片要先把各自的托盤拉到定位才能拿取，與是否拿了文件無關；文件則在圓盤轉到位後可拿取（PIE，2026-12-25）。

### TUT-16 道具檢視：開啟道具介面

```yaml
id: TUT-16
legacy_ref: TUT-12（前半）
pdf_ref: 教學 10
requires: [TUT-15]
target: [UI_INVENTORY]
action: [OPEN]
completion:
  blueprint: /Game/Project/Core/GameSystem/BP_TutorialManager
  function: ReceiveUIInteract
  condition: CurrentStep == 16 且輸入 Tag 屬於 GamePlayTags_Collections
  entry: CALL
expected: 道具介面開啟後教學推進
input_check: MANUAL
input: E 開啟道具介面；Tab 切換分類；滾輪換頁（只有一頁時沒有反應）
status: VERIFIED
```

Timer = `None`。進入此步驟時加入 `IMC_TutorialItem`。

### TUT-17 道具檢視：關閉道具介面

```yaml
id: TUT-17
legacy_ref: TUT-12（後半）
pdf_ref: 教學 10
requires: [TUT-16]
target: [UI_INVENTORY]
action: [EXIT]
completion:
  blueprint: /Game/Project/Core/GameSystem/BP_TutorialManager
  function: ReceiveExitItemCollection（綁定 WBP_ItemCollection.OnExitItemCollection）
  condition: CurrentStep == 17 時關閉道具介面
  entry: CALL
expected: 道具介面關閉後教學推進
input_check: MANUAL
input: E、右鍵或 Esc 關閉；A／D 或左鍵點擊選取（A／D 到頁尾會跨頁）；滾輪依游標位置換頁或縮放；其他操作同調查介面
status: VERIFIED
```

Timer = `None`。

### TUT-18 任務指引：開啟教學大門

```yaml
id: TUT-18
legacy_ref: TUT-13
pdf_ref: 教學 11
requires: [TUT-17]
target: [DOOR_TUTORIAL.SLOT_LEFT, DOOR_TUTORIAL.SLOT_RIGHT]
action: [INSERT, INSERT]
uses: [SLIDE_DOOR_A, SLIDE_DOOR_B]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S0005
  function: Check Glass All Inserted（由左右槽位的 RefreshInsertedGLASS 呼叫）
  condition: bGlassLIsSet && bGlassRIsSet → ShowNextTutorialStep（CurrentStep 變為 19，觸發 EndTutor）＋ FilmComponent 轉場，結束時 FilmFinished → Open Door Directly
  entry: CALL
expected: 教學結束並進入黑幕轉場，全黑時大門全開；畫面亮起後玩家離開鎖定視角、恢復自由移動，可進入正式階段
consumes: [SLIDE_DOOR_A, SLIDE_DOOR_B]
input_check: MANUAL
input: 左鍵鎖定視角；從道具欄拖曳玻片到左右槽位
status: VERIFIED
```

Timer = `None`。進入此步驟時解鎖 `S0005`。兩片玻片嵌入後被設為 `bCanTake = false`，無法取回。

轉場由 `BP_S0005.FilmComponent`（`AC_FilmComponent`）處理（PIE，2026-12-26）：

- 開門運鏡尚未製作，目前 `BP_S0005.DoorOpenFilm` 為空，只做黑幕轉場。填入運鏡資產後會改為播放運鏡，可跳過。`Film_GoalDoorOpen` 保留給運鏡使用，暫代期間不會呼叫。
- 轉場開始時，`BP_TutorialManager.RemoveIMCfromFirstPerson` 會移除教學期間加入的 `IMC_Tutorial*`。
- `BP_GameHintManager` 的提示計時不在此時啟動；玩家走進正式階段時才啟動，大門也在此時關上。提示組別的推進見 `checkpoints.md`。

強制對應：`SLIDE_DOOR_A` → 左門、`SLIDE_DOOR_B` → 右門（開發人員確認）。錯放的情形見 `healthcheck.md` NEG-10。

### 新舊編號對照

| 新 ID | DT 標題 | Timer | 舊 ID |
|---|---|---|---|
| TUT-01 | 移動 | Auto | TUT-01 |
| TUT-02 | 遊戲互動 | Manual | TUT-02 |
| TUT-03 | 道具調查 | Auto | TUT-02 |
| TUT-04 | 退出/關閉 | None | TUT-02 |
| TUT-05 | 遊戲互動 | None | TUT-03 |
| TUT-06 | 任務指引 | Manual | TUT-04 |
| TUT-07 | 退出/關閉 | None | TUT-04 |
| TUT-08 | 閱讀 | None | TUT-05 |
| TUT-09 | 閱讀 | None | TUT-05 |
| TUT-10 | 任務指引 | Manual | TUT-06 |
| TUT-11 | 任務指引 | None | TUT-07 |
| TUT-12 | 使用道具 | None | TUT-07 |
| TUT-13 | 任務指引 | Manual | TUT-08 |
| TUT-14 | 任務指引 | None | TUT-09 |
| TUT-15 | 任務指引 | Manual | TUT-10、TUT-11 |
| TUT-16 | 道具檢視 | None | TUT-12 |
| TUT-17 | 道具檢視 | None | TUT-12 |
| TUT-18 | 任務指引 | None | TUT-13 |

## 3. 正式階段

### MAIN-01 取得蠟燭

```yaml
id: MAIN-01
pdf_ref: 正式 1
requires: [TUT-18]
target: [CANDLE]
action: [PICKUP]
completion:
  blueprint: /Game/ProjectDefault/FirstPerson/Blueprints/BP_FirstPersonCharacter
  function: ITEMDetach → BP_StudioManager.StoreITEM Data（關閉調查介面時才寫入）
  condition: Data_ITEM 含 K1001
  entry: INTERACT
expected: 蠟燭進入道具欄
produces: [CANDLE]
status: VERIFIED
```

### MAIN-02 取得隕石

```yaml
id: MAIN-02
pdf_ref: 正式 1
requires: [TUT-18]
target: [METEORITE]
action: [PICKUP]
completion:
  blueprint: /Game/ProjectDefault/FirstPerson/Blueprints/BP_FirstPersonCharacter
  function: ITEMDetach → BP_StudioManager.StoreITEM Data（關閉調查介面時才寫入）
  condition: Data_ITEM 含 E1001
  entry: INTERACT
expected: 隕石進入道具欄
produces: [METEORITE]
status: VERIFIED
```

### MAIN-03 取得金塊

```yaml
id: MAIN-03
pdf_ref: 正式 1
requires: [TUT-18]
target: [GOLD_BAR]
action: [PICKUP]
completion:
  blueprint: /Game/ProjectDefault/FirstPerson/Blueprints/BP_FirstPersonCharacter
  function: ITEMDetach → BP_StudioManager.StoreITEM Data（關閉調查介面時才寫入）
  condition: Data_ITEM 含 K1005
  entry: INTERACT
expected: 金塊進入道具欄
produces: [GOLD_BAR]
status: VERIFIED
```

### MAIN-04 取得酒瓶

```yaml
id: MAIN-04
pdf_ref: 正式 1
requires: [TUT-18]
target: [CABINET_WINE.DOORS, WINE_BOTTLE]
action: [OPEN, PICKUP]
completion:
  blueprint: /Game/ProjectDefault/FirstPerson/Blueprints/BP_FirstPersonCharacter
  function: ITEMDetach → BP_StudioManager.StoreITEM Data（關閉調查介面時才寫入）
  condition: Data_ITEM 含 E1002
  entry: INTERACT
expected: 酒瓶進入道具欄
produces: [WINE_BOTTLE]
status: VERIFIED
```

### MAIN-05 取得煤炭

```yaml
id: MAIN-05
pdf_ref: 正式 1
requires: [TUT-18]
target: [COAL]
action: [PICKUP]
completion:
  blueprint: /Game/ProjectDefault/FirstPerson/Blueprints/BP_FirstPersonCharacter
  function: ITEMDetach → BP_StudioManager.StoreITEM Data（關閉調查介面時才寫入）
  condition: Data_ITEM 含 E1003
  entry: INTERACT
expected: 煤炭進入道具欄
produces: [COAL]
status: VERIFIED
```

### MAIN-06 點燃提取器燭台

```yaml
id: MAIN-06
pdf_ref: 正式 2
requires: [MAIN-01]
target: [EXTRACTOR.CANDLESTICK, EXTRACTOR.CANDLESTICK]
action: [FOCUS, USE_ITEM]
uses: [CANDLE]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9008
  function: InteractiveUnlocked
  condition: bCandleIsSet = true，且 K1001 已從 Data_ITEM 移除
  entry: INTERACT
expected: 燭台點燃，提取器可使用
consumes: [CANDLE]
status: VERIFIED
```

`CANDLE` 為 `K` 類，正確使用後消耗。點燃後會播放運鏡，可跳過（PIE，2026-12-26）。

### MAIN-07 提取隕石玻片

```yaml
id: MAIN-07
pdf_ref: 正式 3
requires: [MAIN-02, MAIN-06]
constraints: [EXTRACTOR.PLATFORM 是空的, EXTRACTOR.OUTPUT 沒有未取出的玻片]
target: [EXTRACTOR.PLATFORM, EXTRACTOR.SWITCH, EXTRACTOR.OUTPUT]
action: [INSERT, PRESS, PICKUP]
uses: [METEORITE]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9008
  function: Check Extract Request
  condition: Data_GLASSunite 含 SplineTotem = BP_Sp1001_Fire 的單片玻片（ThisOBJtype 為 GLASSBASE）
  entry: INTERACT
expected: 取得隕石玻片（三角）
produces: [SLIDE_METEORITE]
status: VERIFIED
```

提取運鏡可跳過；播放與跳過由 `BP_S9008.FilmComponent`（`AC_FilmComponent`）處理。原物件為 `E` 類，提取後不消耗，但會留在平台上，要先拿回道具欄，才能放下一個物件；MAIN-08、09、15 相同（PIE，2026-12-25）。

### MAIN-08 提取煤炭玻片

```yaml
id: MAIN-08
pdf_ref: 正式 3（PDF 寫為金塊）
requires: [MAIN-05, MAIN-06]
constraints: [EXTRACTOR.PLATFORM 是空的, EXTRACTOR.OUTPUT 沒有未取出的玻片]
target: [EXTRACTOR.PLATFORM, EXTRACTOR.SWITCH, EXTRACTOR.OUTPUT]
action: [INSERT, PRESS, PICKUP]
uses: [COAL]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9008
  function: Check Extract Request
  condition: Data_GLASSunite 含 SplineTotem = BP_Sp1003_Fuel 的單片玻片（ThisOBJtype 為 GLASSBASE）
  entry: INTERACT
expected: 取得煤炭玻片（飛鏢）
produces: [SLIDE_COAL]
status: VERIFIED
```

### MAIN-09 提取酒瓶玻片

```yaml
id: MAIN-09
pdf_ref: 正式 3
requires: [MAIN-04, MAIN-06]
constraints: [EXTRACTOR.PLATFORM 是空的, EXTRACTOR.OUTPUT 沒有未取出的玻片]
target: [EXTRACTOR.PLATFORM, EXTRACTOR.SWITCH, EXTRACTOR.OUTPUT]
action: [INSERT, PRESS, PICKUP]
uses: [WINE_BOTTLE]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9008
  function: Check Extract Request
  condition: Data_GLASSunite 含 SplineTotem = BP_Sp1002_Catalyst 的單片玻片（ThisOBJtype 為 GLASSBASE）
  entry: INTERACT
expected: 取得酒瓶玻片（五圈）
produces: [SLIDE_WINE]
status: VERIFIED
```

### MAIN-10 放入金塊

```yaml
id: MAIN-10
pdf_ref: 正式 4
requires: [MAIN-03]
constraints: [FURNACE.TOP 是空的]
target: [FURNACE.TOP]
action: [INSERT]
uses: [GOLD_BAR]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S1006
  function: InteractiveUnlocked
  condition: DoorProgress = 0 時 bLiquidIsSet = true，且 K1005 已從 Data_ITEM 移除
  entry: INTERACT
expected: 金塊位於鎔鑄器頂部
consumes: [GOLD_BAR]
status: VERIFIED
```

### MAIN-11 調整隕石玻片（製作金幣）

```yaml
id: MAIN-11
pdf_ref: 正式 5
requires: [MAIN-07]
target: [CALCULATOR.DRAWER_HANDLE, CALCULATOR.DRAWER, CALCULATOR.SLIDE_DRAWER, CALCULATOR]
action: [OPEN, OPEN, INSERT, ADJUST]
uses: [SLIDE_METEORITE]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9002
  function: CollectGLASSCodeFromEachFunc（從 BP_S9001 取出玻片時呼叫）
  condition: SplineTotem = BP_Sp1001_Fire 的玻片取回道具欄，且四個 Code_* 都在 SOL-01 的可接受值內
  entry: INTERACT
expected: 圖形符合 SOL-01
status: VERIFIED
```

解答見 SOL-01。調整完成後取回玻片。

### MAIN-12 隕石玻片置入鎔鑄器

```yaml
id: MAIN-12
pdf_ref: 正式 6
requires: [MAIN-11]
target: [FURNACE.SLOT_COIN]
action: [INSERT]
uses: [SLIDE_METEORITE]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S1006
  function: Fusion Start Check Match Code(true)
  condition: bCoinSideGlassIsSet = true 且 bGlassCodeIsMatch = true（兩側共用，須在該側視角內讀取）
  entry: INTERACT
expected: 玻片位於金幣凹槽
consumes: [SLIDE_METEORITE]
status: VERIFIED
```

### MAIN-13 鎔鑄金幣與鑰匙

```yaml
id: MAIN-13
pdf_ref: 正式 7
requires: [MAIN-10, MAIN-12]
target: [FURNACE.PRESS_TOP, FURNACE.BUTTON_COIN, FURNACE.DOOR_COIN, COIN, KEY_AMPOULE_BOX]
action: [PULL, PRESS, OPEN, PICKUP, PICKUP]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S1006
  function: CheckState-Button Coin → FusionDoorUnlock(true)
  condition: DoorProgress >= 1，且 Data_ITEM 含 E1004、K1003
  entry: INTERACT
expected: 金幣與鑰匙解鎖並進入道具欄
produces: [COIN, KEY_AMPOULE_BOX]
status: VERIFIED
```

PRESS_TOP 向下壓。`COIN`、`KEY_AMPOULE_BOX` 在場景初始化時已以 Child Actor 存在，此步驟只是解鎖取得，不是生成。

### MAIN-14 取得安剖瓶

```yaml
id: MAIN-14
pdf_ref: 正式 8
requires: [MAIN-13]
target: [BOX_AMPOULE, BOX_AMPOULE.KEYHOLE, BOX_AMPOULE.LOCK, BOX_AMPOULE.LID, AMPOULE]
action: [FOCUS, USE_ITEM, OPEN, OPEN, PICKUP]
uses: [KEY_AMPOULE_BOX]
completion:
  blueprint: /Game/ProjectDefault/FirstPerson/Blueprints/BP_FirstPersonCharacter
  function: ITEMDetach → BP_StudioManager.StoreITEM Data（關閉調查介面時才寫入）
  condition: Data_ITEM 含 K1006，且 K1003 已移除
  entry: INTERACT
expected: 安剖瓶進入道具欄
consumes: [KEY_AMPOULE_BOX]
produces: [AMPOULE]
status: VERIFIED
```

### MAIN-15 提取金幣玻片

```yaml
id: MAIN-15
pdf_ref: 正式 9
requires: [MAIN-13, MAIN-06]
constraints: [EXTRACTOR.PLATFORM 是空的, EXTRACTOR.OUTPUT 沒有未取出的玻片]
target: [EXTRACTOR.PLATFORM, EXTRACTOR.SWITCH, EXTRACTOR.OUTPUT]
action: [INSERT, PRESS, PICKUP]
uses: [COIN]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9008
  function: Check Extract Request
  condition: Data_GLASSunite 含 SplineTotem = BP_Sp1004_Sun 的單片玻片（ThisOBJtype 為 GLASSBASE）
  entry: INTERACT
expected: 取得金幣玻片（小圓）
produces: [SLIDE_COIN]
status: VERIFIED
```

### MAIN-16 調整煤炭玻片（製作顯影玻片）

```yaml
id: MAIN-16
pdf_ref: 正式 10
requires: [MAIN-08]
target: [CALCULATOR.DRAWER_HANDLE, CALCULATOR.DRAWER, CALCULATOR.SLIDE_DRAWER, CALCULATOR]
action: [OPEN, OPEN, INSERT, ADJUST]
uses: [SLIDE_COAL]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9002
  function: CollectGLASSCodeFromEachFunc（從 BP_S9001 取出玻片時呼叫）
  condition: SplineTotem = BP_Sp1003_Fuel 的玻片取回道具欄，且四個 Code_* 都在 SOL-02 的可接受值內
  entry: INTERACT
expected: 圖形符合 SOL-02
status: VERIFIED
```

解答見 SOL-02。調整完成後取回玻片。

### MAIN-17 調整金幣玻片（製作顯影玻片）

```yaml
id: MAIN-17
pdf_ref: 正式 10
requires: [MAIN-15]
target: [CALCULATOR.DRAWER_HANDLE, CALCULATOR.DRAWER, CALCULATOR.SLIDE_DRAWER, CALCULATOR]
action: [OPEN, OPEN, INSERT, ADJUST]
uses: [SLIDE_COIN]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9002
  function: CollectGLASSCodeFromEachFunc（從 BP_S9001 取出玻片時呼叫）
  condition: SplineTotem = BP_Sp1004_Sun 的玻片取回道具欄，且四個 Code_* 都在 SOL-03 的可接受值內
  entry: INTERACT
expected: 圖形符合 SOL-03
status: VERIFIED
```

解答見 SOL-03。調整完成後取回玻片。

### MAIN-18 合成煤炭與金幣玻片

```yaml
id: MAIN-18
pdf_ref: 正式 11
requires: [MAIN-16, MAIN-17]
constraints: [CALCULATOR.COMBINE_SLOT_LEFT 與 RIGHT 是空的, CALCULATOR.COMBINE_OUTPUT 沒有未取出的玻片]
target: [CALCULATOR.COMBINE_SLOT_LEFT, CALCULATOR.COMBINE_SLOT_RIGHT, CALCULATOR.COMBINE_HANDLE, CALCULATOR.COMBINE_OUTPUT]
action: [INSERT, INSERT, PULL, PICKUP]
uses: [SLIDE_COAL, SLIDE_COIN]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9001
  function: MixGlassMerge
  condition: Data_GLASSunite 含一片 GlassValue 為 2 筆（Fuel、Sun）的玻片
  entry: INTERACT
expected: 取得煤炭金幣合成玻片
produces: [SLIDE_COAL_COIN]
status: VERIFIED
```

手把向上推。原片不消耗，合成後仍留在 `COMBINE_SLOT_LEFT`／`RIGHT`，需取回道具欄供 MAIN-26、27 使用（OPEN-02）。左右放置不影響結果：合成玻片依序串接左、右的 `GlassValue`，鎔鑄器與驗證器比對時不看順序（OPEN-05）。

### MAIN-19 放入安剖瓶

```yaml
id: MAIN-19
pdf_ref: 正式 12
requires: [MAIN-14]
constraints: [FURNACE.TOP 是空的]
target: [FURNACE.TOP]
action: [INSERT]
uses: [AMPOULE]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S1006
  function: InteractiveUnlocked → AmpouleStartPour
  condition: DoorProgress = 1 時 bLiquidIsSet = true，且 K1006 已從 Data_ITEM 移除
  entry: INTERACT
expected: 安剖瓶內容物位於鎔鑄器頂部
consumes: [AMPOULE]
status: VERIFIED
```

### MAIN-20 合成玻片置入鎔鑄器

```yaml
id: MAIN-20
pdf_ref: 正式 13
requires: [MAIN-18]
constraints: [FURNACE.PRESS_TOP 在上方]
target: [FURNACE.SLOT_PROJ]
action: [INSERT]
uses: [SLIDE_COAL_COIN]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S1006
  function: Fusion Start Check Match Code(false)
  condition: bProjSideGlassIsSet = true 且 bGlassCodeIsMatch = true（兩側共用，須在該側視角內讀取）
  entry: INTERACT
expected: 玻片位於顯影凹槽
consumes: [SLIDE_COAL_COIN]
status: VERIFIED
```

MAIN-13 後 `FURNACE.PRESS_TOP` 停在下方，需先拉回上方才能放入玻片。拉回後在同一視角內即可放入，不必離開再進入（開發人員確認，2026-12-25；`BP_S1006` 已修正）。

### MAIN-21 取回隕石玻片

```yaml
id: MAIN-21
pdf_ref: 正式 14 註記
requires: [MAIN-13]
constraints: [FURNACE.PRESS_TOP 在上方]
target: [FURNACE.SLOT_COIN]
action: [PICKUP]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S1006
  function: PickOutGLASS（由 CoinNotch 執行）
  condition: CoinNotch.REF_InsertedGLASS 為空，且 Data_GLASSunite 含 SplineTotem = BP_Sp1001_Fire 的單片玻片（ThisOBJtype 為 GLASSBASE）
  entry: INTERACT
expected: 金幣凹槽清空，隕石玻片回到道具欄
produces: [SLIDE_METEORITE]
status: VERIFIED
```

PDF 未列為獨立步驟，由註記「另一側的玻片未取出則無法完成」拆出。
該註記與專案設計不符：金幣側玻片未取出時，仍可鎔鑄顯影玻片（MAIN-22），屬於合理設計（開發人員確認，2026-12-25）。本步驟只是為了取回隕石玻片供 MAIN-24 使用，不是 MAIN-22 的前置條件。

### MAIN-22 鎔鑄顯影玻片

```yaml
id: MAIN-22
pdf_ref: 正式 14
requires: [MAIN-19, MAIN-20]
target: [FURNACE.PRESS_TOP, FURNACE.BUTTON_PROJ, FURNACE.DOOR_PROJ, SLIDE_DEVELOP]
action: [PULL, PRESS, OPEN, PICKUP]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S1006
  function: CheckState-Button Proj → FusionDoorUnlock(false)
  condition: DoorProgress = 2，且 Data_ITEM 含 K1004
  entry: INTERACT
expected: 取得顯影玻片
produces: [SLIDE_DEVELOP]
status: VERIFIED
```

PRESS_TOP 向下壓。

### MAIN-23 顯示最終圖形

```yaml
id: MAIN-23
pdf_ref: 正式 15
requires: [MAIN-22]
target: [CALCULATOR.DEVELOP_COVER, CALCULATOR.DEVELOP_SLOT]
action: [OPEN, INSERT]
uses: [SLIDE_DEVELOP]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9001
  function: InteractiveUnlocked → BP_Sp1099_ProjAns.SwitchProjAnsVisibility(true)
  condition: K1004 已從 Data_ITEM 移除，且螢幕顯示最終圖形
  entry: INTERACT
expected: 螢幕顯示最終圖形
consumes: [SLIDE_DEVELOP]
status: VERIFIED
```

扇形蓋向下打開。顯影玻片可嵌入已實測；螢幕上的圖形沒有專用的狀態變數，尚未截圖確認，健檢時以畫面確認。

### 最終玻片的目標（MAIN-24～30）

這一段的目標只有一個：做出一片 `GlassValue` 符合 SOL-04～07 的玻片，四筆（`Fire`、`Catalyst`、`Fuel`、`Sun`）各一筆，不多不少。
MAIN-24～30 是**建議路徑**，不是唯一解。以其他順序或組合做出符合的玻片，同樣視為完成 MAIN-30（開發人員確認，2026-12-25）。

- 判定只看 `GlassValue` 的內容，不看合成順序、左右位置、`OBJSerialCode` 或 `InheritLayer`。
- 已實測的其他路徑：不重新調整煤炭、金幣玻片，直接以 `SLIDE_COAL_COIN`（MAIN-18）代替 `SLIDE_PAIR_2`，略過 MAIN-26、27、29，可以通關。
- 筆數不是四筆，或同一來源重複，都不會通過驗證器。
- 健檢以建議路徑執行 L1；其他路徑見 `healthcheck.md` 的 ORD-07、08。

### MAIN-24 最終調整：隕石玻片

```yaml
id: MAIN-24
pdf_ref: 正式 16
requires: [MAIN-21]
soft_requires: [MAIN-23]
target: [CALCULATOR.DRAWER_HANDLE, CALCULATOR.DRAWER, CALCULATOR.SLIDE_DRAWER, CALCULATOR]
action: [OPEN, OPEN, INSERT, ADJUST]
uses: [SLIDE_METEORITE]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9002
  function: CollectGLASSCodeFromEachFunc（從 BP_S9001 取出玻片時呼叫）
  condition: SplineTotem = BP_Sp1001_Fire 的玻片取回道具欄，且四個 Code_* 都在 SOL-04 的可接受值內
  entry: INTERACT
expected: 圖形與最終圖形的三角部分重合
status: VERIFIED
```

解答見 SOL-04。

### MAIN-25 最終調整：酒瓶玻片

```yaml
id: MAIN-25
pdf_ref: 正式 16
requires: [MAIN-09]
soft_requires: [MAIN-23]
target: [CALCULATOR.DRAWER_HANDLE, CALCULATOR.DRAWER, CALCULATOR.SLIDE_DRAWER, CALCULATOR]
action: [OPEN, OPEN, INSERT, ADJUST]
uses: [SLIDE_WINE]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9002
  function: CollectGLASSCodeFromEachFunc（從 BP_S9001 取出玻片時呼叫）
  condition: SplineTotem = BP_Sp1002_Catalyst 的玻片取回道具欄，且四個 Code_* 都在 SOL-05 的可接受值內
  entry: INTERACT
expected: 圖形與最終圖形的五圈部分重合
status: VERIFIED
```

解答見 SOL-05。

### MAIN-26 最終調整：煤炭玻片

```yaml
id: MAIN-26
pdf_ref: 正式 16
requires: [MAIN-22]
soft_requires: [MAIN-23]
target: [CALCULATOR.DRAWER_HANDLE, CALCULATOR.DRAWER, CALCULATOR.SLIDE_DRAWER, CALCULATOR]
action: [OPEN, OPEN, INSERT, ADJUST]
uses: [SLIDE_COAL]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9002
  function: CollectGLASSCodeFromEachFunc（從 BP_S9001 取出玻片時呼叫）
  condition: SplineTotem = BP_Sp1003_Fuel 的玻片取回道具欄，且四個 Code_* 都在 SOL-06 的可接受值內；沿用 MAIN-16 的玻片時，直接視為完成
  entry: INTERACT
expected: 圖形與最終圖形的飛鏢部分重合
status: VERIFIED
```

解答見 SOL-06，與 MAIN-16（SOL-02）相同。本步驟仍是必要步驟，但接受玩家直接沿用 MAIN-16 調整好的玻片，不必重新調整（開發人員確認，2026-12-25；PIE 實測可通關）。

### MAIN-27 最終調整：金幣玻片

```yaml
id: MAIN-27
pdf_ref: 正式 16
requires: [MAIN-22]
soft_requires: [MAIN-23]
target: [CALCULATOR.DRAWER_HANDLE, CALCULATOR.DRAWER, CALCULATOR.SLIDE_DRAWER, CALCULATOR]
action: [OPEN, OPEN, INSERT, ADJUST]
uses: [SLIDE_COIN]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9002
  function: CollectGLASSCodeFromEachFunc（從 BP_S9001 取出玻片時呼叫）
  condition: SplineTotem = BP_Sp1004_Sun 的玻片取回道具欄，且四個 Code_* 都在 SOL-07 的可接受值內；沿用 MAIN-17 的玻片時，直接視為完成
  entry: INTERACT
expected: 圖形與最終圖形的小圓部分重合
status: VERIFIED
```

解答見 SOL-07，與 MAIN-17（SOL-03）相同。本步驟仍是必要步驟，但接受玩家直接沿用 MAIN-17 調整好的玻片，不必重新調整（開發人員確認，2026-12-25；PIE 實測可通關）。

### MAIN-28 最終合成：第一組

```yaml
id: MAIN-28
pdf_ref: 正式 17
requires: [MAIN-24, MAIN-25]
constraints: [CALCULATOR.COMBINE_SLOT_LEFT 與 RIGHT 是空的, CALCULATOR.COMBINE_OUTPUT 沒有未取出的玻片]
target: [CALCULATOR.COMBINE_SLOT_LEFT, CALCULATOR.COMBINE_SLOT_RIGHT, CALCULATOR.COMBINE_HANDLE, CALCULATOR.COMBINE_OUTPUT]
action: [INSERT, INSERT, PULL, PICKUP]
uses: [SLIDE_METEORITE, SLIDE_WINE]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9001
  function: MixGlassMerge
  condition: Data_GLASSunite 含一片 GlassValue 為 2 筆的合成玻片（建議路徑為 Fire、Catalyst）
  entry: INTERACT
expected: 取得第一組合成玻片
produces: [SLIDE_PAIR_1]
status: VERIFIED
```

配對與左右順序沒有限制，此處只是其中一種組合（OPEN-05）。原片不消耗，仍留在合成槽（OPEN-02），下一次合成前要先取回。

### MAIN-29 最終合成：第二組

```yaml
id: MAIN-29
pdf_ref: 正式 17
requires: [MAIN-26, MAIN-27]
constraints: [CALCULATOR.COMBINE_SLOT_LEFT 與 RIGHT 是空的, CALCULATOR.COMBINE_OUTPUT 沒有未取出的玻片]
target: [CALCULATOR.COMBINE_SLOT_LEFT, CALCULATOR.COMBINE_SLOT_RIGHT, CALCULATOR.COMBINE_HANDLE, CALCULATOR.COMBINE_OUTPUT]
action: [INSERT, INSERT, PULL, PICKUP]
uses: [SLIDE_COAL, SLIDE_COIN]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9001
  function: MixGlassMerge
  condition: Data_GLASSunite 含一片 GlassValue 為 2 筆的合成玻片（建議路徑為 Fuel、Sun）；可用 MAIN-18 的玻片代替
  entry: INTERACT
expected: 取得第二組合成玻片
produces: [SLIDE_PAIR_2]
status: VERIFIED
```

配對與左右順序沒有限制，此處只是其中一種組合（OPEN-05）。原片不消耗，仍留在合成槽（OPEN-02），下一次合成前要先取回。

### MAIN-30 最終合成：最終玻片

```yaml
id: MAIN-30
pdf_ref: 正式 17
requires: [MAIN-28, MAIN-29]
constraints: [CALCULATOR.COMBINE_SLOT_LEFT 與 RIGHT 是空的, CALCULATOR.COMBINE_OUTPUT 沒有未取出的玻片]
target: [CALCULATOR.COMBINE_SLOT_LEFT, CALCULATOR.COMBINE_SLOT_RIGHT, CALCULATOR.COMBINE_HANDLE, CALCULATOR.COMBINE_OUTPUT]
action: [INSERT, INSERT, PULL, PICKUP]
uses: [SLIDE_PAIR_1, SLIDE_PAIR_2]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9001
  function: MixGlassMerge
  condition: Data_GLASSunite 含一片 GlassValue 正好 4 筆、來源各一，且全部符合 SOL-04～07 的玻片；不看順序與 OBJSerialCode。成立時，MAIN-24～29 一併視為完成
  entry: INTERACT
expected: 取得最終玻片
produces: [SLIDE_FINAL]
status: VERIFIED
```

### MAIN-31 置入驗證器

```yaml
id: MAIN-31
pdf_ref: 正式 18
requires: [MAIN-30]
target: [VERIFIER.SLOT]
action: [INSERT]
uses: [SLIDE_FINAL]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9009
  function: Certify Start Check Match Code
  condition: bGlassCodeIsMatch = true（放入玻片時就會判定，不必拉手把）
  entry: INTERACT
expected: 最終玻片位於驗證器
consumes: [SLIDE_FINAL]
status: VERIFIED
```

### MAIN-32 驗證並通關

```yaml
id: MAIN-32
pdf_ref: 正式 18
requires: [MAIN-31]
target: [VERIFIER.HANDLE, DOOR_EXIT]
action: [PULL, MOVE]
completion:
  blueprint: /Game/Project/BluePrints/InteractOBJ/BP_S9009
  function: Check_CreateFinalItemRequest（通關畫面由 BP_S1004.StageCompleteTA 觸發）
  condition: bFinalItemIsCreate = true，且 WBP_Stage1Clear 顯示
  entry: INTERACT
expected: 驗證成功，產出最終物件；運鏡（約 45 秒，可跳過）播放到約 40 秒時出口雙門自動開啟，跳過時雙門直接全開；走過出口即顯示「關卡完成」畫面（WBP_Stage1Clear）
status: VERIFIED
```

手把向下拉。運鏡的播放與跳過由 `BP_S9009.FilmComponent`（`AC_FilmComponent`）處理（PIE，2026-12-26）。出口不需要手動開門；走過 `BP_S1004.StageCompleteTA` 時觸發通關畫面（PIE，2026-12-25）。運鏡結束或跳過後會自動退出 Zoom In，與 `BP_S0005` 相同（PIE，2027-01-01）。

## 4. 計算器解答

- 目標值全部由開發人員填入，不從截圖估算。
- 「可接受解數量」以專案的解答陣列為準（開發人員確認，2026-12-25）；PDF 的紅框可能只標出最快的組合，不作為依據。
- 多組可接受的值以 `|` 分隔；`任意` 代表該機關不影響結果。

**實作（2026-12-24 依 PIE 查證，取代原「`BP_S9002` 統一管理」的說法）**

- 數值不存在 `BP_S9002`，而是存在置入計算器的玻片上：`BP_GLASSItem.ThisGlass.GlassValue[0]`（`ST_GlassValue`）。`BP_S9002` 只持有四個機關的參照（`REF_MixerMove`／`REF_MixerTurn`／`REF_MixerMirror`／`REF_MixerScale`），在置入時用 `Assign GLASSCode to Each Func` 把玻片的值發給各機關，取出時用 `CollectGLASSCodeFromEachFunc` 把各機關的 `InsertedGLASSUnits` 寫回玻片。
- 各機關把把手位置吸附到最近的刻度，數值是刻度的整數索引，所以容許誤差為 0（比對時要完全相等）。

| 機關 | BP（Child Actor） | 對應變數（`GlassValue[*].…`） | 值域 | 換算 |
|---|---|---|---|---|
| `CALCULATOR.RAIL` | `BP_S9003`（`CA_SM_Mixer_Move`） | `Code_Distance` | 0～6 | = `BP_S9003.InsertedGLASSUnits`；`Units` = 把手相對 X −40.8／−28.0／−15.2／−2.4／10.4／23.2／36.0 |
| `CALCULATOR.DIAL` | `BP_S9004`（`CA_SM_Mixer_Turn`） | `Code_Rotate` | 0～5 | = `BP_S9004.InsertedGLASSUnits`；`Units` = 0°／60°／120°／180°／240°／300° |
| `CALCULATOR.TURNTABLE` | `BP_S9005`（`CA_SM_Mixer_Mirror`） | `Code_Expand` | 1～6 | = `BP_S9005.InsertedGLASSUnits + 1`；`Units` = 0°／60°／…／300° |
| `CALCULATOR.RINGS` | `BP_S9006`（`CA_SM_Mixer_Scale`） | `Code_Scale` | 0～6 | = `BP_S9006.InsertedGLASSUnits`；`Units` = 把手相對 X 1.65／5.6／7.6／9.5／11.3／13.2／15.2 |

- 比對方式：解答存放在 `ST_GlassMatchCode` 陣列（每個欄位是可接受值的整數陣列）。鎔鑄器以 `BP_S1006.Fusion Start Check Match Code` 比對，驗證器 `BP_S9009` 使用相同的 `Certify_*` 邏輯：玻片的 `GlassValue` 筆數必須等於解答筆數，每一筆依 `SplineTotem` 找到同來源、尚未配對的解答，四個欄位都要落在可接受值內。比對不依賴 `GlassValue` 的順序。
- 解答來源：SOL-01 = `BP_S1006.GlassMatchCode_Coin`；SOL-02、03 = `BP_S1006.GlassMatchCode_Proj`；SOL-04～07 = `BP_S9009.GlassMatchCode`。
- 下表目標值是 PIE 讀到的專案值，是索引，不是角度或距離。「可接受解數量」是專案接受的值的個數。

### SOL-01 隕石玻片：製作金幣

用於 MAIN-11。解答來源：`BP_S1006.GlassMatchCode_Coin`（`Match_Spline = BP_Sp1001_Fire`）。

| 機關 | 可接受解數量 | 目標值 | 容許誤差 | 對應變數 |
|---|---|---|---|---|
| `CALCULATOR.RAIL` | 1 | `2` | 0 | `Code_Distance` |
| `CALCULATOR.DIAL` | 3 | `1\|3\|5` | 0 | `Code_Rotate` |
| `CALCULATOR.TURNTABLE` | 1 | `4` | 0 | `Code_Expand` |
| `CALCULATOR.RINGS` | 2 | `2\|3` | 0 | `Code_Scale` |

RINGS：PDF 只標 1 個，以專案的 2 個為準。

### SOL-02 煤炭玻片：製作顯影玻片

用於 MAIN-16。解答來源：`BP_S1006.GlassMatchCode_Proj[0]`（`Match_Spline = BP_Sp1003_Fuel`）。

| 機關 | 可接受解數量 | 目標值 | 容許誤差 | 對應變數 |
|---|---|---|---|---|
| `CALCULATOR.RAIL` | 1 | `0` | 0 | `Code_Distance` |
| `CALCULATOR.DIAL` | 任意 | 任意（`0`～`5` 全部接受） | — | `Code_Rotate` |
| `CALCULATOR.TURNTABLE` | 2 | `2\|6` | 0 | `Code_Expand` |
| `CALCULATOR.RINGS` | 1 | `5` | 0 | `Code_Scale` |

DIAL：PDF 標 3 個，以專案的「任意」為準。TURNTABLE：PDF 標 1 個，以專案的 2 個為準。

### SOL-03 金幣玻片：製作顯影玻片

用於 MAIN-17。解答來源：`BP_S1006.GlassMatchCode_Proj[1]`（`Match_Spline = BP_Sp1004_Sun`）。

| 機關 | 可接受解數量 | 目標值 | 容許誤差 | 對應變數 |
|---|---|---|---|---|
| `CALCULATOR.RAIL` | 1 | `3` | 0 | `Code_Distance` |
| `CALCULATOR.DIAL` | 任意 | 任意（`0`～`5` 全部接受） | — | `Code_Rotate` |
| `CALCULATOR.TURNTABLE` | 1 | `6` | 0 | `Code_Expand` |
| `CALCULATOR.RINGS` | 1 | `0` | 0 | `Code_Scale` |

鎔鑄器的顯影配方要求置入的玻片 `GlassValue` 正好 2 筆（Fuel＋Sun），也就是 MAIN-18 的合成玻片。

### SOL-04 隕石玻片：最終圖形

用於 MAIN-24。解答來源：`BP_S9009.GlassMatchCode[0]`（`BP_Sp1001_Fire`）。

| 機關 | 可接受解數量 | 目標值 | 容許誤差 | 對應變數 |
|---|---|---|---|---|
| `CALCULATOR.RAIL` | 1 | `0` | 0 | `Code_Distance` |
| `CALCULATOR.DIAL` | 3 | `0\|2\|4` | 0 | `Code_Rotate` |
| `CALCULATOR.TURNTABLE` | 1 | `1` | 0 | `Code_Expand` |
| `CALCULATOR.RINGS` | 1 | `6` | 0 | `Code_Scale` |

### SOL-05 酒瓶玻片：最終圖形

用於 MAIN-25。解答來源：`BP_S9009.GlassMatchCode[1]`（`BP_Sp1002_Catalyst`）。

| 機關 | 可接受解數量 | 目標值 | 容許誤差 | 對應變數 |
|---|---|---|---|---|
| `CALCULATOR.RAIL` | 1 | `0` | 0 | `Code_Distance` |
| `CALCULATOR.DIAL` | 2 | `0\|3` | 0 | `Code_Rotate` |
| `CALCULATOR.TURNTABLE` | 1 | `1` | 0 | `Code_Expand` |
| `CALCULATOR.RINGS` | 1 | `5` | 0 | `Code_Scale` |

DIAL：PDF 標 3 個，以專案的 2 個為準。

### SOL-06 煤炭玻片：最終圖形

用於 MAIN-26。PDF 沒有提供對應截圖；依 OPEN-04 沿用 SOL-02。解答來源：`BP_S9009.GlassMatchCode[2]`（`BP_Sp1003_Fuel`），數值與 SOL-02 完全相同。

| 機關 | 可接受解數量 | 目標值 | 容許誤差 | 對應變數 |
|---|---|---|---|---|
| `CALCULATOR.RAIL` | 1 | `0` | 0 | `Code_Distance` |
| `CALCULATOR.DIAL` | 任意 | 任意（`0`～`5` 全部接受） | — | `Code_Rotate` |
| `CALCULATOR.TURNTABLE` | 2 | `2\|6` | 0 | `Code_Expand` |
| `CALCULATOR.RINGS` | 1 | `5` | 0 | `Code_Scale` |


### SOL-07 金幣玻片：最終圖形

用於 MAIN-27。PDF 沒有提供對應截圖；依 OPEN-04 沿用 SOL-03。解答來源：`BP_S9009.GlassMatchCode[3]`（`BP_Sp1004_Sun`），數值與 SOL-03 完全相同。

| 機關 | 可接受解數量 | 目標值 | 容許誤差 | 對應變數 |
|---|---|---|---|---|
| `CALCULATOR.RAIL` | 1 | `3` | 0 | `Code_Distance` |
| `CALCULATOR.DIAL` | 任意 | 任意（`0`～`5` 全部接受） | — | `Code_Rotate` |
| `CALCULATOR.TURNTABLE` | 1 | `6` | 0 | `Code_Expand` |
| `CALCULATOR.RINGS` | 1 | `0` | 0 | `Code_Scale` |


## 5. 未決問題

「線索」是 PDF 截圖中的跡象，不是結論。由專案實作或開發人員確認後，填入結論並更新相關步驟。

| ID | 問題 | 線索 | 影響步驟 | 結論 |
|---|---|---|---|---|
| OPEN-01 | 正式步驟 3 寫提取「隕石／金塊／酒瓶」，但後續使用的是煤炭玻片，全文沒有提取煤炭的步驟。「金塊」是否應為「煤炭」？ | 步驟 4 的道具欄仍有金塊、沒有煤炭；步驟 10 可見的四片玻片中，沒有金塊玻片 | MAIN-08 | 已關閉：PDF 正式步驟 3 的「金塊」為誤植，正確為「煤炭」。MAIN-08 提取的是 `COAL`（開發人員確認，2026-12-24） |
| OPEN-02 | 煤炭與金幣玻片在 MAIN-18 合成後，為何能在步驟 16 再次分別調整？保留原片、可拆解，或需重新提取？ | 步驟 16 的道具欄中，兩片以獨立玻片出現。PIE 實測（2026-12-24）：`BP_S9001.MixGlassMerge` 從池中取新玻片並複製兩片的 `GlassValue`，左右槽位的原片仍保留，可以取回 | MAIN-18、26、27 | 已關閉：保留原片。合成會從池中另取一片新玻片並複製兩片的 `GlassValue`，原片仍留在合成槽，取出後可重複使用（開發人員確認，2026-12-24） |
| OPEN-03 | 「五圈」是否為酒瓶玻片？ | PDF 未寫明；其餘三片都有對應來源，以排除法推得 | MAIN-09、25 | 已關閉：「五圈」是酒瓶玻片（`BP_Sp1002_Catalyst`）的圖形（開發人員確認，2026-12-24） |
| OPEN-04 | 步驟 16 寫調整四片，但只有三角與五圈的解答圖。飛鏢與小圓是否沿用步驟 10 的結果？ | 最終圖形中的飛鏢、小圓與步驟 10 的結果外觀相似。PIE（2026-12-24）：`BP_S9009.GlassMatchCode` 中 Fuel、Sun 的解答與 `BP_S1006.GlassMatchCode_Proj` 完全相同 | MAIN-26、27、SOL-06、07 | 已關閉：沿用。最終調整中煤炭、金幣玻片的解答與 SOL-02、03 相同（`BP_S9009.GlassMatchCode` 與 `BP_S1006.GlassMatchCode_Proj` 一致），比對方式如第 4 節所述（開發人員確認，2026-12-24） |
| OPEN-05 | 四片玻片兩兩合成的配對與左右順序是否有限制？ | PDF 未說明。DSL（2026-12-24）：驗證器依 `SplineTotem` 逐筆配對，不依賴順序，只要求 `GlassValue` 為 4 筆 | MAIN-28～30 | 已關閉：沒有限制。四筆 `GlassValue` 不論配對與疊加的先後順序，最終全部吻合即可（開發人員確認，2026-12-24） |
| OPEN-06 | 鎔鑄器兩側凹槽是否各自對應特定配方，還是可任選一側？ | 步驟 6 與 13 的截圖角度不同 | MAIN-12、20～22 | 已關閉：各自固定。`CoinNotch` 只用於金幣配方、`ProjNotch` 只用於顯影玻片配方，按鈕與出料門也各分兩組（開發人員確認，2026-12-24） |
| OPEN-07 | optional 提示道具的完整清單 | PDF 只提到卷軸、報導等類型 | `objects.md` 第 6 節 | 已關閉：正式階段的 `R` 類不是通關條件，依規則歸為 `optional`，不逐一列出；健檢只在追加指令時檢查（開發人員確認，2026-12-24） |
| OPEN-08 | 通關時走的是哪一扇門？ | PDF 只寫「出門通關」 | MAIN-32 | 已關閉：`DOOR_EXIT` = `BP_S1004`（開發人員確認，2026-12-22） |
| OPEN-09 | 教學步驟是否強制依序？玩家能否提前取得後段物件？ | 教學以提示面板逐步引導。DSL＋PIE（2026-12-24）：各步驟進入時才以 `UnlockItemSerialCode` 解鎖物件（例如 `K0002`、`G0001`、`G0002` 初始 `bCanTake = false`）；但 `BP_S0001.ZoomOut` 推進時不檢查 `CurrentStep` | TUT 全部 | 已關閉：設計上強制依序，玩家無法提前取得後段物件；本指南以此為前提撰寫。PIE 中若發現可提前取得的情形，暫不列入問題，之後另開 Session 檢查（開發人員確認，2026-12-24） |
| OPEN-10 | `Auto` 型步驟（TUT-01、03）不需要輸入，8 秒後自動完成。健檢要如何判定玩家「有完成移動／調查教學」？ | DSL：`WBP_Tutorial.Tick` → `UpdateTimer`，只要 `bAutoTimerEnable` 就累加；PIE 開始一段時間後讀到 `CurrentStep = 2` | TUT-01、03 | 已關閉：滿足計時條件（`AutoTimer >= StepTimeLimit`）即視為完成；玩家不操作、等滿 8 秒也算完成，操作只是加速計時（開發人員確認，2026-12-24） |
