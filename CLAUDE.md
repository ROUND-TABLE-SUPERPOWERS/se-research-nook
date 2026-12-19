# CLAUDE.md — Software Engineering Research Nook（軟體工程研究小棧，GitHub Pages 靜態站）

`ROUND-TABLE-SUPERPOWERS/se-research-nook`，分支 `main`，網址 `https://round-table-superpowers.github.io/se-research-nook/`。
把一次研究做成一頁可以點、可以算、可以看懂的網頁；全部是自包含的靜態 HTML，沒有建置流程（頁面在研究區建好再複製進來）。
展示方式仿 `Lance1102/the-lab`（卡片式 `README.html` 首頁＋豐富 `README.md`）。
繼承全域規則（UTF-8 無 BOM、程式碼與終端禁 emoji、封存不刪除、push 前先問），本檔只寫本 repo 特有的事。

## 結構

| 位置 | 放什麼 |
|---|---|
| `local-ai/` | 本地 AI 與硬體：模型顯卡選擇器、研究報告 |
| 根目錄 | `README.md`、`README.html`（卡片首頁）、`INDEX.md`、`index.html`（導向 README.html）、`404.html`、`.nojekyll`、`LICENSE`、`CHANGELOG.md`、本檔 |

**根目錄只放上表列的檔案，不放主題頁或轉址頁。** 舊網址靠 `404.html` 的 `MAP` 導向新位置。

## 頁面從哪裡來

| 頁面 | 正本與建置 |
|---|---|
| `local-ai/model-gpu-selector.html` | `P:\__CodingBase__\AI_Develop_WorkSpace\.AI_talking\output\研究任務\2026-12-19_本地模型顯卡選擇器\`；`_src/build.py` 把 `dashboard-data.json`＋`media.json`＋`lic_zh.json`＋`quick.json`＋`glossary.json` 注入 `dashboard.tpl.html` |
| `local-ai/model-gpu-research.html` | 同一研究夾的 md 正本，`readme2html.py` 轉出 |

改頁面時改正本、重建，再複製進本 repo；不要只改這裡的 HTML。

## 新增或修改一頁時

1. 依主題放進資料夾；新主題才開新資料夾（ASCII 小寫、連字號），檔名一旦公開就不改。
2. 圖片與附件放在該頁旁邊，用相對路徑；不要寫死 Pages 或 raw.githubusercontent.com 的完整網址。
3. 同步三處清單：`README.md`（`###` 項目）、`README.html`（卡片，研究夾 `_src/gen_readme.py` 產生）、`INDEX.md`（表格列）。
4. `CHANGELOG.md` 加一筆；推送後建同名 GitHub Release（tag `vYYYY.MM.DD`）。

## 設計慣例（沿用 the-lab，2026-12-19 加 tooltip 規則）

- 首頁連結一律 `target="_blank" rel="noopener"`；頁內錨點留在原頁。
- 內嵌 SVG 圖示，不用 emoji；不外連字型與 CDN；動效預設開啟（不寫 `prefers-reduced-motion` 關動畫）。
- **hover 說明框**（使用者 2026-12-19 要求一律做到）：不擋滑鼠（候選位置不含游標正下方）、自動判定頁面邊緣（可用區扣掉固定頁首）、
  自動判定圖層（走 popover 頂層；modal 對話框開著時移進對話框）。交付前跑研究夾的 `_src/tooltip_check.js`（R1 到 R5 全過、`fails` 為空）。
- 手機版不能撐高或跳動；列印顯示完整最終畫面。

## 驗證

- repo 根目錄 `python -m http.server` 開頁面；桌機、手機、列印三態都看，console 零錯誤。
- 推上 GitHub 後等 Pages 建置完（`gh api repos/ROUND-TABLE-SUPERPOWERS/se-research-nook/pages/builds/latest`），再到線上網址確認。

## 注意

- 公開 repo：不放客戶資料、內部文件、個人資訊或有版權疑慮的內容。
- 有 `.nojekyll`；`README.md` 只在 GitHub repo 頁面顯示，網站首頁是 `README.html`。
