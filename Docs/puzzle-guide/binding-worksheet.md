# 綁定填寫表（README 第 9 節步驟 2）

由開發人員在 UE 編輯器中查詢後填入；Claude 確認後寫回 `objects.md`、`steps.md`。
**已填的 BP Class、Widget、實例數、命名前綴、大門左右對應，已於 2026-12-22 寫回 `objects.md`**，本表只保留尚未填寫的項目。

**2026-12-24 Claude 查證**：第 1～3、6 節由 Claude 透過 Unreal MCP 填入。來源分兩種：
- `DSL`：以 `BlueprintDslToolset.Read` 讀取藍圖節點圖
- `PIE`：UE 5.9.0、`Map_Stage1`，進入 PIE 後、尚未互動前讀取的執行期數值（commit `b49c324`）

不確定或與指南衝突的項目統一列在第 7 節，表內不填推測值。本表內容已於 2026-12-24～25 寫回 `objects.md`、`steps.md`，保留作為查證紀錄；正式階段的 `completion` 已寫入 `steps.md`，確認紀錄見 `completion-candidates.md`。

## 0\. 填寫規則

* 路徑可用 Content Browser 的 Copy Reference，或檔案路徑皆可；Claude 會換算成 `/Game/...`。
* Component 填 Blueprint 編輯器 Components 面板上的名稱（變數名），不是 Mesh 資產名。
* 「宣告於」填擁有該 Component 的 BP Class。若是關卡實例上才加的，寫「實例」；若是 Child Actor，寫「Child Actor：<子物件的 BP Class>」。
* 查不到或不確定就留空，不要填推測值。

## 1\. 道具欄與閱讀介面的資料結構

道具欄以 Struct 儲存，所以不需要逐一填每個道具的「道具欄表示」，改填下表。
健檢時，Claude 會從「存放位置」讀取陣列，用「識別欄位」判斷裡面有哪些道具。

|項目|填寫|說明|
|-|-|-|
|Struct 資產路徑|道具：`/Game/Project/Core/InteractOBJ/ST_ItemCollection`<br>玻片：`/Game/Project/Core/GlassCollection/ST_GlassData`|玻片不使用 `ST_ItemCollection`，另存於玻片專用陣列（DSL）|
|Struct 的欄位清單|`ST_ItemCollection`：`TargetItemActor`（BP_CoreITEM 參照）、`SlotCode`（int）、`StaticMesh`、`InitOffset`（Transform）、`RenderCamOffset`（Vector）、`ItemType`（`E_OBJType`）、`ExtractData`（`ST_GlassValue`）、`PlaceSE`<br>`ST_GlassData`：`TargetGlassActor`、`SlotCode`（int）、`InheritLayer`（int）、`GlassValue`（Array of `ST_GlassValue`）、`TotemRenderCode`（Name）、`PreviewMat`<br>`ST_GlassValue`：`BaseTotem`（Texture2D）、`SplineTotem`（Class）、`Code_Rotate`、`Code_Expand`、`Code_Distance`、`Code_Scale`（int）|欄位順序依 `StoreITEM Data` 的 make 節點（DSL）；型別由 DSL 與 PIE 讀值推得|
|用來識別道具的欄位|`TargetItemActor` → `BP_CoreOBJ.OBJSerialCode`（Name）|`TargetItemActor` 是 Actor 參照，所以也能直接取 BP Class。`OBJSerialCode` 為 BP 名稱去掉 `BP_`（PIE）|
|道具欄存放位置|`BP_StudioManager`（`/Game/Project/Core/Studio/`）<br>`Data_ITEM`：Array of `ST_ItemCollection`<br>`Data_GLASSunite`：Array of `ST_GlassData`（單片與合成玻片共用，以 `ThisOBJtype` 區分）|陣列長度 25，實際數量看 `Total_ITEM`／`Total_GLASSunite`，上限各 21（`MaxStoreCount`，由 `CheckStoreCount` 判斷），每頁 7 格（`SlotsPerPage`）。PIE 初始值皆為 0（2026-12-29 更新）|
|加入道具欄的 BP＋Function|`BP_FirstPersonCharacter.ITEMDetach`（退出調查介面時）依 `ThisOBJtype` 分流：<br>道具 → `BP_StudioManager.StoreITEM Data(TargetITEM)`（僅限 `bCanBeStored = true`）<br>單片玻片 → `StoreGLASSbase Data(TargetGLASSbase)`（只轉呼叫 `StoreGLASSunite Data`）<br>合成玻片 → `StoreGLASSunite Data(TargetGLASSunite)`|角色藍圖位於 `/Game/ProjectDefault/FirstPerson/Blueprints/`（DSL）|
|從道具欄移除的 BP＋Function|`BP_StudioManager.ClearITEMdata()`、`ClearGLASSbasedata(bIsDiscard)`、`ClearGLASSunitedata(bIsDiscard)`<br>呼叫端：`BP_FirstPersonCharacter.callStudio_ClearData(Tag)`，Tag 0／1／2 對應上述三者。`ClearGLASSbasedata` 只轉呼叫 `ClearGLASSunitedata`|移除的格位取自 `BP_StudioManager.OnDragCode`（拖曳中的 SlotCode）；丟棄時改用 `FocusIndex` 加上目前頁的起始格。移除後，後面的道具向左遞補（DSL）|
|閱讀介面的文件清單存放位置|`BP_READManager.AvailableREADList`：Map<Name, Bool>|Key 為 `OBJSerialCode`（例如 `R0001`）。開始時由 `BP_GameInstance.LoadAvailableREADCollection` 從存檔載入（DSL）|
|加入閱讀介面的 BP＋Function|`BP_READManager.StoreREAD Data(TargetREAD: Name)`|由 `BP_FirstPersonCharacter.ITEMDetach` 傳入 `OBJSerialCode`；同時寫入 `BP_GameInstance.UpdateAvailableREADCollection`，並翻到該文件所在頁（DSL）|

「識別欄位」為 `OBJSerialCode`，各道具的值（PIE 讀取）：

|ID|BP Class|識別欄位的值|
|-|-|-|
|`KEY_TUTORIAL_BOX`|`BP_K0001`|`K0001`|
|`DISC_JADE`|`BP_K0002`|`K0002`|
|`SLIDE_DOOR_A`|`BP_G0001`|`G0001`|
|`SLIDE_DOOR_B`|`BP_G0002`|`G0002`|
|`CANDLE`|`BP_K1001`|`K1001`|
|`METEORITE`|`BP_E1001`|`E1001`|
|`GOLD_BAR`|`BP_K1005`|`K1005`|
|`WINE_BOTTLE`|`BP_E1002`|`E1002`|
|`COAL`|`BP_E1003`|`E1003`|
|`COIN`|`BP_E1004`|`E1004`|
|`KEY_AMPOULE_BOX`|`BP_K1003`|`K1003`|
|`AMPOULE`|`BP_K1006`|`K1006`|
|`SLIDE_DEVELOP`|`BP_K1004`|`K1004`|
|玻片池（`BP_GLASSItem`）|`BP_GLASSItem`|單片：`G_Base`（CDO 預設，提取時不會改寫）；合成：`G_Unite1`／`G_Unite2`／`G_Unite3`，見第 2 節|

`ThisOBJtype`（`E_OBJType`）在 PIE 中的值：`E` 類 = `EXTRACT`、`K` 類 = `KEY`、`R` 類 = `READ`、`G` 類與玻片池 = `GLASSBASE`、`O0001` = `OTHER`。

## 2\. 玻片物件池（`BP_GLASSItem`）

正式階段的 7 種玻片共用同一個 Class，只能靠變數區分，這是健檢最關鍵的資料。

|項目|填寫|
|-|-|
|管理物件池的 BP|`/Game/Project/Core/GameSystem/BP_GlassManager`|
|取用玻片的 Function（含參數）|`BP_GlassManager.AcquireGlassFromPool()` → `GlassFromPool`（BP_GLASSItem）。沒有參數；依 `GlassIndex` 依序取用，到 `AmountOfGlass` 時歸零（DSL）|
|回收玻片的 Function|`BP_GlassManager.GlassReturnToPool(Glass)`（Custom Event）。BeginPlay 時綁到每片玻片的 delegate `BP_GLASSItem.ConsumeThisGlass`；做法是把玻片移回 Manager 位置並 Detach，不會重設 `ThisGlass`（DSL）|
|池大小（實際數字）|40（開發人員確認，2026-12-25）。`AmountOfGlass = 40`，`GlassPool` 長度 40（專案已修改，2026-12-25 PIE 實測），見 Q-01|
|區分**來源**的變數（隕石、煤炭、酒瓶、金幣、合成）|`BP_GLASSItem.ThisGlass.GlassValue[i].SplineTotem`（Class 參照）。單片玻片的 `GlassValue` 只有 1 筆，即提取物件的 `AC_ExtractComponent.ExtractData`（`BP_CoreTA_Glass_S9008Extract.Receive Extract Data and Create`）。合成玻片另看 `ThisOBJtype` 與 `OBJSerialCode`|
|區分**圖形／調整後狀態**的變數|`ThisGlass.GlassValue[i]` 的 `Code_Rotate`、`Code_Expand`、`Code_Distance`、`Code_Scale`（int）。比對解答用 `ST_GlassMatchCode`（`Match_*`、`bAlreadyMatch`）|
|判斷玻片目前**在哪裡**的變數（池中未使用／道具欄／機台槽位）|機台槽位：`BP_CoreITEM_GLASS.CurrentInsertedTA` 不是空值（槽位端為 `BP_CoreTA_Glass.REF_InsertedGLASS`）<br>道具欄：出現在 `BP_StudioManager.Data_GLASSunite` 的 `TargetGlassActor`<br>池中未使用：以上皆非，且 `ThisGlass.GlassValue` 為空。池中玻片的位置在 `BP_GlassManager` 位置 +X 10000（不建議用座標判斷）|
|合成玻片如何記錄由哪幾片組成|`BP_S9001.MixGlassMerge` 依序串接左槽、右槽玻片的 `GlassValue`，`InheritLayer = max(左, 右) + 1`，再交給 `BP_CoreTA_Glass_S9001MixOut.Receive Mix Data And Create`：從池中取一片新玻片，寫入 `ThisGlass`，`ThisOBJtype` 設為 `GLASSUNITE`（值 4，DSL 列舉名 `NewEnumerator8`），`OBJSerialCode` 依 `InheritLayer` 設為 `G_Unite1`／`2`／`3`。組成單片的 `GlassValue` 會串接在陣列中，每筆的 `SplineTotem` 即各組成片的來源|
|「特殊管道丟棄」是指什麼操作|道具介面 `WBP_ItemCollection` 的 `Btn_GlassDiscard` → `BP_StudioManager.CallHUD_GlassDiscard` → `ClearGLASSunitedata(true)`，只在玻片頁籤（`CurrentTag` 1）有效（DSL）|

各玻片在「來源」變數中的值（`GlassValue[*].SplineTotem`，資產皆位於 `/Game/Project/BluePrints/Spline/`；來源物件的 `ExtractData` 由 PIE 讀取）：

|ID|來源變數的值|
|-|-|
|`SLIDE_METEORITE`|`BP_Sp1001_Fire`（`E1001` 的 ExtractData）|
|`SLIDE_COAL`|`BP_Sp1003_Fuel`（`E1003`）|
|`SLIDE_WINE`|`BP_Sp1002_Catalyst`（`E1002`）|
|`SLIDE_COIN`|`BP_Sp1004_Sun`（`E1004`）|
|`SLIDE_COAL_COIN`|`GlassValue` = [`Fuel`, `Sun`]；`ThisOBJtype = GLASSUNITE`、`InheritLayer = 1`、`OBJSerialCode = G_Unite1`（PIE 實測）|
|`SLIDE_PAIR_1`|兩片單片合成：`GLASSUNITE`、`InheritLayer = 1`、`OBJSerialCode = G_Unite1`；`GlassValue` 2 筆；配對沒有限制（OPEN-05 已關閉），規則經 PIE 實測|
|`SLIDE_PAIR_2`|同上（`G_Unite1`）。與 `SLIDE_PAIR_1`、`SLIDE_COAL_COIN` 的 `OBJSerialCode` 相同，只能用 `GlassValue` 的 `SplineTotem` 組合區分|
|`SLIDE_FINAL`|兩片 `G_Unite1` 合成：`GLASSUNITE`、`InheritLayer = 2`、`OBJSerialCode = G_Unite2`、`GlassValue` 4 筆（PIE 實測）|

四種提取物的初始 `ExtractData` 數值相同：`Code_Rotate 0`、`Code_Expand 1`、`Code_Distance 0`、`Code_Scale 3`。只有 `E1004` 另有 `BaseTotem = IMS_Testpng2`（PIE）。

## 3\. 個別物件待補

|ID|待補項目|填寫|
|-|-|-|
|`BOOK_TUTORIAL`（`BP_O0001`）|拿取後解鎖的是什麼功能？由哪個變數或 Function 記錄已解鎖？|`EnterInspector` 呼叫 `AC_TutorialComponent.TutorialItemPickup("O0001")` → `BP_TutorialManager.UpdatePickItemProgress`，推進教學讀條；`ExitInspector` 時 Destroy 自己。`bCanBeStored = false`，不進道具欄。沒有找到其他「解鎖功能」的變數（DSL＋PIE），見第 7 節|
|`UI_TUTORIAL`（`WBP_Tutorial`）|圓形讀條的進度變數名與完成門檻|`WBP_Tutorial.AutoTimer`。依每步 `DT_TutorialInfoTable.Timer`（`E_TutorialTimerType`）分三種：不顯示／自動計時（`AutoTimer >= StepTimeLimit`，PIE 值 `8.0` 秒，按對應輸入以 2.5 倍加速）／手動進度（`ManualTimer(Percentage)`，`>= 1.0` 完成；進度 = `BP_TutorialManager.CurrentItemsCount` / 該步 `RequestItemSerialCode` 數量）。完成時觸發 `OnTimerFinished` → `BP_TutorialManager.ShowNextTutorialStep`。目前步驟為 `BP_TutorialManager.CurrentStep`（PIE 初始 2，`TotalSteps = 18`）|
|`COIN`、`KEY_AMPOULE_BOX`|Child Actor 的父物件 BP、Child Actor Component 名稱|`COIN`：父物件 `BP_S1006`，Component `Item_E1004_DoorCoin_L`<br>`KEY_AMPOULE_BOX`：父物件 `BP_S1006`，Component `Item_K1003_DoorCoin_R`（PIE）|
|同上|「解鎖取得」由哪個變數或 Function 控制|`BP_S1006` 以 `bCanTake` 控制：`CheckCanTakeItem`、`ResetCanTakeItem`（依 `ZoomInToTake` 設定），與出料門 `CheckState-DoorCoinL/R`、`FusionDoorUnlock` 相關（DSL）。PIE 初始時 `bCanTake` 已是 `true`，推測實際由出料門關閉、碰撞阻擋，見第 7 節|
|`SLIDE_DEVELOP`（`BP_K1004`）|如何產生：與 `COIN` 相同以 Child Actor 預先存在，或執行中生成？父物件為何？|與 `COIN` 相同，以 Child Actor 預先存在：父物件 `BP_S1006`，Component `Item_K1004_DoorProj_L`（PIE）|
|`SLIDE_DOOR_A`、`SLIDE_DOOR_B`|大門如何判斷嵌入的是正確玻片（哪個 BP 的哪個變數或比對方式）|比對在嵌入前：`WBP_DragGlass.CheckGlassSideResult` 依槽位的 `BP_CoreTA_Glass.MatchCode`（`S0005DoorL`／`S0005DoorR`）比對玻片的 `OBJSerialCode`（`G0001`／`G0002`）。嵌入後由 `BP_S0005` 的 `bGlassLIsSet`、`bGlassRIsSet`（以及 `DoorLInsertedGlass`、`DoorRInsertedGlass`）判斷，兩者皆為 true 時，`Check Glass All Inserted` 會把兩片玻片設為 `bCanTake = false`、推進教學，並執行 `Film_GoalDoorOpen`。左右槽位為 Child Actor `BP_CoreTA_Glass_S0005GlassL`／`R`（DSL）|
|同上|左右放錯時的行為：拒絕嵌入，還是可嵌入但不開門？玻片能否取回？|**拒絕嵌入**：`WBP_DragGlass.CheckGlassSideResult` 在 `S0005DoorL` 只接受 `OBJSerialCode == G0001`、`S0005DoorR` 只接受 `G0002`，否則設定錯誤碼 `800006`、開啟 NPC 對話（`BP_CoreHUD.OpenNPCdialogue`），並回傳 false；玻片不離開道具欄（DSL）|
|同上|TUT-18（舊 TUT-13）嵌入後，玻片是否從道具欄移除？`G` 類規則是不消耗，請確認|**會移除**：嵌入成功時 `WBP_DragGlass.ClearAndRefreshGlassUnite` 先呼叫槽位的 `RefreshInsertedGLASS`，再呼叫 `BP_FirstPersonCharacter.callStudio_ClearData(2)`，從 `Data_GLASSunite` 移除（單片與合成玻片相同）。一般槽位可以再拿回道具欄（`BP_GLASSItem.EnterInspector` → `PickOutGLASS`）；大門兩片都嵌入後被設為 `bCanTake = false`，無法取回（DSL）|

## 4\. 部位 → Component

已於 2026-12-24 寫回 `objects.md` 第 5 節。依答覆調整的部位 ID：

* 床頭盒、安剖瓶盒各新增 `KEYHOLE`（`KEY_TA`），開啟順序為 `KEYHOLE` → `LOCK` → `LID`。
* 書櫃玻片放置處拆成 `SLIDE_HOLDER_L`、`SLIDE_HOLDER_R`。
* 鎔鑄器凹槽改名為 `SLOT_COIN`、`SLOT_PROJ`；按鈕、出料門拆成 `_COIN`、`_PROJ` 兩組（OPEN-06 已關閉）。
* 計算器新增 `DRAWER_HANDLE`、`DRAWER`；`SLIDE_DRAWER` 的宣告位置更正為 `BP_S9001`。

補充（PIE）：Child Actor 類物件的父物件與 Component —— `K0001` → `BP_S0002.K0001`；`K0002` → `BP_S0003.K0002`；`G0001`、`G0002` → `BP_S0004.G0001`／`G0002`；`E1002` → `BP_S1003.Item_E1002_Window_R`；`K1006` → `BP_S1007.Ampoule`；`K1002` → `BP_S9009.FinalItemMesh`。

## 5\. 編號缺口

已於 2026-12-24 寫回 `objects.md` 第 8 節。

## 6\. optional（非推進道具）

規則已寫入 `objects.md` 第 6 節（OPEN-07 已關閉）。追加檢查需要以下資料：

|項目|填寫|說明|
|-|-|-|
|ReadManager 的正式 BP 名稱|`/Game/Project/Core/GameSystem/BP_READManager`||
|ReadManager 存放已解鎖 Data 的變數|`AvailableREADList`：Map<Name, Bool>|Key = `OBJSerialCode`，Value = 是否已解鎖。文件內容來自 `DT_READInfoTable`（`READCode` 對應 Key），載入於 `READInfos`|
|解鎖 Data 的 Function|`BP_READManager.StoreREAD Data(TargetREAD: Name)`|由 `BP_FirstPersonCharacter.ITEMDetach`（退出調查介面）呼叫，條件為 `ThisOBJtype = READ`|
|`R` 類拿取時開啟的 Widget|拿取時先進調查介面 `WBP_Inspector`（`BP_CoreHUD.Toggle Inspector`）；`WBP_READCollection` 是以 R 鍵開啟的閱讀介面|原填寫 `WBP_READCollection`，與 DSL 不一致，見第 7 節|
|`R` 類的互動入口|共同父類別推測為 `BP_CoreITEM_READ`（`/Game/Project/Core/InteractOBJ/`），未逐一確認。互動：`BI_CoreOBJ_InspectInterface.EnterInspector`／`ExitInspector`|`ExitInspector` 依 `bCanBeStored` 決定是否隱藏；R0001～R0004 的 `bCanBeStored = false`，退出後仍留在場景|
|再次互動同一份文件的預期行為|不重複解鎖、可再次閱讀|`Map_Add` 對同一個 Key 只會覆寫為 true，不會重複新增（DSL）|
|閱讀介面（TUT-08、TUT-09，舊 TUT-05）顯示的內容|`WBP_READCollection` 會顯示 ReadManager 中已解鎖的 Data|DSL 相符：`ReadBlankEncapsulate` 以 `AvailableREADList` 的值決定各欄位的 `bIsUnlock`|
|其他要個別登錄的物件| `BP_K1002`, `BP_R1001`~`BP_R1018`（場景未尋獲則省略）, `BP_S1005`, `BP_S1008`, `BP_S9003`|PIE 場景中實際存在的 R 類：`R1001`～`R1013`（2026-12-27 更新；`R1014`～`R1018` 尚未擺入）。`R1009` 是 `BP_S9001` 的 Child Actor，位於計算器右側抽屜，初始 `bCanTake = false`，抽屜拉開到 `BP_S9001.CheckCanTakeItem` 的門檻（X ≥ 120）才能拿取，退出視角時重設；另有未登錄的 `BP_NoteBook`，見第 7 節|

## 7\. 待確認（2026-12-24 Claude 查證時發現）

以下項目未寫入表內，或表內只寫了部分結論，需要開發人員判斷或後續 PIE 互動驗證。

|#|項目|觀察到的事實|需要確認|
|-|-|-|-|
|Q-01|池大小|**已結案（開發人員確認並授權修改，2026-12-25）**：以 40 片為準。`BP_GlassManager.ReceiveBeginPlay` 的迴圈由 `range(AmountOfGlass + 1)` 改為 `range(AmountOfGlass)`，已編譯並存檔；PIE 實測 `GlassPool` 長度 40，`AcquireGlassFromPool` 取用 index 0～39，兩者一致|後續若有狀況另行處理|
|Q-02|`GlassIndex` 初始值|**已結案（2026-12-24）**：`BP_GlassManager` 的 Class 預設值就是 `GlassIndex = 2`（CDO 讀值），沒有任何玻片被取用；PIE 開始時池中 41 片的 `GlassValue` 全為空、未附著於任何 Actor。`BP_G0001`、`BP_G0002` 不使用池（自己在 BeginPlay 寫入 `ThisGlass`，Spline = `Fuel`，以 `SetupPreExistGlassItem("S0005DoorL")` 取得材質）。專案中只有 `BP_CoreTA_Glass_S9008Extract`、`BP_CoreTA_Glass_S9001MixOut` 與 `BP_GlassManager` 的測試／作弊 function 會呼叫 `AcquireGlassFromPool`|影響：第一片提取玻片會是 index 2；index 0、1 要等繞回才會被使用。是否為刻意設計，由開發人員決定，不影響綁定|
|Q-03|回收後不重設狀態|**已結案（開發人員確認，2026-12-25）**：重新開始是整個關卡重啟，玻片池資料會清空，與首次初始化相同。`GlassReturnToPool` 不清資料，不影響 L4 判定；`healthcheck.md` L4 已補充|—|
|Q-04|來源與圖形的對應|**已結案（2026-12-24，開發人員確認）**：隕石 = `Fire`（三角）、煤炭 = `Fuel`（飛鏢）、酒瓶 = `Catalyst`（五圈，OPEN-03 已關閉）、金幣 = `Sun`（小圓）|—|
|Q-05|`BP_Sp1003_Fuel` 數量|**已結案（開發人員確認，2026-12-25）**：大門玻片雖然也用 `Fuel`，但教學階段玩家無法調整 `GlassValue`，只有「拿取 → 拖曳 → 嵌入」，且大門玻片是獨立 Class（`BP_G0001`／`G0002`），不需要另外加 BP Class 條件區分|—|
|Q-06|合成玻片的 `OBJSerialCode`|**已結案（2026-12-24，PIE 實測）**：`InheritLayer = max(左, 右) + 1`。兩片單片合成 → `G_Unite1`（layer 1）；兩片 `G_Unite1` 合成 → `G_Unite2`（layer 2，`GlassValue` 4 筆）。合成後左右槽位的原片仍保留（`steps.md` OPEN-02 的證據）|實測方式：在 PIE 中直接呼叫 `BP_CoreTA_Glass_S9008Extract.Receive Extract Data and Create`、槽位的 `RefreshInsertedGLASS`、`BP_S9001.Assign Totem Previewer` 與 `MixGlassMerge`，略過了拖曳和手把操作|
|Q-07|`E_OBJType` 列舉名|**已結案（2026-12-24，PIE）**：`EXTRACT=0`、`KEY=1`、`READ=2`、`GLASSBASE=3`、`GLASSUNITE=4`、`OTHER=7`（5、6 未出現）。DSL 內部名：`NewEnumerator6` = GLASSBASE、`NewEnumerator8` = GLASSUNITE、`NewEnumerator3` = READ|—|
|Q-08|教學步驟數與指南不一致|**已結案（2026-12-24，開發人員決定）**：`steps.md` 第 2 節已依 `BP_TutorialManager` 的 18 步重新編號為 TUT-01～TUT-18（NN = `CurrentStep`），舊編號記在 `legacy_ref`；MAIN-01～05 的前置改為 TUT-18；`healthcheck.md` L1、L4 已同步。`CurrentStep = 2` 的原因見 `steps.md` OPEN-10|—|
|Q-09|`BOOK_TUTORIAL` 的「解鎖功能」|**已結案（開發人員確認，2026-12-25）**：與 `BP_O0001` 互動後，推進教學的同時開放 R 鍵輸入。「解鎖功能」改寫為「推進教學並開放對應的按鍵輸入」，`objects.md` 第 0、1 節已更新|—|
|Q-10|`COIN`／`KEY_AMPOULE_BOX`／`SLIDE_DEVELOP` 的解鎖|**已結案（開發人員確認，2026-12-25）**：能否拿取取決於出料門是否開啟。`BP_S1006.CheckCanTakeItem` 依門的角度改寫 `bCanTake`，並以 `BlockBy` 要求所有擋住的門都打開；門要等 `FusionDoorUnlock` 把 Collision 改為 `StandByMode` 後才可拖動。`objects.md` 第 3 節已更新|開發人員提到「也可以在出料門開啟時才解鎖可拿取狀態」，這是專案端可能的調整，目前不影響指南|
|Q-11|大門左右限制|**已結案（2026-12-24，DSL）**：限制在 `WBP_DragGlass.CheckGlassSideResult`，放錯會以錯誤碼 `800006` 拒絕嵌入，見第 3 節。其他槽位的限制也在同一個 function：計算器調整槽只接受單片玻片（否則 `800002`）；合成槽與鎔鑄器只接受單片或 `InheritLayer <= 2` 的合成玻片（否則 `800004`）；驗證器不限制|NEG-10 的預期可改為「拒絕嵌入，顯示 800006 對話，玻片留在道具欄」，尚未以實際拖曳驗證|
|Q-12|嵌入後是否從道具欄移除|**已結案（2026-12-24，DSL）**：會移除，見第 3 節。`G` 類「不消耗」的實際行為是「嵌入時移出道具欄，從槽位拿回時重新加入」|`objects.md` 第 0 節 `G` 類「使用後」的描述是否要補充這一點？|
|Q-13|`R` 類的互動 Widget|**已結案（開發人員確認，2026-12-25）**：先進入 `WBP_Inspector`，退出後解鎖到 `WBP_READCollection`。`objects.md` 第 0、2、6 節與 `healthcheck.md` 追加檢查已更新|—|
|Q-14|`AvailableREADList` 的初始值受存檔影響|**已結案（2026-12-24，開發人員確認）**：目前已解鎖的文件（`R1009`、`R1011`～`R1013`、`R1015`、`S9003` 等）是正確狀態，不清空；需要時另開 Session 處理。**2026-12-31 更新**：文件收集改為永久保留，`R1011`～`R1013` 改為預設未解鎖，舊測試紀錄已清空，規則見 `save-system.md`|健檢時以目前的存檔狀態作為基準。Key 中的 S 類 `S1005`、`S1008`、`S9003` 納入 optional 檢查（開發人員確認，2026-12-25），已登錄於 `objects.md` 第 6 節。`S9003` 是 DT 預設解鎖的列，暫時沿用，之後改由其他 R 類道具解鎖（不在目前範圍）|
|Q-15|R 類編號|**已結案（開發人員確認，2026-12-25）**：`R1001`～`R1018` 正確，部分物件之後才會擺入場景。指南註明「場景未尋獲則省略」|—|
|Q-16|未登錄的 `BP_NoteBook`|**已結案（開發人員確認，2026-12-25）**：非互動物件，是 `WBP_READCollection` 的 Studio 投影用模型。已登錄於 `objects.md` 第 8 節「不收錄」|—|
|Q-17|計算器數值不在 `BP_S9002`|**已結案（2026-12-24）**：`steps.md` 第 4 節已改寫。RAIL = `Code_Distance`、DIAL = `Code_Rotate`、TURNTABLE = `Code_Expand`（索引 + 1）、RINGS = `Code_Scale`；容許誤差 0。SOL-01～07 的目標值已依 PIE 讀取的 `BP_S1006.GlassMatchCode_Coin`／`_Proj`、`BP_S9009.GlassMatchCode` 填入|可接受解數量與 PDF 不一致的地方見 Q-18|
|Q-18|計算器「可接受解數量」與專案不一致|**已結案（開發人員確認，2026-12-25）**：以專案為準，PDF 可能只因排版標出最快的組合。`steps.md` 第 4 節已改為專案值（SOL-01 RINGS 2、SOL-02／06 DIAL 任意、TURNTABLE 2、SOL-05 DIAL 2），⚠ 已移除|—|
