# CHANGELOG

本檔記錄軟體工程研究小棧的結構與首頁變動。個別頁面內容的修改記在該頁自己的版本號，這裡只記「加了哪頁、搬了哪頁、首頁怎麼變」。

格式：日期倒序，每筆用「新增／變更／搬移／移除」分類。
每一筆對應一個 GitHub Release：標題列寫 `vYYYY.MM.DD`（同一天第二次發布加 `.1`、`.2`），tag 與 Release 名稱相同，Release 說明就是該筆內容。

## v2026.12.19 — 開站：本地模型顯卡選擇器（2026-12-19）

### 新增
- `local-ai/model-gpu-selector.html`：本地模型顯卡選擇器 v1.0.0。選硬體預設或拉滑桿（GPU 數、顯存、頻寬、系統記憶體、統一記憶體、卸載、後端、量化、上下文），即時看每個模型跑不跑得動、估計 tok/s 或生成時間、能不能商用；記憶體需求分布圖、卡片與表格兩種檢視、詞彙表、hover 說明。
- `local-ai/model-gpu-research.html`：選擇器背後的研究報告（速度公式與校準、量化與 KV 快取、卸載與多卡、生圖影片、硬體、授權分類）。
- `README.html` 卡片首頁、`README.md`、`INDEX.md`、`index.html`、`404.html`、`.nojekyll`、`.gitattributes`、`LICENSE`（MIT）、`CLAUDE.md`、本檔。
