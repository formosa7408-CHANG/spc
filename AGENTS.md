# AGENTS.md — SPC 智能監控系統

給 AI 程式助理（Claude Code、Codex 等）閱讀的專案說明。

## 溝通方式
- 一律使用**繁體中文**回覆與撰寫說明、註解、commit 訊息。
- 使用者不一定是專業工程師：說明步驟時要具體，指令要能直接複製貼上。
- 修改檔案、提交 commit 或開 PR 之前，先說明要做什麼並徵求使用者同意。

## 專案簡介
SPC（統計製程管制）網頁工具，可輸入量測資料，畫出 X-bar、R Chart，幾何公差模式另有 Max Chart，並可匯出 CSV。

## ⚠️ 重要：`SPC.HTML` 其實是 Python 腳本
- 檔名雖是 `.HTML`，內容是 **Python 3** 程式；直接用瀏覽器打開不會正常顯示。
- 腳本把整份網頁放在 `create_html_spc_app_v2()` 裡的字串 `html_content`，執行後寫出 `SPC_Web_App_V2.html`。

## 如何執行
需求：Python 3（只用標準函式庫，不需安裝套件）。

```bash
python3 SPC.HTML          # Windows 可用：py SPC.HTML
# 產生 SPC_Web_App_V2.html，用瀏覽器開啟即可
```

產生的網頁透過 CDN 載入 Chart.js，開啟時需要網路。

## 修改方式
- 要改網頁外觀或功能，就編輯 `SPC.HTML` 裡 `html_content` 三引號字串中的 HTML / CSS / JavaScript，再重新執行腳本產生網頁。
- 字串是一般的 `"""..."""`（不是 f-string），JavaScript 的 `{}` 不需跳脫；但要避免在內容中出現 `"""`，反斜線也要留意。
- 不要直接修改產生出的 `SPC_Web_App_V2.html` 當作正式來源，下次執行腳本會被覆蓋。
- 介面文字為繁體中文，新增的 UI 文字也請使用繁體中文。

## 注意事項
- 沒有測試；修改後請執行腳本並在瀏覽器確認圖表與匯出 CSV 正常。
- 若使用者同意，可考慮把檔案改名為 `spc_generator.py` 以避免誤會，但改名前務必先詢問。
