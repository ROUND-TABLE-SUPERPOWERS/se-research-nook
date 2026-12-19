<a id="top"></a>

<div align="center">

# 🔬 軟體工程研究小棧 · Software Engineering Research Nook

**把一次研究做成一頁可以點、可以算、可以看懂的網頁**

選條件、拉滑桿、看結果：研究報告配上互動工具，資料來源與估算方式都攤在頁面上。

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-%E7%B7%9A%E4%B8%8A%E7%80%8F%E8%A6%BD-2ea44f?logo=github)](https://round-table-superpowers.github.io/se-research-nook/README.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Pages](https://img.shields.io/badge/%E9%A0%81%E9%9D%A2-2-orange)
![Language](https://img.shields.io/badge/%E8%AA%9E%E8%A8%80-%E6%AD%A3%E9%AB%94%E4%B8%AD%E6%96%87-red)

**[🌐 開啟卡片式首頁](https://round-table-superpowers.github.io/se-research-nook/README.html)**

<sub>GitHub 不讓 README 的連結另開分頁：按住 Ctrl（Mac 按 ⌘）或用滑鼠中鍵點。卡片式首頁裡的頁面都會另開分頁。</sub>

</div>

---

## 🗺️ 分類導覽

| 分類 | 內容 | 頁數 |
|:--|:--|:--:|
| 🖥️ [**本地 AI 與硬體**](#local-ai) | 自己的電腦跑得動哪些開源模型、跑多快、能不能商用。 | 2 |

> [!TIP]
> 每個連結都直接開啟線上頁面（GitHub Pages），不需要下載或安裝。想看卡片版首頁，請開 [README.html](https://round-table-superpowers.github.io/se-research-nook/README.html)。

```mermaid
mindmap
  root((研究小棧))
    本地 AI 與硬體
      本地模型顯卡選擇器
      本地跑開源模型：硬體、速度與授權研究
```

---

<a id="local-ai"></a>

## 🖥️ 本地 AI 與硬體 · Local AI

> 自己的電腦跑得動哪些開源模型、跑多快、能不能商用。

### [本地模型顯卡選擇器](https://round-table-superpowers.github.io/se-research-nook/local-ai/model-gpu-selector.html)

`互動儀表板` `v1.0.0` `2026-12-19`

選一張顯卡、一台 Mac 或只用 CPU，或直接拉滑桿調顯存、頻寬、系統記憶體、上下文長度，79 個主流開源模型（聊天、程式、看圖、生圖、影片、語音、檢索、OCR）立刻分成「順暢／可用／勉強／跑不動」四級，附估計 tok/s 或生成時間與授權標籤。

- 74 種硬體預設：GeForce GT 1030 到 RTX 5090、工作站卡、AMD、Intel Arc、Apple M1 到 M6、Strix Halo、DGX Spark、筆電、純 CPU
- 記憶體需求分布圖：每個點是一個模型，顯存線與「顯存＋卸載」線一眼看出邊界
- 授權分成可商用、有條件、不可商用、地區限制四類，hover 看條件摘要與原文連結
- 標籤、圖示、術語 hover 就有說明，另附 60 多條的詞彙表；說明框不擋滑鼠，會自動避開頁面邊緣與圖層

<details>
<summary>速度怎麼估的</summary>

聊天模型每產生一個 token，要把（活躍）權重和 KV 快取從記憶體讀一遍，所以速度主要看頻寬：

```
tok/s ≈ 1 ÷ ((活躍權重 + KV) ÷ (0.88 × 頻寬) + 1.6 ms)
```

用 llama.cpp 官方跑分與種子影片附表共 16 筆實測擬合，dense 模型誤差約 ±15%；MoE 每個 token 另加約 1.9 ms 的專家路由成本，誤差約 ±30%。生圖、影片看算力，以 RTX 4090 的參考時間依 TFLOPS 換算。完整推導在研究報告。

</details>

### [本地跑開源模型：硬體、速度與授權研究](https://round-table-superpowers.github.io/se-research-nook/local-ai/model-gpu-research.html)

`研究報告` `2026-12-19`

選擇器背後的研究：記憶體需求（量化位元數、KV 快取）、速度公式與校準、部分卸載與 MoE 專家卸載、多卡為什麼加容量不加速度、生圖與影片的顯存門檻、硬體規格表、授權分類，以及待驗證項目。

> 種子：Slot Agent 索特特工〈時間不多了，快備份你的開源模型寶藏！Hugging Face 該搬哪幾個，照你的顯卡挑〉（2026-12-15）。其餘資料由多路研究代理查 Hugging Face API 與官方頁面後交叉核對。

<p align="right"><a href="#top">⬆ 回到頂端</a></p>

---

## 📄 授權

[MIT](LICENSE)。頁面裡的模型授權摘要只是幫助篩選，不是法律意見；使用模型前請讀該模型頁上的授權原文。
