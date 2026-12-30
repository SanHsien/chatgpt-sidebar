# Project Review 2026-08-27

## 結論

`v0.5.11`（2026-10-29）已發 GitHub Release：修好「顯示已寫入、輸入框卻是空的」，並含 postMessage 來源比對、DNR 錨定等修正。Chrome Web Store 已通過並公開 v0.5.11（2026-10-30 查公開頁，更新日期 2026-10-29；公開頁見 [`docs/STORE.md`](docs/STORE.md)）。商品詳細說明尚待更新。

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
| Chrome Web Store | **已通過**（公開 v0.5.11）；詳細說明待刊登與公開頁複核 |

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
