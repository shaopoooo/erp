# 安全性原則

> 移植自 truescale（去棧化）。ERP 的資料敏感度（客戶、價格、應收付）比一般專案高，
> 留痕與租戶那兩節是本體不是配件。

## 機密管理

- 私鑰與 API Key 僅存於 `.env`，**絕對禁止** commit（`.env.example` 可 commit，不得含真實值）。
- 服務端金鑰（service role 級）只能存在於後端環境，絕不可進前端 bundle。
- 所有外部呼叫必須有錯誤處理與統一錯誤回傳格式。
- 自管 token 一律存 **httpOnly cookie**，禁止 localStorage；需要登入的 API 在後端逐路由掛
  auth middleware，⛔ 不可只靠前端路由守門。

## 租戶隔離與權限（若定位含多租戶／多角色，第一天生效）

- **每張表帶租戶欄位**；repository 的 list／find 一律收租戶參數，不提供「不帶租戶」版本
  （跨租戶檢視是明確的另一支函數，命名標明）。
- **禁止信任 client 傳入的租戶／身分參數**——一律由登入身分（session/JWT）在後端推導。
- 角色過濾在後端做，⛔ 不可只靠前端隱藏。
- SQL 一律透過 ORM 參數化，禁止字串拼接。
- ⚠️ 開發期若建了無認證旁路（DEV_ROLE 之類），🔒 **正式環境必須鎖死**且列為部署前置，
  ⛔ 不是「有空再說」（truescale S1/S2 教訓：建的當天就要排收斂時機）。

## 留痕（ERP 核心）

- **責任歸屬欄位只可新增紀錄，不可就地覆蓋**——誰／原值／新值／何時。
  折讓、改價、沖銷、覆寫這類動作都是爭議時的證據。
- 篩選過的讀＋全量取代的寫＝靜默刪除（baseline 通用工程律）——批次匯入/更新必配快照與還原。

## 套件供應鏈（node 生態適用；換生態則等價移植）

- **版本年齡**：只用發佈超過 **7 天**的版本（`npm view <pkg> time --json` 確認）。
- **精確版本號**：禁止 `^`、`~`；lock 檔內也必須全為精確版本。
- 正式環境與 CI 一律 `npm ci`，禁止 `npm install`。
- 改動 dependencies 後：`rm -rf node_modules package-lock.json && npm install && npm ci --dry-run`
  驗證 lock 一致再 commit。
