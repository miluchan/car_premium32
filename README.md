# 汽車險報價投保（B2B）：出單寫入保批單帳款檔

| 檔案 | 說明 |
|---|---|
| `src/App.js` | 標題加（B2B）；出單（線上出單／報價查詢的出單鈕）繳費後呼叫 issue-policy-b2b，成功才顯示保單生效說明並列出 CC／AC 保單號碼；接收選單帶來的業代憑證 |
| `supabase/car-b2b.sql` | quote_full_records 新增 cc_policy_no、ac_policy_no、issued_at |
| `supabase/functions/issue-policy-b2b/index.ts` | Edge Function：讀報價單 → 呼叫住火 /api/external（來源 car-b2b、需業代憑證）→ 回寫保單號碼、改已出單 |

## 部署順序
1. 住火系統 v15 推上 GitHub（選單 B2C／B2B、B2B 業代憑證檢查）
2. Supabase car-insurance-system：SQL Editor 執行 `car-b2b.sql`
3. Edge Functions → Deploy a new function → Via Editor → 名稱 `issue-policy-b2b`，貼上 `index.ts` → Deploy → Details 關閉 Verify JWT
   （Secrets 的 LEDGER_API_URL、LEDGER_API_KEY 理賠時已設定，同一專案共用，不用再設）
4. 用 `src/App.js` 取代 car_premium32 GitHub 上的檔案
5. B2C 網投（bluesky-online-quota）src/App.js：把「📋 汽車險報價系統」改成「📋 汽車險報價系統（B2C）」
