# ERP、Agent Business Ledger 與 Orchestral 系統架構圖

狀態：Draft  
日期：2026-06-05  
目的：把 F&B Order Operations Package 裡的 ERP、Agent Business Ledger、Orchestral、AI Agent、外部通道與人類使用者關係整理成一張可討論的系統架構圖。

## 1. 直接結論

Agent Business Ledger 是 AI-native ERP 的業務資料核心與 deterministic business operation boundary；Orchestral 是 AI workflow / mission / bridge 的執行與治理層；客戶既有 ERP 是 Phase 1 的上游主資料來源與下游匯出目標。

Phase 1 不應讓 AI 或 Orchestral 直接寫 ERP，也不應讓 Orchestral 直接讀寫 Ledger database。正確邊界是：

```text
外部通道 / 任務 / AI Agent
  -> Orchestral mission 或 bridge runtime
  -> Ledger Domain Tools
  -> Ledger Domain Operations API
  -> Ledger deterministic domain services
  -> Ledger persistence / audit / export artifact
  -> ERP-ready file 或未來 ERP adapter
```

## 2. 系統總覽圖

Archify 圖檔：[開啟系統總覽圖](archify/erp-ledger-orchestral-overview.html)

## 3. 訂單作業主流程

Archify 圖檔：[開啟訂單作業流程圖](archify/order-operations-flow.html)

## 4. 主資料與匯入流程

Archify 圖檔：[開啟主資料與匯入流程圖](archify/master-data-import-flow.html)

## 5. 責任邊界

| 區塊 | 責任 | 不負責 |
| --- | --- | --- |
| Customer ERP | 既有 ERP 操作、主資料輸出、Phase 1 訂單檔案匯入目標 | AI parsing、human review queue、agent workflow、Ledger audit |
| Miaolin / Customer Import Tool | 讀取客戶 ERP API 或檔案、轉成 Ledger canonical artifact、產生 validation report | 直接寫 Ledger DB、執行 domain business decision |
| Agent Business Ledger | canonical business state、Domain Operations API、policy gate、pricing/mapping/order/export/audit、review inbox | AI mission planning、外部聊天 runtime、取代所有傳統 ERP 模組 |
| Orchestral | mission lifecycle、bridge session、agent execution、human-in-loop workflow、artifact and mission audit | 直接讀寫 Ledger DB、直接做 ERP business mutation、決定 authoritative price/SKU/customer |
| Domain Tools | Agent 可呼叫的安全工具層，將 Orchestral context 轉成 Ledger API call | 繞過 Ledger API、信任 AI 傳入 tenant/actor/policy result |
| Ledger Dashboard | 操作員工作台、review、order workspace、import/export batch status、tenant settings | Orchestral mission dashboard 或 agent runtime |

## 6. 使用者與身份模型

| 使用者 / Actor | 主要入口 | 權限來源 | 典型動作 |
| --- | --- | --- | --- |
| B2B 買方 / 客戶窗口 | LINE、WhatsApp、email、web | Domain binding / conversation actor binding | 送訂單、補充缺漏資訊、確認需求 |
| 業務助理 / 訂單操作員 | Ledger Dashboard | Ledger tenant membership | 修正 SKU、處理缺漏、建立/確認訂單 |
| 主管 / 審核者 | Ledger Dashboard | Ledger tenant role / approval policy | 批准例外、處理高風險 duplicate 或 price override |
| 倉儲 / 出貨操作 | Ledger Dashboard 或 ERP | Ledger role / ERP role | 查看 confirmed/exported order、追蹤出貨風險 |
| Tenant Admin / Import Manager | Ledger Dashboard | Ledger role | 管理 import source、API key、批次核准、設定 tenant policy |
| Forward Engineer / Support | Ledger Dashboard、Orchestral Dashboard | Audited support role | 協助上線、調整 mapping/template、排查 integration/job |
| AI Agent | Orchestral mission/bridge runtime | Mission-scoped service actor + Ledger AI Agent identity | 呼叫 Domain Tools、產生草稿與安全建議 |
| Import User | Miaolin Import Tool / job | Ledger Import API key | 上傳 canonical NDJSON artifact |
| ERP User | Customer ERP | ERP 本身權限 | 匯入訂單檔、查 ERP 財務/會計/庫存結果 |

Ledger local auth 與 Orchestral SSO 都只是 human authentication path。登入後是否能看或改 Ledger business data，仍由 Ledger 自己的 tenant membership、role、permission、API key 與 service actor 決定。

## 7. 設計原則

- AI 可以解讀、草擬與建議，但 authoritative customer、SKU、price、stock、confirmation、export decision 必須由 Ledger deterministic services 產生。
- Orchestral 負責 AI 任務如何跑；Ledger 負責業務資料是否可以被讀、被改、被匯出。
- ERP adapter 是邊界，不是核心模型。不要把 Ledger hardcode 成某一種 Digiwin CSV shape。
- Human review 是正常流程的一部分，不是例外補丁。
- 每個 import、mapping lock、price lock、review decision、order mutation、export artifact 都要有 audit evidence。
- Tenant、actor、permission、policy、idempotency 不接受 AI payload 或外部 request body 任意覆寫。
