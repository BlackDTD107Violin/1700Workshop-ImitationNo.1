# 物件表

- 關卡：教學與正式階段皆位於 `/Game/Project/Maps/Map_Stage1`。
- 互動物件的 BP Class 皆位於 `/Game/Project/BluePrints/InteractOBJ/`，表中只寫類別名稱。完整 Object Path 為 `/Game/Project/BluePrints/InteractOBJ/<名稱>.<名稱>`。
- `bp_class` 與 Component 由開發人員於 2026-12-22 提供（來源：`binding-worksheet.md`），狀態為 `VERIFIED`；空白或 `UNVERIFIED` 者仍待補。
- 變數、Function 名稱於 2026-12-24～25 以 DSL 與 PIE 查證後寫入（來源：`binding-worksheet.md` 第 1～3、6 節）。
- 部位 ID 是本指南的代稱，不是專案中的 Component 名稱。

## 0. BP Class 命名前綴

前綴決定物件被拿取後的去向與消耗規則。經開發人員確認。

| 前綴 | 類型 | 可拿取 | 拿取後去向 | 使用後 |
|---|---|---|---|---|
| `O` | 特殊類 | 是 | 開啟道具介面，但不顯示於道具欄；拿取後推進教學，並開放對應的按鍵輸入（例如 `BP_O0001` 開放 R 鍵） | 拿取後自場景移除 |
| `S` | 場景機關 | 否 | — | 透過 Component 互動 |
| `R` | 閱讀文件 | 是 | 先進入調查介面（`WBP_Inspector`），退出後解鎖到閱讀介面（`WBP_READCollection`）；不進道具介面 | — |
| `K` | 解鎖道具 | 是 | 道具介面 | 正確使用後消耗，自場景移除，無法復得 |
| `G` | 玻片 | 是 | 道具介面 | 不消耗，可重複利用：嵌入槽位時移出道具欄，從槽位取回時重新加入；僅能透過特殊管道丟棄（自場景移除） |
| `E` | 提取道具 | 是 | 道具介面 | 正確使用也不消耗；無法丟棄 |

`G` 類中，正式階段的玻片共用 `BP_GLASSItem`，於場景初始化時以物件池預先產生 40 個（`BP_GlassManager.AmountOfGlass`；開發人員確認以 40 為準，2026-12-25），以 `BP_GlassManager.AcquireGlassFromPool` 取用、`GlassReturnToPool` 回收（見第 4 節）。

## 1. 教學階段

| ID | 中文名稱 | 識別類型 | bp_class | 別名／易混淆 | 說明 |
|---|---|---|---|---|---|
| `BOOK_TUTORIAL` | 教學書本 | UNIQUE | `BP_O0001` | 書本 | 位於手提箱上方；不是書櫃中彈出的書。拿取後不進道具欄；`BP_TutorialManager.TutorialItemPickup` 推進教學，同時開放 R 鍵（閱讀介面）的輸入，之後自場景移除 |
| `SUITCASE` | 手提箱 | UNIQUE | `BP_S0001` | 箱子 | 位於圓桌上 |
| `DOC_SUITCASE_1` | 手提箱文件 1 | UNIQUE | `BP_R0001` | 文件 | 只進閱讀介面 |
| `DOC_SUITCASE_2` | 手提箱文件 2 | UNIQUE | `BP_R0002` | 文件 | 只進閱讀介面 |
| `WARDROBE` | 衣櫃 | UNIQUE | `BP_S0002` | | 鑰匙在上排右側抽屜 |
| `KEY_TUTORIAL_BOX` | 床頭盒鑰匙 | UNIQUE | `BP_K0001` | 鑰匙 | 不是 `KEY_AMPOULE_BOX` |
| `BOX_TUTORIAL` | 床頭盒 | UNIQUE | `BP_S0003` | 盒子、箱子 | 不是 `BOX_AMPOULE` |
| `DISC_JADE` | 翡流金 | UNIQUE | `BP_K0002` | 翡翠圓盤、道具 | 遊戲提示與 PDF 用詞不同，視為同一物件 |
| `DOC_BOX_TUTORIAL` | 床頭盒文件 | UNIQUE | `BP_R0003` | 文件 | 只進閱讀介面 |
| `BOOKSHELF_WALL` | 牆面書櫃 | UNIQUE | `BP_S0004` | 書櫃 | |
| `DOC_BOOKSHELF` | 書櫃文件 | UNIQUE | `BP_R0004` | 文件 | 只進閱讀介面 |
| `SLIDE_DOOR_A` | 大門玻片 A | UNIQUE | `BP_G0001` | 神秘的玻片 | 遊戲初始化時即存在；只能嵌入左門 |
| `SLIDE_DOOR_B` | 大門玻片 B | UNIQUE | `BP_G0002` | 神秘的玻片 | 遊戲初始化時即存在；只能嵌入右門 |
| `DOOR_TUTORIAL` | 教學大門 | UNIQUE | `BP_S0005` | 大門 | 通往正式階段 |

## 2. 介面

Widget 位於 `/Game/Project/Widget/`。四個介面皆由 `/Game/Project/Core/Widget/BP_CoreHUD` 的 `CreateWBP_GameMenu` 建立。

| ID | 中文名稱 | 識別類型 | widget | 說明 |
|---|---|---|---|---|
| `UI_TUTORIAL` | 教學提示面板 | UNIQUE | `WBP_Tutorial` | 畫面左上，部分提示帶有圓形讀條；進度變數為 `WBP_Tutorial.AutoTimer`（自動）／`ManualTimer`（按鍵），上限 `StepTimeLimit = 8.0` |
| `UI_INSPECT` | 道具調查介面 | UNIQUE | `WBP_Inspector` | `R` 類拿取後先進入此介面 |
| `UI_READING` | 閱讀介面 | UNIQUE | `WBP_READCollection` | `R` 類文件自調查介面退出後解鎖到此 |
| `UI_INVENTORY` | 道具介面／道具欄 | UNIQUE | `WBP_ItemCollection` | 道具欄資料存於 `BP_StudioManager` 的 `Data_ITEM`（`ST_ItemCollection`）、`Data_GLASSunite`（`ST_GlassData`，單片與合成玻片共用），上限各 21，每頁 7 格；畫面下方的道具欄為 `WBP_ItemList_New` |

## 3. 正式階段：道具

| ID | 中文名稱 | 識別類型 | bp_class | 別名／易混淆 | 說明 |
|---|---|---|---|---|---|
| `CANDLE` | 蠟燭 | UNIQUE | `BP_K1001` | | 不是提取器上的燭台；`K` 類，MAIN-06 使用後消耗 |
| `METEORITE` | 隕石 | UNIQUE | `BP_E1001` | | `E` 類，提取後不消耗 |
| `GOLD_BAR` | 金塊 | UNIQUE | `BP_K1005` | | 不是 `COIN` |
| `WINE_BOTTLE` | 酒瓶 | UNIQUE | `BP_E1002` | | 位於 `CABINET_WINE` 內；`E` 類 |
| `COAL` | 煤炭 | UNIQUE | `BP_E1003` | | `E` 類 |
| `CABINET_WINE` | 酒瓶櫃 | UNIQUE | `BP_S1003` | | 需先打開櫃門 |
| `COIN` | 金幣 | UNIQUE | `BP_E1004` | | 場景初始化時已以 Child Actor（`BP_S1006.Item_E1004_DoorCoin_L`）存在，MAIN-13 打開出料門後才能拿取；`E` 類 |
| `KEY_AMPOULE_BOX` | 安剖瓶盒鑰匙 | UNIQUE | `BP_K1003` | 鑰匙 | 同上，Child Actor `BP_S1006.Item_K1003_DoorCoin_R` |
| `BOX_AMPOULE` | 安剖瓶盒 | UNIQUE | `BP_S1007` | 盒子 | 不是 `BOX_TUTORIAL` |
| `AMPOULE` | 安剖瓶 | UNIQUE | `BP_K1006` | | 位於 `BOX_AMPOULE` 內 |

鎔鑄器內道具的拿取條件（`BP_S1006`，DSL）：

- `PresetItemMesh` 把三個 Child Actor 道具（`COIN`、`KEY_AMPOULE_BOX`、`SLIDE_DEVELOP`）各自的出料門 mesh 登錄到 `BP_CoreITEM.BlockBy`。
- `FusionDoorUnlock` 在按下配方按鈕後播放開門動畫，結束時把該組出料門的 Collision 改為 `StandByMode`，玩家才能拖動門。
- 拖動門時，`CheckCanTakeItem` 依門的角度改寫 `bCanTake`（例如 `DoorCoin_L` 需 Yaw >= 55），且 `BlockBy` 中每扇門都打開才可拿取。
- 結論：能否拿取取決於出料門是否開啟。PIE 初始 `bCanTake = true` 不代表可拿取，健檢應以「出料門開啟後可拿取」判定（開發人員確認，2026-12-25）。

## 4. 正式階段：玻片

玻片以「來源＋圖形」識別。圖形會隨計算器調整而改變，因此不可只憑圖形判斷來源。
`POOLED` 玻片共用 `BP_GLASSItem`，以狀態變數區分：

- 來源：`ThisGlass.GlassValue[i].SplineTotem`（隕石 = `BP_Sp1001_Fire`、酒瓶 = `BP_Sp1002_Catalyst`、煤炭 = `BP_Sp1003_Fuel`、金幣 = `BP_Sp1004_Sun`）
- 單片或合成：`ThisOBJtype`（`GLASSBASE` = 3、`GLASSUNITE` = 4）、`ThisGlass.InheritLayer`、`OBJSerialCode`（`G_Base`、`G_Unite1`、`G_Unite2`）
- 調整狀態：`Code_Distance`、`Code_Rotate`、`Code_Expand`、`Code_Scale`
- 位置：`CurrentInsertedTA`（所在槽位），或道具欄 `Data_GLASSunite`（單片與合成玻片共用）

`SLIDE_COAL_COIN`、`SLIDE_PAIR_1`、`SLIDE_PAIR_2` 的 `OBJSerialCode` 都是 `G_Unite1`，只能以 `SplineTotem` 組合區分。

| ID | 中文名稱 | 基礎圖形 | 識別類型 | bp_class | 產出步驟 |
|---|---|---|---|---|---|
| `SLIDE_METEORITE` | 隕石玻片 | 三角 | POOLED | `BP_GLASSItem` | MAIN-07 |
| `SLIDE_COAL` | 煤炭玻片 | 飛鏢 | POOLED | `BP_GLASSItem` | MAIN-08 |
| `SLIDE_WINE` | 酒瓶玻片 | 五圈 | POOLED | `BP_GLASSItem` | MAIN-09 |
| `SLIDE_COIN` | 金幣玻片 | 小圓 | POOLED | `BP_GLASSItem` | MAIN-15 |
| `SLIDE_COAL_COIN` | 煤炭金幣合成玻片 | 飛鏢＋小圓 | POOLED | `BP_GLASSItem` | MAIN-18；`G_Unite1` |
| `SLIDE_DEVELOP` | 顯影玻片 | 無 | UNIQUE | `BP_K1004` | MAIN-22；屬 `K` 類而非玻片池。場景初始化時已以 Child Actor（`BP_S1006.Item_K1004_DoorProj_L`）存在，打開顯影配方出料門後才能拿取 |
| `SLIDE_PAIR_1` | 最終合成中間玻片 1 | 兩片合成 | POOLED | `BP_GLASSItem` | MAIN-28；`G_Unite1` |
| `SLIDE_PAIR_2` | 最終合成中間玻片 2 | 兩片合成 | POOLED | `BP_GLASSItem` | MAIN-29；`G_Unite1`。可用 `SLIDE_COAL_COIN` 代替 |
| `SLIDE_FINAL` | 最終玻片 | 四片合成 | POOLED | `BP_GLASSItem` | MAIN-30；建議路徑為 `G_Unite2`，其他路徑可能不同，以四筆 `GlassValue` 判定 |

## 5. 正式階段：機台

| ID | 中文名稱 | 識別類型 | bp_class | 說明 |
|---|---|---|---|---|
| `EXTRACTOR` | 提取器 | UNIQUE | `BP_S9008` | 由物件提取玻片 |
| `FURNACE` | 鎔鑄器 | UNIQUE | `BP_S1006` | 由材料＋玻片產出物件 |
| `CALCULATOR` | 計算器 | UNIQUE | `BP_S9001` | 調整玻片結構、合成、顯示最終圖形 |
| `VERIFIER` | 驗證器 | UNIQUE | `BP_S9009` | 驗證最終玻片 |
| `DOOR_EXIT` | 通關出口 | UNIQUE | `BP_S1004` | 開發人員確認（OPEN-08） |

### 部位

「宣告於」為擁有該 Component 的 BP Class。開發人員於 2026-12-24 提供，狀態為 `VERIFIED`。
同名 Component（例如 `KEY_TA`）可出現在不同 BP，需連同「宣告於」一起看。

| 部位 ID | 說明 | component | 宣告於 |
|---|---|---|---|
| `SUITCASE.LID` | 上蓋，向上打開 | `SM_DocumentCase_Cover` | `BP_S0001` |
| `WARDROBE.DRAWER_UPPER_RIGHT` | 上排右側抽屜（下排是整寬的 `Drawer_C`）。原 ID `WARDROBE.DRAWER_LOWER_RIGHT`，2026-12-25 更正 | `Drawer_R` | `BP_S0002` |
| `BOX_TUTORIAL.KEYHOLE` | 鑰匙使用處 | `KEY_TA` | `BP_S0003` |
| `BOX_TUTORIAL.LOCK` | 鎖；鑰匙解鎖後才可操作 | `SM_LearningBox_Lock` | `BP_S0003` |
| `BOX_TUTORIAL.LID` | 上蓋；鎖打開後才可操作 | `SM_LearningBox_Boxcover` | `BP_S0003` |
| `BOOKSHELF_WALL.DIAL` | 上方圓盤，嵌入翡流金後順時針旋轉 | `WallEndDeco_Tutorial_Handle` | `BP_S0004` |
| `BOOKSHELF_WALL.SLIDE_HOLDER_L` | 可拉出的左側玻片托盤，拉到定位後才能拿取，放有 `SLIDE_DOOR_A` | `WallEndDeco_Tutorial_SlideL` | `BP_S0004` |
| `BOOKSHELF_WALL.SLIDE_HOLDER_R` | 可拉出的右側玻片托盤，拉到定位後才能拿取，放有 `SLIDE_DOOR_B` | `WallEndDeco_Tutorial_SlideR` | `BP_S0004` |
| `DOOR_TUTORIAL.SLOT_LEFT` | 左門玻片槽，只接受 `SLIDE_DOOR_A` | `TutorDoorLNotch` | `BP_S0005` |
| `DOOR_TUTORIAL.SLOT_RIGHT` | 右門玻片槽，只接受 `SLIDE_DOOR_B` | `TutorDoorRNotch` | `BP_S0005` |
| `CABINET_WINE.DOORS` | 上方玻璃櫃門，左右兩扇 | `Window_L`、`Window_R` | `BP_S1003` |
| `BOX_AMPOULE.KEYHOLE` | 鑰匙使用處 | `KEY_TA` | `BP_S1007` |
| `BOX_AMPOULE.LOCK` | 鎖；鑰匙解鎖後才可操作 | `SM_LearningBox_Lock` | `BP_S1007` |
| `BOX_AMPOULE.LID` | 上蓋；鎖打開後才可操作 | `SM_LearningBox_Boxcover` | `BP_S1007` |
| `EXTRACTOR.CANDLESTICK` | 燭台 | `KEY_TA` | `BP_S9008` |
| `EXTRACTOR.PLATFORM` | 機台前方地面的放置點 | `OBJNotch` | `BP_S9008` |
| `EXTRACTOR.SWITCH` | 機台側面的互動開關 | `SM_Extractor_Switch_Handle_Cube` | `BP_S9008` |
| `EXTRACTOR.OUTPUT` | 玻片取出處 | `ExtractorerResultNotch` | `BP_S9008` |
| `FURNACE.TOP` | 頂部材料槽 | `KEY_TA` | `BP_S1006` |
| `FURNACE.SLOT_COIN` | 金幣配方的玻片凹槽，只用於 MAIN-12 | `CoinNotch` | `BP_S1006` |
| `FURNACE.SLOT_PROJ` | 顯影玻片配方的玻片凹槽，只用於 MAIN-20 | `ProjNotch` | `BP_S1006` |
| `FURNACE.PRESS_TOP` | 可向下壓的上半部，兩種配方共用 | `SM_Fusion_Funsion_Cover` | `BP_S1006` |
| `FURNACE.BUTTON_COIN` | 金幣配方的按鈕（MAIN-13） | `SM_Fusion_ButtonCoin` | `BP_S1006` |
| `FURNACE.BUTTON_PROJ` | 顯影玻片配方的按鈕（MAIN-22） | `SM_Fusion_ButtonProj` | `BP_S1006` |
| `FURNACE.DOOR_COIN` | 金幣配方的出料門，左右兩扇（MAIN-13） | `SM_Fusion_DoorCoin_L`、`SM_Fusion_DoorCoin_R` | `BP_S1006` |
| `FURNACE.DOOR_PROJ` | 顯影玻片配方的出料門，左右兩扇（MAIN-22） | `SM_Fusion_DoorProj_L`、`SM_Fusion_DoorProj_R` | `BP_S1006` |
| `CALCULATOR.DRAWER_HANDLE` | 正面抽屜的螺旋把手；開啟抽屜前先操作 | `SM_Mixer_Spiral_Handle_Main` | `BP_S9001` |
| `CALCULATOR.DRAWER` | 正面抽屜；把手開啟後才可拉開 | `SM_Mixer_DrawerSlide_L_Main` | `BP_S9001` |
| `CALCULATOR.SLIDE_DRAWER` | 抽屜內的玻片槽，用於調整 | `CalculateNotch` | `BP_S9001` |
| `CALCULATOR.RAIL` | 左側滑軌 | `CA_SM_Mixer_Move`（Child Actor：`BP_S9003`） | `BP_S9002` |
| `CALCULATOR.DIAL` | 中央圓盤 | `CA_SM_Mixer_Turn`（Child Actor：`BP_S9004`） | `BP_S9002` |
| `CALCULATOR.TURNTABLE` | 右上轉盤 | `CA_SM_Mixer_Mirror`（Child Actor：`BP_S9005`） | `BP_S9002` |
| `CALCULATOR.RINGS` | 右下同心圓，含可滑動的旋鈕 | `CA_SM_Mixer_Scale`（Child Actor：`BP_S9006`） | `BP_S9002` |
| `CALCULATOR.COMBINE_SLOT_LEFT` | 螢幕左側門的合成槽 | `MixerLeftNotch` | `BP_S9001` |
| `CALCULATOR.COMBINE_SLOT_RIGHT` | 螢幕右側門的合成槽 | `MixerRightNotch` | `BP_S9001` |
| `CALCULATOR.COMBINE_HANDLE` | 上方橫向手把，向上推動進行合成 | `SM_Mixer_Co_Starter_Handle_Cube` | `BP_S9001` |
| `CALCULATOR.COMBINE_OUTPUT` | 合成後於上方升起的取片處 | `MixerResultNotch` | `BP_S9001` |
| `CALCULATOR.DEVELOP_COVER` | 上方扇形蓋，向下打開 | `SM_Mixer_Co-slide_Diamond_Main` | `BP_S9001` |
| `CALCULATOR.DEVELOP_SLOT` | 扇形蓋後方的顯影玻片槽 | `ProjLens_TA` | `BP_S9001` |
| `CALCULATOR.SCREEN` | 顯示圖形的螢幕 | `CA_GlassPreviewAns` | `BP_S9001` |
| `VERIFIER.SLOT` | 最終玻片槽 | `FinalNotch` | `BP_S9009` |
| `VERIFIER.HANDLE` | 手把，向下拉 | `SM_Pusher_Handle` | `BP_S9009` |

計算器的層級為 `BP_S9001` → Child Actor `CA_InteractPanel`（`BP_S9002`）→ 四個機關的 Child Actor（`BP_S9003`～`BP_S9006`）。
四個機關的數值不存在 `BP_S9002`，而是寫在抽屜玻片槽中玻片的 `Code_Distance`（RAIL）、`Code_Rotate`（DIAL）、`Code_Expand`（TURNTABLE）、`Code_Scale`（RINGS）（見 `steps.md` 第 4 節）。

## 6. optional（非推進道具）

可互動，但不是通關的必要條件。預設健檢不檢查，收到追加指令才檢查（`healthcheck.md` 第 4 節）。

### 依規則納入

| 規則 | 對象 | 識別方式 |
|---|---|---|
| 未登錄的 `R` 類 | `Map_Stage1` 中，BP Class 前綴為 `R`、且不是本表第 1 節 `DOC_*` 的實例。正式階段的文件編號為 `R1001`～`R1018`；部分物件尚未擺入場景，場景中未尋獲的就省略 | 以 BP Class 名稱指稱（例如 `BP_R1012`），不另編 ID |

`R` 類的互動流程：拿取 → 進入調查介面 `WBP_Inspector` → 退出後，`BP_READManager.StoreREAD Data` 把 `AvailableREADList`（`Map<Name, Bool>`）中對應的 Key 設為 true，該文件即可在 `WBP_READCollection` 閱讀；不進道具欄。`AvailableREADList` 的初始值受存檔影響，健檢以目前存檔狀態為基準（`binding-worksheet.md` 第 6 節）。

`BP_R1009`、`BP_R1011`～`BP_R1013` 另會推進 H 鍵提示的組別，見 `checkpoints.md`；仍不是通關條件。

### 個別登錄

規則以外、但想納入追加檢查的物件，每個一列。ID 格式為 `OPT_<名稱>`。

| ID | 中文名稱 | 識別類型 | bp_class | 說明 |
|---|---|---|---|---|
| `OPT_S1005` | 酒的產地地圖 | UNIQUE | `BP_S1005` | 沒有拿取過程，Zoom In 成立後即解鎖 `S1005`（開發人員確認，2026-12-25）。底下的 Child Actor 要拿取才會解鎖，屬 `R` 類規則。DT 列：`Chapter 1`、`DefaultUnlock False`、第 7 頁左 |
| `OPT_S1008` | 最終圖形提示 | UNIQUE | `BP_S1008` | Zoom In 後觸發 Dialogue，第一次完成 Dialogue 後解鎖 `S1008`（開發人員確認，2026-12-25）。DT 列：`Chapter 1`、`DefaultUnlock False`、第 9 頁左；場景中未尋獲就省略 |
| `OPT_S9003` | 計算器提示紀錄 - 位移 | — | `BP_S9003` | 暫時沿用，之後會改由其他 `R` 類道具解鎖，不在目前的修改範圍內（開發人員決定，2026-12-25）。`S9003` 是 `DT_READInfoTable` 中 `DefaultUnlock = True`、`Chapter 1` 的列，遊戲開始時就已解鎖；`BP_S9003` 是計算器滑軌的 Child Actor，本身沒有解鎖呼叫。檢查方式：只確認 PIE 開始時 `AvailableREADList[S9003] = true`，不做互動檢查 |

## 7. 同 Class 多實例的初始座標

僅在同一個 Class 有多個實例、且尚未加上 Actor Tag 時使用，單位為 cm。
目前已登錄的物件皆為一個 Class 一個實例，不需填寫。

| ID | 關卡 | 初始座標 (X, Y, Z) | 容許誤差 | 已加 Tag |
|---|---|---|---|---|
| | | | | |

## 8. 不收錄的 Class

開發人員確認存在於場景、但不影響解謎，不列入步驟。

| BP Class | 實例數 | 說明 |
|---|---|---|
| `BP_K1002` | 1 | 目前不開放互動。是驗證成功後顯示的最終物件（`BP_S9009` 的 Child Actor `FinalItemMesh`） |
| `BP_NoteBook` | 1 | 非互動物件，是 `WBP_READCollection` 的 Studio 投影用模型（開發人員確認，2026-12-25） |

`BP_S1001`、`BP_S1002` 未實例化於場景；`BP_S9007` 不存在。
`O`、`E` 類沒有未登錄的物件。正式階段的 `R` 類依第 6 節規則歸為 `optional`，不列於此。`BP_S1005` 改登錄於第 6 節（2026-12-25）。
`BP_K1002` 若日後開放互動，且不屬於通關條件，改登錄於第 6 節。
