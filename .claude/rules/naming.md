# 命名慣例

> 移植自 truescale（去棧化；TS 細節在棧定案前先照走，若換語言等價移植）。

## 函數前綴（語意固定，不可混用）

| 前綴 | 語意 |
| --- | --- |
| `get*` | **一定拿得到**；拿不到就丟錯或回預設值 |
| `find*` | **可能拿不到**，回 `T \| null` |
| `list*` | 回陣列 |
| `fetch*` | **只用於跨網路／外部服務**；本地計算與 DB 查詢不要用 |
| `compute*` / `calc*` | 純計算，無副作用 |
| `plan*` | **回「打算怎麼做」的決策物件，本身不執行**——計價、配額、匯入分析這類都寫成 plan：決定與執行分開，才能用 fixture 做純資料回歸 |
| `assert*` | 不符就丟錯，成功時無回傳 |

## 布林

一律 `is` / `has` / `can` / `allow` / `requires` 前綴。

## 檔名與型別（TypeScript）

- **判準是「有沒有 `export class`」**：React 元件 `PascalCase.tsx`；有 `export class` 才
  `PascalCase.ts`；純函數模組 `camelCase.ts`（新檔幾乎都該是這種）；hooks `use` 前綴。
- 優先用 `interface`；只有 union／交叉／mapped type 才用 `type`。
- zod schema：`<動作><資源>Schema`（`CreateOrderSchema`），不要只叫 `UpdateSchema`。
- strict mode，**禁止 `any`**。

## 常數與其他

- 常數：`UPPER_SNAKE_CASE`
- DB 表名：`snake_case` 複數（`orders`、`order_lines`）
- API 路徑：`kebab-case`、資源複數；動作端點 `POST /<資源>/:id/<動詞>`（動詞放最後）
