# 03 創意部門

## 核心職責

影像導演、美學 prompt、影片拆解、圖卡、海報、色彩、媒體擷取。

## 推薦 skill 組成

| Skill | 職責 |
|---|---|
| 🎥 **visual-director** | 調度下面三個導演 skill，需要綜合判斷時才叫它 |
| 🎬 **director-proposal** | 讀 brief 或參考影片 → 產風格提案 / shot list / 色彩參考 |
| 🎨 **aesthetics-extended** | 大師級光線 / 構圖 / 運鏡 / 天氣時間細節庫 |
| 🔍 **video-breakdown** | 自動拆解參考影片（鏡頭切分 / 運鏡 / 色彩指紋 / 音樂結構 / 每鏡 prompt） |
| 🎞️ **video-director-agent** | 影像專案 pipeline（提案 → 腳本 → 線稿分鏡） |
| 🃏 **card-director** | 圖卡設計（LINE 圖卡 / 社群圖 / 報價圖 / 方案圖） |
| 🖼️ **poster-director** | 海報設計（文宣 / 選舉海報 / 宣傳單） |
| 🎨 **color-palette** | 配色系統（250 色日本傳統色 + 2000+ 色票組合） |
| 📥 **media-extract** | YouTube / 網頁 URL 擷取字幕或音頻轉錄 |

---

## 工作流示範

### 情境 A：客戶丟參考影片，要做類似的
```
1. video-breakdown 拆解參考影片 → JSON 結構化資料
2. director-proposal 讀 JSON + 客戶 brand tonality → 產風格提案
3. Keng 確認提案方向
4. video-director-agent Phase 1-3：腳本 → 線稿分鏡（手工 / AI 線稿）
5. 交付 handoff 給實拍或 AI 生成
```

### 情境 B：只要一張社群圖卡
```
1. card-director 讀 brief
2. 判斷風格（參考 aesthetics-extended 的設計知識 + color-palette）
3. 渲染 HTML → Puppeteer 截 PNG
```

---

## 關鍵設計原則

### 不 end-to-end 交付 AI 片
預設只做到 **Phase 3 線稿分鏡**。Phase 4-5（彩圖 / AI 影片生成）只在「內部 demo」「pitch deck」「客戶接受 AI 質感」時才跑。

### 參考影片必走 video-breakdown
客戶說「像 XX 這樣的感覺」→ 一律先跑 video-breakdown 拆出具體的 fingerprint，才能精準提案。避免「感覺上像」的模糊協議。

### 風格庫累積
每做完一個案子，判斷「這個風格值得留下來嗎？」值得就存進風格 preset 庫。做越多 preset 越豐富，未來報價時直接套。

---

## 跨部門互動

- ↔️ **業務部門**：新案 brief 從業務部來，交付成品回業務部驗收
- ↔️ **社群部門**：圖卡設計師（社群部門）和 card-director（創意部門）共用渲染引擎，**不重工**
- ↔️ **研究部門**：爆款挖掘找到新風格 → 登記成 preset 讓創意部可調用
