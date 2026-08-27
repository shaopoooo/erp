# CLAUDE.md — ERP（暫名 `erp`，識別碼待定）

> **專案狀態：探索階段（2026-08-28 開檔）**——定位未定。本檔先立工作規範與骨架；
> 規範範本 vendored 自 truescale（`~/Documents/project/yfa/truescale`），
> **與技術棧綁定的規範（backend/frontend）刻意未搬**（棧待重新評估）。

## 🌐 Communication Rules（溝通守則）

- 一律使用**繁體中文**與使用者溝通，包含所有說明、摘要、retro。
- 程式碼註解、變數、Git commit message 用英文，但用中文解釋其用途。

## 0. 專案狀態與待裁項（重要！）

**★ 執行模式：純 PM（沿用 truescale 2026-08-04 定案）**——主持人**不寫任何一行程式**，
實作全部交 AI agent；他負責**規格、審查、整合、決策、驗證**。三個直接後果照搬：

1. **規格必須寫得死**——交給 agent 前先想清楚並寫下來，規格書＝agent 的施工圖。
2. **費率按主持人自己的時間算，不按總工作量**——agent 的成本是 token，
   兩者放同一個分母是算法錯誤。
3. **必須投資驗證機制**——不寫程式就讀不出某些錯（金額算錯不 crash、輸出「看起來差不多」、
   留痕/租戶隱形破口）。儀器分散在各階段建立，⛔ 不可集中在收尾。

**🔴 待裁項（開工前必須先定的，依序）**：

| # | 待裁 | 為什麼要先定 |
| --- | --- | --- |
| 1 | **產品定位**（自家內部營運／給客戶體系的產品／通用 SaaS） | 決定租戶模型、部署形態、要不要送審流程 |
| 2 | **品牌與技術識別碼**（DB schema、npm 名、domain） | 之後所有東西依賴它，改名很貴（truescale 教訓：roomscan 汰換花了一輪） |
| 3 | **技術棧** | truescale 棧（Hono + Drizzle + PG15 + React + TS strict）是**預設候選**——型別安全端到端＝純 PM 模式的免費儀器；ERP 表單密集，前端狀態/資料層要重新評估 |
| 4 | 第一個使用者／第一條要救的流程 | 對標 truescale 的「止血」定位法：先找到痛，不先蓋通用平台 |

**下一步**：`grill` 逼問定位 → 寫規格 → 棧定案 → 從 truescale 搬 `backend.md`/`frontend.md` 並調整。

**估算紀律（truescale 2026-08-27 實測係數，開報價前必讀）**：
七筆積欠範圍入帳實測＝漏估 5.7%／低估 4.8%／新要求 2.7%／缺陷 0.9%＝**膨脹 14.0%**，
且**沒有一筆估得太多** ⇒ 🔒 **新案報價取區間上緣，不取中值**。
出處：truescale 專案 2026-08-27 內部記帳實測（原始資料在該專案本機文件，不在本 repo）。

## ⭐ 規格缺口判準（純 PM 模式核心，truescale 裁定⑤移植）

agent 遇規格缺口時，判準是「**錯了會不會有錯誤訊息**」：

| 缺口性質 | 做法 |
| --- | --- |
| 錯了**測試會紅、畫面看得見** | ✅ 自己決定＋在回報裡**單獨列出**（⛔ 不可藏在敘述裡） |
| 🔒 錯了**不會有任何錯誤訊息**——計價／金額／留痕／租戶隔離／對外承諾措辭 | ⛔ **停下來問，不自行發明** |

## 規則載入原則

- 所有 `.claude/rules/*.md` 自動載入並生效。
- ⚠️ `rules/_baseline.md` 由 `~/.claude/templates/project-baseline/sync.sh` 同步，**不要直接改**；
  要覆蓋某條 → 寫進本檔或其他 `rules/*.md`，**專案永遠贏**。引用 baseline 用**節名**不用編號。
- 🔒 baseline 相關裁決（沿 truescale）：任何文件講「自己做」時，**「自己」＝主控（本對話），
  ⛔ 不含主持人**；「規格給重點不必窮盡」⛔ 不適用（純 PM 要寫死）；
  「跑全套測試留到驗收」⛔ 不適用於**建儀器**（驗證機制各階段建立）。
- 目前啟用：`architecture.md`（FC/IS 與 OOP/FP 選用判準）／`naming.md`／`security.md`／
  `testing.md`／`parallel.md`／`interop.md`／`markers.md`
  （皆為 truescale 規範的**去棧化**版本，來源與裁定日期見各檔頭）。
- ⛔ **`backend.md`／`frontend.md` 尚未建立**——棧定案後從 truescale 搬並調整。
  **在分層規範就位前不開後端／前端施工**（綠地第一天全量生效是 truescale 驗證過的紅利，別放棄）。

### Agent 分工（`.claude/agents/`，範本五角色）

| agent | 模型 | 職責 |
| --- | --- | --- |
| `probe` | haiku | 查證與量測（唯讀，回數字＋出處） |
| `grill` | opus | 規格定案前的魔鬼代言人：只問問題、不提方案 |
| `planner` | opus | 已拍板規格 → 施工計畫＋型別契約（凍結給並行 agent；契約標記用 🧩，見 `markers.md`） |
| `implementer` | sonnet | 照施工圖實作＋測試；判斷密集者派工時個別升級 |
| `reviewer` | opus | 抓測試抓不到的：自行發明的決策、兩份實作、隱形錯、承諾禁語、留痕/租戶 |

> ⚡ agent 定義一定要寫 `model:`（沒寫會繼承主控——truescale 實測六條旗艦並行一小時 ≈ 90 萬 tokens）。

## 任務管理原則

- 待辦統一在 `.claude/tasks.md`；**工時與施工帳本**在 `.claude/ledger.md`（append-only）——
  每次 agent 完工必記 tokens／耗時／驗收；派工要宣告功能項歸屬。
- **需要主持人眼睛／裁示的事一律進 `.claude/verify-queue.md`**，⛔ 不在對話裡臨時問
  （主持人時間是費率的分母，零散打斷比批次昂貴）。
- 決策紀錄（ADR）→ `docs/decisions/`（`YYYY-MM-DD-slug.md`）。

## 技術棧（待定）

| 層 | 現況 |
| --- | --- |
| 後端／DB／前端 | **待評估**。預設候選＝truescale 棧（Hono + Drizzle + PostgreSQL 15 + React + Vite） |
| 語言 | 若走 TypeScript：**strict mode，禁止 `any`**（不待裁，直接生效） |
| 輸出（報表/單據） | ERP 幾乎必有 Excel／PDF 輸出——`interop.md` 的判官與良品表**動工前先填滿** |
