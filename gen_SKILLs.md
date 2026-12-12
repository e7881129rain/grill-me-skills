---
name: skill-creator
description: >-
  Use this skill whenever you need to write, create, refactor, or audit an AI Skill (.md file).
  It enforces the 4 Next-Gen Skill Design Principles (Precise Triggering, Progressive Disclosure,
  Graduated Autonomy, Definition of Done) and Matt Pocock's core skill writing principles (Pruning,
  Guidance Words, RFC2119).
---

# 🚀 Skill Creator: 新一代 AI Skill 設計與撰寫規範

本 Skill 旨在指引 Agent 或人類工程師如何根據 **OpenAI & Anthropic 官方指南** 以及 **Matt Pocock（28 萬星 AI 開發工作流作者）** 的核心哲學，撰寫符合新一代標準的高質量 `SKILL.md` 檔案。

---

## 🎯 一、 核心設計 4 大原則 (Core Principles)

### 1. 觸發條件精準化 (Precise Triggering)
* **`MUST` 避免過度寬泛的描述**：不可使用「協助產品設計與開發」、「幫忙處理資料」等模糊敘述。這會導致 Agent 在多 Skill 環境中誤選工具。
* **`MUST` 標明具體觸發時機與邊界**：精準寫出「何時該調用」（When to use）以及「適用與不適用的情境」。
  * ❌ *不良示範*：`協助 UI/UX 產品設計與需求規劃`
  * ✅ *優良示範*：`當需要檢查 UI 狀態遺漏、權限邊界及驗收條件時使用。適用於功能需求審查與開發交接。`

### 2. 即時揭露與隨需加載 (Progressive Disclosure)
* **`MUST` 保持 `SKILL.md` 主檔精簡**：主檔僅保留核心流程、控制邏輯與 DoD 驗收標準，避免將大篇幅的模板、規畫表或歷史範例全塞進主檔。
* **`SHOULD` 模組化拆分檔案結構**：
  * 主控邏輯 ➔ `SKILL.md`
  * 補充資料/範本/對照表 ➔ `references/{topic}.md`
  * 確定性自動化腳本 ➔ `scripts/{script}.py` 或 `scripts/{script}.sh`
* **`MUST` 僅在特定條件觸發時加載**：節省 Context Window Token 消耗，防止主檔肥大干擾 AI 推理。

### 3. 依風險調整自主性 (Graduated Autonomy)
根據任務的風險級別，嚴格設定模型自由發揮的邊界：
* **高自主度 (High Autonomy)**：發想性、UX 探索、痛點分析。
  * *模式*：給定目標與評估原則，讓 Agent 自由發揮與深度推理。
* **中自主度 (Medium Autonomy)**：撰寫 PRD、整理一頁式 PR、產生會議紀錄。
  * *模式*：強制給定固定 Template 與 `MUST` 包含的必填欄位，但允許 Agent 彈性整理文字內容。
* **低自主度 (Low Autonomy)**：資料庫 Migration、檔案刪除、部署、權限異動。
  * *模式*：強制給定嚴格驗證步驟 + **Human-in-the-loop 人類審核檢查點**。

### 4. 明確定義完成標準 (Definition of Done, DoD)
* **`MUST` 設定明確的終止條件 (Exit Criteria)**：防止 Agent 在完成初稿後提早停下等待，或在缺乏終點時陷入無窮迴圈或過度吹毛求疵。
* **DoD 必須包含**：
  1. 需求範圍內的功能與文件皆已實作完畢。
  2. 主流程、極端邊界與錯誤處理皆驗證通過。
  3. 自動化測試/Linter 規則全部亮綠燈。
  4. 明確列出尚未處理或留待人類接手的範疇（如有）。

---

## ✍️ 二、 Matt Pocock 技能撰寫 3 大精髓

1. **修剪 (Pruning)**：
   * 剪除所有客套廢話、讚美詞與模型已知常識。確保 `SKILL.md` 中的每一句指令都有實質控制效果。
2. **高語意密度指引詞 (Guidance Words)**：
   * 大量採用深植於 LLM 訓練資料庫中的經典專有名詞（如 `shotgun surgery`, `feature envy`, `ubiquitous language`, `TDD`, `DDD`）。用一個精準術語取代 100 字的冗長解釋。
3. **RFC2119 規則強度標註**：
   * **`MUST`**：硬性規定，Agent 絕不能跳過。
   * **`SHOULD`**：建議做法，若不執行 Agent 必須給出合理說明。
   * **`MAY`**：可選功能，由 Agent 根據 Context 彈性決定。

---

## 📋 三、 新一代 SKILL.md 標準範本 (Standard Template)

複製以下範本即可作為新 Skill 的起手式：

```markdown
---
name: <skill-name-slug>
description: >-
  <Precise Trigger Description. Exactly when to call this skill and what specific
  problem it solves. Avoid broad claims.>
---

# <Skill Title>

## 📌 1. 觸發時機與目標 (Trigger & Objective)
* **適用情境**：<明確列出適用條件>
* **不適用情境**：<明確指出何時應轉用其他 Skill>

## ⚙️ 2. 輸入參數與前置條件 (Parameters & Context)
* **`MUST` 傳入參數**：
  * `target`: <說明>
  * `mode`: [strict | standard | quick]
* **`SHOULD` 讀取Context**：<例如 references/checklists.md>

## 🔄 3. 執行步驟與自主性規範 (Execution & Autonomy)

### Phase 1: 需求與邊界確認 (High Autonomy)
1. 讀取相關檔案，評估風險級別。
2. <特定步驟與思考原則>

### Phase 2: 結構化產出 (Medium Autonomy)
1. `MUST` 按照 `references/template.md` 的結構生成 output。
2. 語意必須對齊專案的共同語言（Ubiquitous Language）。

### Phase 3: 高風險操作與驗證 (Low Autonomy / Human-in-the-Loop)
1. 若涉及 <高風險行為>，`MUST` 暫停並等待人類 confirmation。
2. 執行確定性驗證腳本：`python3 scripts/validate.py`

## 🏁 4. 完成標準 (Definition of Done)
滿足以下所有條件方可結束任務：
- [ ] 1. <具體產出品或異動檔已建立>
- [ ] 2. <所有 MUST 強制規範皆已執行>
- [ ] 3. <驗收測試或腳本通過>
- [ ] 4. 向使用者簡報結果並提供下一步建議（非內部路徑）。
```
