# 顧晉瑋的作品集

個人作品、程式與開發紀錄。網站以 HTML、CSS 和少量 JavaScript 製作。

[開啟作品集](https://miiduoa.github.io/) · [GitHub](https://github.com/Miiduoa) · [專案索引](https://github.com/Miiduoa/Miiduoa/blob/main/REPOSITORY_GUIDE.md)

## 網站內容

首頁介紹 nuni、Contractscope、Relaylab 與 Retail Ops DSS，並提供 PDF、影音、圖片等瀏覽器工具的入口。

- [nuni](https://miiduoa.github.io/case-studies/campus-one/)：四人畢業專題，整理課業助理、帳號權限與跨端資料的實作。專案原名 Campus One，案例頁保留既有網址。
- [Contractscope](https://miiduoa.github.io/case-studies/contractscope/)：比較 OpenAPI 規格，記錄相容性規則、涵蓋範圍與 CLI 行為。
- [Relaylab](https://miiduoa.github.io/case-studies/relaylab/)：用可重播的事件模擬，觀察訊息重試、租約與冪等寫入。

nuni 展示圖來自 [2026-12-04 的介面驗證](https://github.com/Miiduoa/graduation/tree/282207b12f0b99caddc0ccbfa64c9b4b931f4c44/docs/ux/evidence/interface-density-20261204)，以固定版本連結引用。圖片是使用示範資料的 Web 元件展示。

各工具的功能、執行方式與限制由原專案維護；這個儲存庫保留作品集、案例頁，以及 `labs/`、`tools/` 裡的小型實驗。

## 本機預覽

在儲存庫根目錄啟動靜態伺服器：

```sh
python3 -m http.server 8000
```

開啟 `http://localhost:8000/`。Contractscope、Relaylab 等獨立工具部署在各自的 GitHub Pages；本機預覽不包含它們的完整網站。

## 檢查

```sh
node --test scripts/*.test.mjs
node scripts/check-site.mjs
node --test labs/*/core.test.mjs tools/*/core.test.mjs
```

瀏覽器檢查需要 Python 與 Playwright，安裝方式見 [.github/workflows/portfolio-browser.yml](.github/workflows/portfolio-browser.yml)。檢查六種螢幕寬度、圖片載入、鍵盤操作與預覽視窗；執行結果和截圖寫入 `test-results/`。

```sh
python3 tests/portfolio_browser.py
```

本機連結檢查不會連線驗證其他專案或外部網址。發布後仍需確認公開入口與實際畫面。

## 其他實驗

- `tools/`：Carry 現金流比較、Capacity 排隊量能估算。
- `labs/`：請求追蹤、功能發布、資料同步、交易競態、訊息投遞與故障復原等小型模型。

每個實驗的假設與限制記錄在各自的 README，核心邏輯與介面分開，方便單獨執行測試。
