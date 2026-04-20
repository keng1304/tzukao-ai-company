# 08 工程部門

## 核心職責

把既有 skill 去識別化、脫鉤本地打包成可對外分享版本（GitHub / Hugging Face / Skool / Gumroad / 社群贈禮）。

## 推薦 skill 組成

| Skill | 職責 |
|---|---|
| 🛠️ **engineering-shipper** | 全公司唯一對外分發的守門員 |

---

## 核心原則

### Gate 0：絕不碰原 workflow
所有打包動作**必須**在獨立目錄進行：

```
✅ 工作區：~/tzukao_ship/{skill-name}-ship-v{N}/
❌ 絕對禁止修改：~/.claude/skills/* 原 source
```

機制：用 `rsync -a` 從 source **複製**到 ship 目錄，之後全部操作在 ship 目錄內。

### 打包 6 步 SOP

1. **意圖確認**：目的地、對象、是否收費、是否讀個人偏好
2. **Fork**：rsync 到獨立工作區
3. **去識別化**：掃絕對路徑 / API keys / 客戶名 / 肖像素材 / Notion DB ID / 本地 launchd
4. **加必要檔案**：README / LICENSE / install.sh / preflight.sh / .env.example
5. **煙霧測試**：全新環境跑過一遍
6. **上架**：GitHub / HF / Skool / Gumroad / DM 贈禮

---

## 產品化原則

1. **不綁售**：一個 skill 一個 ship，違反模組化才綁在一起
2. **README 寫給新人**：假設使用者從沒用過 Claude Code，3 分鐘能跑起來
3. **版本號認真**：v1 / v1.1 / v2 三層，不亂跳
4. **回饋機制**：每個 ship 附 GitHub Issue 或 email 蒐集 bug
5. **LICENSE 清楚**：免費社群贈禮 MIT；付費用商用授權寫明禁轉售

---

## 不做的事

- ❌ 不做 Claude Code Plugin 上架官方 marketplace（Anthropic 官方機制未明，等它穩）
- ❌ 不做自動同步 source → ship（永遠手動觸發，避免意外覆蓋）
- ❌ 不做跨事業體整包（品牌隔離原則）

---

## 跨部門互動

- ↔️ **社群部**：engagement-bot 觸發贈送 skill 禮物時，從工程部的 ship 成品拿連結
- ↔️ **各部門**：任何部門說「這個可以分享」→ 交給工程部打包
- ↔️ **邏輯部**：ship 成品的下載量 / 付費數 / 回饋進邏輯部稽核報表
