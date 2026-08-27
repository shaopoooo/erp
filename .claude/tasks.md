# Tasks — ERP（暫名）

> 待辦與現行裁定放這裡；工時與施工記錄 → `.claude/ledger.md`（append-only）；
> 需要主持人眼睛／裁示的 → `.claude/verify-queue.md`。

## 探索階段待辦（依序）

- [ ] **1. 定位定案**：跑一輪 `grill`——自家內部營運／給客戶體系的產品／通用 SaaS？
      第一個使用者是誰？要救的第一條流程是什麼（對標 truescale 的「止血」定位法）？
- [ ] **2. 品牌與識別碼**：品牌名／技術識別碼（DB schema、npm 名、domain 可註冊性）。
      🔒 先定再開工——之後所有東西依賴它（truescale 的 roomscan→truescale 汰換教訓）。
- [ ] **3. 技術棧評估**：預設候選＝truescale 棧（Hono + Drizzle + PG15 + React）。
      ERP 特有的評估點：表單密集（前端狀態/資料層）、報表輸出、權限粒度、既有系統匯入。
- [ ] **4. 棧定案後**：從 truescale 搬 `backend.md`／`frontend.md` 並調整（分層規範就位前不開施工）。
- [ ] **5. 範圍與報價**（若對外收費）：估算取區間上緣（truescale 2026-08-27 係數：膨脹 14%、無一筆高估）。

## 已裁定

- 執行模式＝純 PM（主持人不寫任何一行程式）— 2026-08-28，沿 truescale。
- 規範 vendored 自 truescale（去棧化六支＋baseline＋五 agent）— 2026-08-28。
