# 同一項技術，三種結局：Anthropic〈Working with AI〉深度導讀

Anthropic 在 2026 年 11 月 23 日發表報告〈Working with AI〉：三位作者和 58 家 Anthropic 企業客戶做了 66 場訪談，整理這些公司怎麼導入 AI、卡在哪裡、工作怎麼跟著重組。這個目錄是該報告的繁體中文深度導讀與非官方全文譯文。

## 製作聲明

這篇導讀與譯文從讀原文、查證、撰稿、翻譯、審稿到圖片翻譯，都由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。

- 統籌與撰稿：Claude Fable 5.2。
- 全文翻譯：Claude Sonnet 分段初譯，Claude Opus 逐段對照原文審校並合併。
- 查證：Claude Sonnet 分三路開啟報告引用的來源頁面並抄錄原文，撰稿的模型再對關鍵項目重新開頁複核。
- 分析角度：另由 Claude Opus 以 AI 應用的分析框架寫了一份撰稿備忘；導讀中標明是本文的觀察或延伸的段落屬於這一類，不是報告的主張。
- 審稿：由沒有參與撰稿的 Claude Sonnet 分別審查事實與文字，修稿後再由另一個 Claude 模型複查。
- 潤稿：最後由 Claude Opus 依降低 AI 腔的改稿準則並參考 AI 應用的分析框架潤稿、標示重點；事實、數字、引言與連結未更動。
- 外界反應（發布當天增補）：Claude Sonnet 分六路搜尋報告發表後六天內的評論與報導，撰稿的模型把每個網址重新開過，另一個 Claude Sonnet 逐句核對轉述；到 2026-11-29 開得到並確認的頁面有 55 個。
- 圖片：圖 1 到圖 6 是報告原圖的繁中翻譯版，由 Codex（`codex exec`）依定稿的英中對照表把圖上的英文換成繁體中文，資料圖形未更動；封面與 4 張含文字的示意插畫由 Codex 生圖，圖內文字由本文指定並逐字核對；另有 2 張對照圖由程式繪製。後 6 張都是本文所加，不是報告的原圖。

## 檔案

| 檔案 | 說明 |
|---|---|
| `anthropic-working-with-ai.md` | 導讀主文（Markdown） |
| `index.html` | 導讀網頁，可直接用瀏覽器開啟 |
| `translation-zh.html` | 非官方繁中全文譯文頁 |
| `images/fig1-zh.png` … `fig6-zh.png` | 報告圖 1 到圖 6 的繁中翻譯版 |
| `images/hero-16x9.png`、`hero-9x16.png`、`og-hero.jpg` | 封面與分享預覽圖 |
| `images/art-*-16x9.png`、`art-*-9x16.png` | 4 張含文字的 AI 示意插畫（橫式與直式） |
| `images/fig-three-paths-zh*.svg`、`fig-reception-zh*.svg` | 本文自繪的 2 張對照圖（桌面與手機版） |
| `share_post.md` | 分享文 |

公開 repo 裡的點陣圖已轉成 WebP，檔名相同、副檔名為 `.webp`；上表列的是本機原檔。

`research/`（證據帳本、查證紀錄、譯文分段、審稿紀錄）與 `qa/`（版面驗收截圖）只留在本機。

## 原始資料

- 類型：研究報告（英文）
- 名稱：Working with AI（Nathan Wilmers、Maxim Massenkoff、Peter McCrory，2026-11-23；建議引用格式上的發表機構為 The Anthropic Institute）
- 網頁版：https://www.anthropic.com/research/working-with-ai
- PDF（29 頁，含附錄與參考文獻）：https://assets.claude.com/0cb09418f04d09baf72922e53a3f17383ef838c9.pdf
- 逐字稿：不適用（來源是書面報告）

原文與原圖版權屬 Anthropic 與原作者。本目錄的譯文與翻譯圖僅供閱讀與研究，若有出入以原文為準。

## 重要來源

- 官方第一手：報告網頁版與 PDF；[Usage Policy](https://www.anthropic.com/legal/aup)；[How Claude Code is used in practice](https://www.anthropic.com/research/claude-code-expertise)；[How employment is changing at Anthropic](https://www.anthropic.com/research/employment-at-anthropic)
- 報告引用的研究：[Humlum 與 Vestergaard（2026）](https://www.rfberlin.com/wp-content/uploads/2026/03/26078.pdf)；[Kim 與 Koning（2026）](https://www.hbs.edu/ris/Publication%20Files/26-090_96f92aa0-37d9-4789-beaa-5c0cb87a4032.pdf)；[Chen 與 Stratton（2026）](https://fion.ac/jellyfish.pdf)；[David（1990）](https://www.jstor.org/stable/2006600)

## 狀態

已發布（2026-11-29）：

- 導讀：https://lushinshang.github.io/anthropic-working-with-ai/
- 全文譯本：https://lushinshang.github.io/anthropic-working-with-ai/translation-zh.html
