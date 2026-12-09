#7115056039 張嘉晏
# AirWise — DIC 6 期末專題文獻調研與技術定位交付包

本目錄包含 AIoT 2026 第 15 組（AirWise：空氣品質健康顧問 AI Agent）針對 **DIC 6 作業規範** 所整理之全套交付檔案。

---

## 1. 檔案清單與用途對照

| 檔案名稱 | 格式 | 對應作業項目 | 說明 |
| :--- | :--- | :--- | :--- |
| `AirWise_DIC6_Report_and_Infographic.html` | PDF / 網頁文件 | **繳交 1 & 繳交 2 整合版** | 包含完整討論紀錄、英文報告草稿、論文摘要表、內嵌資訊圖表與參考文獻，可直接匯出 PDF 繳交。 |
| `AirWise_DIC6_Report.md` | Markdown (`.md`) | **繳交 1 & 繳交 2 純文字版** | 結構化 Markdown 文件，方便組員進行 Git 版本控制、複製進 LaTeX / Word 期末論文或簡報。 |
| `AirWise_Infographic.jpg` | JPG 圖片檔 | **繳交 2（資訊圖表）** | 視覺化呈現「DL 技術演進成功路徑 → 2026–2028 研究定位 → 八模組混合架構」，可直接插入簡報或報告。 |
| `README.md` | Markdown (`.md`) | **目錄說明文件** | 說明各檔案內容、與課程任務（DIC 6）的對應關係及團隊使用指南。 |

---

## 2. 作業要求對應說明（DIC 6）

1. **脈絡釐清與技術成功路徑（Success Path）**：
   - 依循 MIT 6.S191 深度學習演進脈絡，比較「時間序列預測（RNN/LSTM → Transformer → XGBoost + 殘差分位數 CI）」與「LLM 代理系統（純 LLM → MCP/RAG → Rule-Grounded Agent）」兩條軸線，確立 **神經符號混合架構** 為 AirWise 的核心路徑。
2. **研究定位（2026 → 2028）**：
   - **2026**：整合未來預測、台灣官方規則、預防原則與 50 題在地情境評測（AirWise v1.0）。
   - **2027**：導入校正後微型感測器與 LINE Bot 主動推播。
   - **2028**：結合穿戴式裝置生理數據，發展個人化暴露劑量風險模型。
3. **論文摘要表（Article Summary Table）**：
   - 彙整 2025–2026 年共 8 篇核心文獻（`[6]`–`[13]`），逐篇對照問題定義、AI 方法、資料集、關鍵發現與研究缺口。
4. **期末報告段落草稿**：
   - 提供可直接納入正式報告之英文 **Introduction**、**Related Work** 與 **Proposed Scheme** 草稿段落。

---

## 3. 團隊與專案資訊

- **專題名稱**：AirWise：空氣品質健康顧問 AI Agent
- **組別**：第 15 組
- **成員**：葉冠廷、陳泳碩、張嘉晏、張家誠
- **GitHub Repository**：`https://github.com/L34F-yeah/AIoT_Team15_AirWise`