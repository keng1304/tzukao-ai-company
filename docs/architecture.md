# 架構總覽

一人工作室的 4 層結構：

```
L0  你本人  ────────  最終決策、目標設定、每個閘門把關
 │
L1  特助      ────────  主持主管會議、統整各部門、產 Exec Summary
 │
L2  8 個部門  ────────  業務 / 創意 / 社群 / 情報 / 邏輯 / 研究 / 工程 / 交易
 │
L3  各部門成員 ──────  各 skill、agent、排程腳本
```

---

## 核心設計原則

### 1. 閘門制：人永遠在迴路
- Claude 是**決策建議者**，不是自動執行者
- 每個關鍵節點（報價、交付、發文、下注）必須人把關
- 自動化只做「對內」（整理報表、掃情報），絕不「對外」（寄客戶信、簽約、交付）

### 2. 記憶分層
- **主 memory**：你自己的判斷邏輯、品牌定位、痛點避雷
- **部門 memory**：各部門 skill 裡的規則、範本、feedback
- **跨部門共享**：研究方法論、設計系統、工程能力都可互相 adopt

### 3. Skill 互為 agent
- 每個 skill 有自己的職責邊界（在 SKILL.md frontmatter 的 description 定義觸發條件）
- 主 session 依據你當下的話自動調度正確的 skill
- Skill 之間可互相 cue（例如 `copywriter` 寫完 IG 貼文自動走 `persona-manager` 審核）

---

## 為什麼 8 個部門，不是更多

- **太少**：跨職能混在一起、memory 互相污染、規則衝突
- **太多**：切換成本高、記不住每個部門是幹嘛、主管會議報告太雜
- **8 個**：夠細分職責（業務/創意/內容/情報/邏輯/研究/工程/交易），又還能每兩天掃一遍

可以從 **3 個部門**（業務 / 創意 / 社群）開始做，後面隨需求加。

---

## 主管會議節奏

每兩天一次。流程：

```
Day N   晚上 22:00    各部門批次準備資料（議題、新聞、數據、記憶整理）
Day N+1 早上 05:30    週報/日報自動生成
Day N+1 早上 06:00    特助主持主管會議，整合各部門提交
Day N+1 早上 06:30    合成 1 封 Exec Summary → 寄信給你
Day N+1 你起床後      看 Exec Summary → 下裁示（不參加會議）
```

**為什麼不自己開會**：一個人已經要做判斷了，讓 AI 替你開會，你只看結論 + 下指令。

---

## 部門運作細節

進 [docs/departments/](./departments/) 看每個部門的完整結構：

- [01 總經理辦公室](./departments/01-executive.md)
- [02 業務部門](./departments/02-business.md)
- [03 創意部門](./departments/03-creative.md)
- [04 社群部門](./departments/04-social.md)
- [05 情報部門](./departments/05-intel.md)
- [06 邏輯部門](./departments/06-logic.md)
- [07 研究部門](./departments/07-research.md)
- [08 工程部門](./departments/08-engineering.md)

---

## 跨部門機制

進 [docs/cross-department.md](./cross-department.md) 看 4 層互通：
- Layer A 知識互通
- Layer B 互相挑戰
- Layer C Skill Market（跨部門 adopt skill）
- Layer D 失敗案例庫
