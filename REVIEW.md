# Project Review 2026-08-27

## 結論

`v0.5.11`（2026-10-29）已發 GitHub Release：修好「顯示已寫入、輸入框卻是空的」，並含 postMessage 來源比對、DNR 錨定等修正。Chrome Web Store 已通過並公開 v0.5.11（2026-10-30 查公開頁，更新日期 2026-10-29；公開頁見 [`docs/STORE.md`](docs/STORE.md)）。2026-12-31 已另送審繁中詳細說明，公開頁待複核。

### 2027-01-01 商店公開頁驗收

台灣時間 02:18 讀取[公開商品頁](https://chromewebstore.google.com/detail/chatgpt-sidebar-embedded/kilnbieekgofpkgbhohmogcjkebfflkd?hl=en)。Overview 的繁中詳細說明與 `7c1371fdb4` [送審全文](docs/STORE_LISTING.md#詳細說明)逐字相符，726 字的 SHA-256 也與[送審紀錄](docs/STORE_LISTING.md#詳細說明送審紀錄)一致。公開頁已說明摘要、翻譯、解釋、大綱、選取文字的條件、手動送出、資料去向和 clickjacking 風險。英文簡短說明和 v0.5.11 版號未變。

### 2026-12-31 商店詳細說明與資料去向

送審前的[公開商品頁](https://chromewebstore.google.com/detail/chatgpt-sidebar-embedded/kilnbieekgofpkgbhohmogcjkebfflkd?hl=en)為 v0.5.11。Overview 的英文短句已列四項，下一段繁中詳細說明只提摘要。比對 `1b9548b44e` 的[草稿](docs/STORE_LISTING.md#詳細說明)時，手動送出和資料去向寫在其他欄位，單獨複製詳細說明會漏掉兩者。

本次依 [panel.js](panel.js)、[content.js](content.js) 和[隱私權政策](docs/privacy.html)補進可直接貼用的段落。檢查時只取詳細說明文字區塊，確認四項功能、翻譯與解釋的選字要求、使用者決定是否送出、送出後的資料處理及嵌入風險。

2026-12-31 依授權只送審 `7c1371fdb4` 的繁中詳細說明。後台草稿與公開套件均為 v0.5.11，權限清單一致。儲存重載與送審後兩次讀回的 726 字，SHA-256 均與[送審全文](docs/STORE_LISTING.md#詳細說明送審紀錄)相符。後台已確認提交，狀態為「待審查」。未上傳套件，其他商品欄位維持原值。

### 2026-12-30 商店文案覆核

- 對照 `d3c07bc` 與 2026-12-28 的[商店公開頁](https://chromewebstore.google.com/detail/chatgpt-sidebar-embedded/kilnbieekgofpkgbhohmogcjkebfflkd?hl=en)查核紀錄。英文簡短說明已提到四項功能，繁中詳細說明只介紹「摘要當前頁面」。
- [詳細說明草稿](docs/STORE_LISTING.md#詳細說明)已包含摘要、翻譯、解釋、大綱、選字需求與隱私風險。本輪未登入 Dashboard 或刊登。刊登後須檢查繁中詳細說明本身，不能只看英文簡短說明。套件維持 v0.5.11。

### 既有發行紀錄

2026-10-29 維護者實機發現：v0.5.10 與當時的 `main` 都會「顯示已寫入、輸入框卻是空的」（ChatGPT 把長的純文字 paste 轉成附件）。`main` 已修（`2393b86`，2026-10-29；改用 HTML paste 並讀回驗證，見 CHANGELOG v0.5.11），這是發 v0.5.11 修補版的主要理由。

## 本機實測（維護者）

| 項目 | 結果 |
| --- | --- |
| 已登入 → `/chat` → 提示詞寫入 | **勉強可接受**（速度） |
| Notion 等頁翻譯／解釋／大綱 | **v0.5.4** 起有主機權限 |
| Cloudflare 阻擋 UI | **目前無法測試** |
| 未來 DOM 改版 | **長期觀測** |
| Chrome Web Store | **已通過**（公開 v0.5.11）；2027-01-01 已核對公開的 726 字繁中詳細說明 |

## 已修復（節錄）

- 寫入未清空；附文截太短 — **v0.5.10**（`3c7ff44`，2026-07-31）
- 寫入成功 TDZ — **v0.5.9**（`f3f97d7`，2026-07-31）
- 寫入過慢／逾時相關 — **v0.5.6～v0.5.8**
- 翻譯／解釋缺選取提示；大綱全文優先 — **v0.5.5**
- 缺主機權限無法讀頁 — **v0.5.4**

## 安全／隱私／商店

- CSP／XFO 與頁面文字：[`NOTICE.md`](NOTICE.md)、[`docs/PRIVACY_POLICY.md`](docs/PRIVACY_POLICY.md)
- 商店：[`docs/STORE.md`](docs/STORE.md)、[`docs/STORE_LISTING.md`](docs/STORE_LISTING.md)
- CWS 公開頁：https://chromewebstore.google.com/detail/chatgpt-sidebar-embedded/kilnbieekgofpkgbhohmogcjkebfflkd
- CWS Purple Nickel（隱私權政策連結無效，2026-08-02）— 改 [`docs/privacy.html`](docs/privacy.html) 公開頁後重送通過
