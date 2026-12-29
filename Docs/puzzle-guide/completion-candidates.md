# 正式階段 completion 確認紀錄

> 32 項已由開發人員全部確認，並寫入 `steps.md`（2026-12-25）。本檔只作紀錄，內容以 `steps.md` 為準。

供開發人員確認 MAIN-01～32 的完成判定。**確認後才寫入 `steps.md`**，並把該步驟的 `status` 改為 `VERIFIED`。

* 依據：藍圖節點圖（DSL）與 PIE 實測，2026-12-25。
* 道具欄 = `BP_StudioManager`：道具在 `Data_ITEM`，單片與合成玻片都在 `Data_GLASSunite`，以 `ThisOBJtype` 區分（單片 `GLASSBASE`、合成 `GLASSUNITE`）。
* 藍圖未註明路徑者，皆位於 `/Game/Project/BluePrints/InteractOBJ/`。
* 「確認」欄請填 ✅、❌ 或修改意見。

## 先決定：`entry` 的寫法

`README.md` 的 `entry` 只有 `CALL`、`SET_VAR`、`NONE`。正式階段多數步驟由 Tick 或拖曳判斷，依定義只能填 `NONE`（無法單獨執行）；但實測時可以用模擬互動觸發，不需要抽成 function。

**建議**：新增 `INTERACT`，意思是「以實際互動觸發，再檢查條件」，並套用到下表全部 32 個步驟。下表的「判定入口」只供追查問題，不要直接呼叫：直接呼叫會略過道具消耗或擺放，屬於「直接設定結果」。

確認：開發人員同意，前提是不損及已驗證內容的原意（2026-12-25）。原有的 `CALL`、`SET_VAR`、`NONE` 定義與教學階段的步驟都沒有改動。

## A. 取得道具

判定入口都是 `BP_FirstPersonCharacter.ITEMDetach` → `BP_StudioManager.StoreITEM Data`，在**關閉調查介面時**才寫入道具欄。

|步驟|完成條件|把握|確認|
|-|-|-|-|
|MAIN-01|`Data_ITEM` 含 `K1001`|高|✅|
|MAIN-02|`Data_ITEM` 含 `E1001`|高|✅|
|MAIN-03|`Data_ITEM` 含 `K1005`|高|✅|
|MAIN-04|`Data_ITEM` 含 `E1002`|高|✅|
|MAIN-05|`Data_ITEM` 含 `E1003`|高|✅|
|MAIN-14|`Data_ITEM` 含 `K1006`，且 `K1003` 已移除|高|✅|

## B. 提取器 `BP_S9008`

|步驟|判定入口|完成條件|把握|確認|
|-|-|-|-|-|
|MAIN-06|`InteractiveUnlocked`|`bCandleIsSet = true`，且 `K1001` 已移除|高|✅|
|MAIN-07|`Check Extract Request`|`Data_GLASSunite` 含 `SplineTotem = BP_Sp1001_Fire` 的單片玻片|高|✅|
|MAIN-08|同上|同上，`BP_Sp1003_Fuel`|高|✅|
|MAIN-09|同上|同上，`BP_Sp1002_Catalyst`|高|✅|
|MAIN-15|同上|同上，`BP_Sp1004_Sun`|高|✅|

## C. 計算器 `BP_S9001`：調整

判定入口都是取出玻片時的 `BP_S9002.CollectGLASSCodeFromEachFunc`。完成條件都是：玻片取回道具欄，且四個 `Code_*` 都落在該解答的可接受值內。

|步驟|玻片|解答|把握|確認|
|-|-|-|-|-|
|MAIN-11|`BP_Sp1001_Fire`|SOL-01|高|✅|
|MAIN-16|`BP_Sp1003_Fuel`|SOL-02|高|✅|
|MAIN-17|`BP_Sp1004_Sun`|SOL-03|高|✅|
|MAIN-24|`BP_Sp1001_Fire`|SOL-04|高|✅|
|MAIN-25|`BP_Sp1002_Catalyst`|SOL-05|高|✅|
|MAIN-26|`BP_Sp1003_Fuel`|SOL-06。沿用 MAIN-16 的玻片時，直接視為完成|高|✅|
|MAIN-27|`BP_Sp1004_Sun`|SOL-07。沿用 MAIN-17 的玻片時，直接視為完成|高|✅|

## D. 計算器 `BP_S9001`：合成與顯影

|步驟|判定入口|完成條件|把握|確認|
|-|-|-|-|-|
|MAIN-18|`MixGlassMerge`|`Data_GLASSunite` 含一片 `GlassValue` 為 2 筆（`Fuel`、`Sun`）的玻片|高|✅|
|MAIN-23|`InteractiveUnlocked` → `BP_Sp1099_ProjAns.SwitchProjAnsVisibility(true)`|`K1004` 已從 `Data_ITEM` 移除，且螢幕顯示最終圖形|**中**：顯影玻片已實測可嵌入，但畫面上的圖形沒有截圖確認，也沒有找到專用的狀態變數|✅|
|MAIN-28|`MixGlassMerge`|`Data_GLASSunite` 含 2 筆的合成玻片（建議路徑為 `Fire`、`Catalyst`）|高|✅|
|MAIN-29|同上|同上（建議路徑為 `Fuel`、`Sun`）。可用 MAIN-18 的玻片代替|高|✅|
|MAIN-30|同上|`Data_GLASSunite` 含一片 `GlassValue` 正好 4 筆、來源各一，且全部符合 SOL-04～07 的玻片。不看順序與 `OBJSerialCode`。成立時，MAIN-24～29 一併視為完成|高|✅|

## E. 鎔鑄器 `BP_S1006`

`DoorProgress`：0 = 尚未鎔鑄、1 = 金幣完成、2 = 顯影玻片完成。

|步驟|判定入口|完成條件|把握|確認|
|-|-|-|-|-|
|MAIN-10|`InteractiveUnlocked`|`DoorProgress = 0` 時 `bLiquidIsSet = true`，且 `K1005` 已移除|高|✅|
|MAIN-12|`Fusion Start Check Match Code(true)`|`bCoinSideGlassIsSet = true` 且 `bGlassCodeIsMatch = true`|高|✅|
|MAIN-13|`CheckState-Button Coin ` → `FusionDoorUnlock(true)`|`DoorProgress >= 1`，且 `Data_ITEM` 含 `E1004`、`K1003`|高|✅|
|MAIN-19|`InteractiveUnlocked` → `AmpouleStartPour`|`DoorProgress = 1` 時 `bLiquidIsSet = true`，且 `K1006` 已移除|高|✅|
|MAIN-20|`Fusion Start Check Match Code(false)`|`bProjSideGlassIsSet = true` 且 `bGlassCodeIsMatch = true`|高|✅|
|MAIN-21|`CoinNotch` 的 `PickOutGLASS`|`CoinNotch.REF_InsertedGLASS` 為空，且 `Data_GLASSunite` 含 `BP_Sp1001_Fire` 的單片玻片|高|✅|
|MAIN-22|`CheckState-Button Proj` → `FusionDoorUnlock(false)`|`DoorProgress = 2`，且 `Data_ITEM` 含 `K1004`|高|✅|

`bGlassCodeIsMatch` 兩側共用，只代表目前視角那一側的結果，所以 MAIN-12、20 要在該側的視角內讀取。

## F. 驗證器 `BP_S9009` 與通關

|步驟|判定入口|完成條件|把握|確認|
|-|-|-|-|-|
|MAIN-31|`Certify Start Check Match Code`|`bGlassCodeIsMatch = true`（放入玻片時就會判定，不必拉手把）|高|✅|
|MAIN-32|`Check_CreateFinalItemRequest`；通關畫面由 `BP_S1004.StageCompleteTA` 觸發|`bFinalItemIsCreate = true`，且 `WBP_Stage1Clear` 顯示|高|✅|



