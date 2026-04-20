# 一個人的 AI 公司 — 8 部門架構

> 一人工作室怎麼用 Claude Code skill 把自己拆成 8 個部門、每天只做判斷。

這個 repo 公開完整架構圖、各部門職責、跨部門互通機制。不是把 skill 原文給你（那是我兩年累積的 feedback，對你沒用），是給你**可以抄起來改成自己的骨架**。

---

## 為什麼做這個

以前一個人接案
業務、文案、社群、客服一手包
每切換一件事都要從零跟 AI 解釋我是誰
案子多一點就報廢

後來把公司拆成 8 個部門
每個部門一個 skill 當負責人
每個部門都有自己的 memory，越用越懂我在做什麼

現在每天只做一件事：**判斷**。其他讓部門跑。

---

## 怎麼用這個 repo

| 你的狀況 | 該先讀 |
|---|---|
| 想抄整個架構 | [docs/architecture.md](docs/architecture.md) |
| 想先拆一個部門試 | [docs/how-to-start.md](docs/how-to-start.md) |
| 想看各部門細節 | [docs/departments/](docs/departments/) |
| 想看部門怎麼互相 cue | [docs/cross-department.md](docs/cross-department.md) |

---

## 8 個部門一覽

| 部門 | 核心職責 | 主要 skill |
|---|---|---|
| **01 總經理辦公室** | 對話主窗口、最終決策、閘門把關 | 特助（chief-of-staff）統籌 |
| **02 業務部門** | 接案、報價、派工、BD、客戶溝通 | quote-brief / crew-dispatch / lead-radar |
| **03 創意部門** | 影像導演、美學、圖卡、海報 | director / card-director / aesthetics-extended |
| **04 社群部門** | 個人品牌內容產線 | persona-manager / copywriter / engagement-bot |
| **05 情報部門** | 每週 AI 新聞、工具動態、GitHub 熱門 | ai-news-intel |
| **06 邏輯部門** | Token 成本稽核、共通邏輯萃取、知識擷取 | chief-logic-officer |
| **07 研究部門** | 行銷研究、選題、爆款挖掘 | research-scout / topic-researcher |
| **08 工程部門** | 把 skill 打包對外分享 | engineering-shipper |

---

## 關鍵機制

- **主管會議**：每兩天一次，特助整合各部門進度 → 產 Exec Summary
- **Memory 複利**：每個部門的 skill 都有自己的 memory，累積越久越懂 Keng 在做什麼
- **跨部門互通**：4 層（知識互通 / 互相挑戰 / Skill Market / 失敗案例庫）
- **Gate 原則**：Claude 是決策建議者不是自動執行者，每個閘門要人把關

---

## 這 repo **不**放什麼

這是刻意的設計：

- ❌ 各 skill 的完整 Claude instructions（那是兩年調教出來的 prompt，放出來沒有 memory 配合也跑不起來）
- ❌ 任何個人 memory 檔（穿衣偏好、生圖 feedback、客戶案例、財務數據）
- ❌ 具體的 Notion DB / API key / 自動化排程細節

**真正的護城河是 memory 不是架構**。架構你抄去改成自己的，memory 要你自己跑兩年累積。

---

## 搭配這個 repo 的配套

這是系列第三篇的配套。前兩篇講「**怎麼累積 memory**」：

1. [video-breakdown](https://github.com/keng1304/video-breakdown) — 把參考影片拆成可複製的 prompt
2. [knowledge-capture](https://github.com/keng1304/knowledge-capture) — 跟 AI 說「存起來」自動歸檔進 Notion / Obsidian
3. **tzukao-ai-company**（這個）— 8 部門架構，讓累積的 memory 分工作戰

三個一起用才是完整解法。

---

## 授權

MIT — 自由使用、修改、散佈、商用。唯一請求：保留 README 的署名連結。

---

## 回饋 / 問題

- IG：[@keng_1304](https://www.instagram.com/keng_1304/)
- 官網：[tzukao.com](https://tzukao.com)
- Email：keng@tzukao.com

有用 / 有改 / 有衍生想法，歡迎 tag 一下讓我看看。
