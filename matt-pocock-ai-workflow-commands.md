# 🛠️ Matt Pocock AI 軟體開發工作流完整指令手冊

本手冊彙整 Matt Pocock AI 開發工作流（Skills）的核心指令、適用時機、運作機制與產出資產，方便開發團隊與個人在 AI 協同開發時查閱與下載保存。

---

## 💡 核心理念：從 /grill-me 到 /grill-with-docs

* **`/grill-me`**：在動工寫程式前，透過 AI 的反向質詢釐清需求盲點、邊界條件與隱含假設，避免「盲目下指令（Vibes coding）」。
* **`/grill-with-docs`**：當專案已有 Codebase 時，導入領域驅動設計（DDD）的「共同語言（Ubiquitous Language）」與「架構決策記錄（ADR）」，將討論出來的共識沉澱至 `context.md` 與 ADR 檔中，形成長期資產並降低 Token 消耗。

---

## 📋 指令速查表

| 階段 / 類別 | 指令名稱 | 適用情境與時機 | 核心功能與運作機制 | 產出資產 / 異動檔案 |
| :--- | :--- | :--- | :--- | :--- |
| **0. 初始化** | `/setup-matt-pocock-skills` | 第一次在專案（Repo）使用 engineering skills 時。 | 初始化專案設定，配置工單存放位置（GitHub Issues 或 Local Markdown）與狀態標籤。 | `.scratch/` 設定與標籤配置 |
| **1. 需求探索** | `/grill-me` | 無 Codebase、專案草創初期，或通用生活/非程式場景（履歷、簡報、買房等）。 | 反向拷問使用者，一次拋出帶建議的單一問題，挖出盲點與邊界條件，達成共識前不寫 Code。 | 存在人類腦海中的決策共識 |
| | `/grill-with-docs` | **有 Codebase 的專案**進行需求盤問時（最推薦起手式）。 | 繼承 Grill 質詢，並結合 DDD 領域驅動設計，將共識紀錄至 `context.md` 並寫入 ADR。 | `context.md` (共同語言表)、ADR (架構決策檔) |
| **2. 規格與任務** | `/to-spec` | 經 Grill 盤問並完成討論共識後。 | 禁止 AI 在規格中寫具體程式碼，專注將對話共識整理成正式的業務規格書（Spec）。 | 正式規格文件（Spec.md） |
| | `/domain-modeling` | 專案涉及較複雜的業務邏輯時（選用）。 | 針對專案的業務領域定義精準的領域詞彙與模型邊界。 | `GLOSSARY.md` (詞彙表) |
| | `/to-tickets` | 規格書（Spec）完成後，準備進入開發前。 | 強制按「使用者功能」切分可獨立驗證的任務卡，避免依技術分層切分而無法提早測試。 | GitHub Issues 或 `.scratch/` 工單 |
| **3. 實作與開發** | `/implement` | 處理單一任務卡/工單時。 | 搭配測試驅動開發（TDD）撰寫程式碼，完成後自動觸發 Code Review。 | 專案程式碼與測試檔 |
| | `/implement-spec` | 大包功能拆出多張工單，希望 AI 自動跑完流水線時。 | 分析工單相依性（Dependency），調度多個 Sub-agents 在獨立工作樹**平行（Parallel）執行**獨立任務。 | 完整功能的程式碼改動 |
| | `/tdd` | 開始撰寫任何實作程式碼之前。 | 要求 AI 先寫會失敗的測試（紅燈），再寫程式碼使測試通過（綠燈），防止 AI 自繪假測試作弊。 | 自動測試單元（Test Suites） |
| **4. 審查與驗收** | `/code-review` | 程式碼撰寫完畢、準備發起 PR 前。 | 開啟乾淨的 Session，對照經典名著 *Refactoring* 的 12 種 Bad Smells（如 Shotgun Surgery, Feature Envy 等）進行嚴格審查。 | 程式碼修訂建議報告 |
| | `/pr` | 功能完成、準備發起 Pull/Merge Request 時。 | 產出一頁式 PR 說明：包含**最小架構圖**、**測試驗收證據（截圖/對比）**與**Merge 風險評估（復原能力/影響範圍）**。 | 結構化 PR 描述文本 |
| **5. 重構與復盤** | `/improve-codebase-architecture` | 專案開發一段時間後，進行定期架構健檢。 | 對模組進行「刪除測試」，抓出無法隱藏細節的「淺模組（Shallow Modules）」，建議重構成高凝聚的「生模組（Deep Modules）」。 | 視覺化 HTML 診斷報告與對比圖 |
| | `/retro` | 完成一段開發 Session 或大型功能交付後。 | 翻閱 Session 工作日誌，評估 Context Engineering（剪裁無效指令），並將重複出現的錯誤轉化為 Linter 規則或 Pre-commit hooks。 | Linter 規則 / CI 配置 / 瘦身後的 Agent 指令 |
| **6. 輔助工具** | `/ask-matt` | 不確定當下開發步驟該調用哪個指令時。 | 輸入目前遇到的處境，由系統自動推薦最合適的下一個工作流指令。 | 指令建議與導航 |
| | `diagnosing-bugs` | 遇到複雜、難以直接定位的系統 Bug 時。 | 引導 AI 進行系統化的排除與逐步定位，避免瞎猜混亂修改。 | Bug 排查診斷紀錄 |

---

## 🔄 標準開發工作鏈（Standard Development Lifecycle）

```text
[0. 初始化] -> [1. 需求探索] -> [2. 規格與任務] -> [3. 測試與實作] -> [4. 審查與 PR] -> [5. 重構與復盤]
 /setup        /grill-with-docs   /to-spec          /tdd                 /code-review       /retro
                                  /to-tickets       /implement-spec      /pr                /improve-...
```

1. **盤問對齊**：使用 `/grill-with-docs` 確立需求並更新 `context.md`。
2. **規格落庫**：使用 `/to-spec` 產出業務規格，再以 `/to-tickets` 切分成獨立工單。
3. **驅動實作**：以 `/tdd` 寫測試，使用 `/implement-spec` 派發 Sub-agents 平行開發。
4. **驗收發起**：經 `/code-review` 檢查程式碼品質後，透過 `/pr` 生成完整的 Pull Request。
5. **經驗沉澱**：執行 `/retro` 總結 Session，將常見錯誤自動優化為 Linter 或系統規則。
