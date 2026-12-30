# 路線圖

> 本 repo 後續工作的單一真相源。做完一項，就在同一個 commit 刪掉那一列；新工作只加在這裡。
> 現況段的數字是 2026-11-08 依 `main` `d91332a` 查的快照，開工前先重查 GitHub。

## 現況

`chatgpt-sidebar` 是 Chrome MV3 側邊欄擴充功能：把目前分頁或選取文字組成摘要／翻譯／解釋／大綱提示詞，寫進使用者自己已登入的 ChatGPT 輸入框（`AGENTS.md:7-9`）。`manifest.json:5` 為 0.5.11，與 GitHub Release 及商店公開版一致。
健康：open issue 0、open PR 0、Dependabot 與 code scanning 告警 0，CI／CodeQL／Pages 在 `main` 最近一次皆 success（2026-10-29 `gh` 查詢）。
v0.5.11 已於 2026-10-29 發 GitHub Release（`6e25686a36f1`），同日上傳 Chrome Web Store，已通過並公開（2026-10-30 查公開頁版本 0.5.11）。

## 近期：可以直接動手

| 項目 | 為什麼 | 驗收方式 | 建議執行者 | 證據 |
| --- | --- | --- | --- | --- |
| 在 Chrome Developer Dashboard 把商品「詳細說明」換成 `docs/STORE_LISTING.md` 的新文案 | 2026-12-31 分開核對公開頁兩段文字。英文短句列出四項，繁中詳細說明仍只提摘要。[草稿](docs/STORE_LISTING.md#詳細說明)已補齊手動送出和資料去向，待授權刊登。換文案要登入 Google 帳號進 [Chrome Web Store Developer Dashboard](https://chrome.google.com/webstore/devconsole) | 商店公開頁的繁中詳細說明列出摘要、翻譯、解釋與大綱，並說明先選字、由使用者決定是否送出（重抓 `https://chromewebstore.google.com/detail/chatgpt-sidebar-embedded/kilnbieekgofpkgbhohmogcjkebfflkd?hl=en` 核對）；`docs/STORE_LISTING.md` 的「狀態」行同一個 commit 更新；不需新 zip、不 bump 版本 | 維護者（登入 [Developer Dashboard](https://chrome.google.com/webstore/devconsole)） | [商店更新步驟](docs/STORE_LISTING.md#有空再改的商品說明不需新-zip不出新版)、`docs/STORE.md:12`、`docs/DECISIONS.md:6` |

## 中期：等條件成立再做

| 項目 | 觸發條件 | 驗收方式 | 建議執行者 | 證據 |
| --- | --- | --- | --- | --- |
| 更新 `content.js` 的 ChatGPT 輸入框選擇器與貼上策略 | 實機出現「無輸入框」「寫入逾時」「寫入失敗」，或 ChatGPT 再改變長文 paste 的處理方式 | 在側邊欄 iframe DevTools 找到實際節點並補進 `docs/DEVELOPMENT.md` 選擇器表；`tools/tests/content.test.mjs` 先有重現紅燈再轉綠；實機長提示詞寫入成功 | Claude Opus | `docs/DEVELOPMENT.md:114,120-133`、`REVIEW.md` 本機實測表「未來 DOM 改版」列、`2393b86` |
| 驗證 Cloudflare 擋下（HTTP 403）時的「需驗證」狀態列流程 | 維護者實機遇到 Cloudflare 驗證頁 | 側邊欄顯示「需驗證」，在一般分頁完成驗證後重試可恢復；結果寫回 `docs/DEVELOPMENT.md` 該段，並刪掉「無法穩定重現」註記 | 維護者 | `docs/DEVELOPMENT.md:99`、`REVIEW.md` 本機實測表 |
| 自訂或更多動作按鈕 | 維護者明確要求這個產品方向（`AGENTS.md` 不把它列入需決策清單，但屬於產品範圍擴張） | 設定頁可新增動作並存進 sync 儲存；單項超過 8 KB 時顯示錯誤（沿用 `1873aa4` 行為）；對應單元測試綠 | Claude Sonnet | `AGENTS.md:7-9`、`CHANGELOG.md` v0.5.11 段儲存失敗一條 |

## 刻意不做

| 不做什麼 | 理由 | 什麼情況下重新考慮 |
| --- | --- | --- |
| 代管 OpenAI API、自建摘要後端、把頁面內容送到本專案伺服器 | 與產品邊界衝突：無 hosted backend、不代管金鑰與登入態（`AGENTS.md:13`） | 維護者明確改變產品定位並先更新 `AGENTS.md` 與隱私政策 |
| 未經使用者確認自動送出訊息、繞過付費牆、自動化濫發 | 提示詞預設只寫入輸入框（`AGENTS.md:15-16`） | 同上，且屬「需要明確產品決策」（`AGENTS.md:22-31`） |
| 引入 bundler、框架或 `package.json` | 維持無建置系統的小型純 JS extension（`AGENTS.md:71`） | 出現原生 JS 無法合理處理的需求，且維護者同意 |
| 縮小 DNR 對全瀏覽器 `chatgpt.com` 移除 CSP／XFO 的範圍，或改成非 iframe 嵌入 | iframe＋DNR 是側邊欄體驗的前提，且列為需產品決策（`AGENTS.md:26`）；錨定修正已進 `main`（`0ddbf08`） | 商店審查要求，或出現不依賴移除標頭的嵌入方式 |

## 維護方式

自有 repo，直接推 `main`（`AGENTS.md:70`）。依賴面只有 workflow 釘住的 actions，由 Dependabot 每週一開 PR；合併前先讀 `gh pr diff`（`AGENTS.md:77`）。發版只在維護者決定時進行，純文件與內部整理不 bump 版本。
