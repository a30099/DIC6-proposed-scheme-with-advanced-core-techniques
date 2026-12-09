# AirWise：空氣品質健康顧問 AI Agent — 技術成功路徑、論文摘要表與擬定架構

- **課程專案**：AIoT 2026 Final Project（DIC 6 任務）
- **組別與成員**：第 15 組（葉冠廷、陳泳碩、張嘉晏、張家誠）
- **日期**：2026 年 12 月 9 日

---

## 一、 繳交 1：AI 技術演進脈絡與研究定位討論紀錄

### 1.1 深度學習（DL）技術演進脈絡與 AirWise 成功路徑（Success Path）

結合 MIT 6.S191（*Introduction to Deep Learning*）的技術演進框架，空氣品質健康顧問領域歷經兩個關鍵技術軸線的演進，決定了 AirWise 採取 **「神經符號混合架構（Neuro-Symbolic Hybrid Agent）」** 作為最可行且可靠的成功路徑：

1. **軸線 A — 時間序列預測演進（RNN / LSTM → Transformer / iTransformer → 輕量級 XGBoost + 殘差分位數）**
   - **演進脈絡**：早期空品預測仰賴循環神經網路（RNN/LSTM）捕捉時間依賴性；近年台灣 PM2.5 預測研究進一步採用微調 Transformer、iTransformer 與 PatchTST（$R^2$ 約 0.86）[12, 13]。
   - **AirWise 路徑選擇**：考量單一測站逐時資料特性與單機 10 秒內即時推論需求，AirWise 以 **XGBoost 搭配驗證集殘差分位數（Quantile of Residuals）** 為主力模型（並以 Persistence 與 LSTM 為對照），兼具高運算效率與不確定性量化能力。
2. **軸線 B — 大語言模型代理演進（Standalone LLM → Tool Calling / MCP → Rule-Grounded Agent + Citation Check）**
   - **演進脈絡**：直接詢問純 LLM 容易產生缺乏數據依據的幻覺。2025–2026 年研究透過 Instructor-Worker 多代理人架構 [6]、Model Context Protocol（MCP）[7] 與 RAG 框架 [11] 將外部資料錨定於 LLM；同時 Edge-LLM 研究證實 LLM 需搭配明確門檻規則才能準確判斷環境數值 [10]。
   - **AirWise 路徑選擇**：嚴格將「自然語言解析與解釋」交給 LLM（Function Calling），而將「安全等級與行動決策」交給台灣環境部官方規則庫（YAML）與 Python 決策引擎，並以引用檢查（Citation Check）確保可追溯性。

### 1.2 研究版圖與 2026–2028 發展定位（Research Positioning）

- **2026（當前專題定位 — AirWise v1.0）**：填補現有系統「只給即時數值、缺乏未來時段推估、未區分個人敏感度、LLM 易產生幻覺」四大缺口，建立整合未來預測、預防原則與強制引用檢查的台灣在地化顧問 Agent，並以 50 題在地情境問答集進行量化驗證。
- **2027（中期擴展 — 高解析度空間感測與行動推播）**：突破國家標準測站密度限制（如測站距離過遠或隔著工業區之誤差），導入經高濕度非線性校正的民生公共物聯網微型感測器 [20]，並整合 LINE Bot 主動推播服務。
- **2028（長期願景 — 個人化動態暴露劑量學習）**：結合穿戴式裝置生理數據（心率與即時換氣量估算）及使用者症狀回饋閉環，從「群體官方指引」演進為「個人層級暴露風險模型」。

---

## 二、 繳交 2-A：期末專題報告段落草稿（Intro / Related Work / Proposed Scheme）

### 1. Introduction（緒論草稿）
> While existing air quality applications provide real-time Air Quality Index (AQI) values, users genuinely need actionable, personalized decisions—such as whether it is safe for an asthmatic child to run outdoors tomorrow morning. Answering this requires integrating future air quality forecasting, individual sensitivity, and official health guidelines. Directly querying standalone Large Language Models (LLMs) risks severe hallucinations and numerical misjudgments. Therefore, our success path adopts a rule-grounded, tool-augmented AI Agent architecture (AirWise) that decouples natural language interaction from numerical forecasting and safety decision-making.

### 2. Related Work（相關文獻草稿）
> Prior research splits into two disconnected tracks. On the AI technology front, deep learning time-series models—ranging from LSTM to iTransformer and PatchTST [12, 13]—achieve strong predictive accuracy for PM2.5 in Taiwan, while recent LLM agents utilizing Model Context Protocol (MCP) [7] or retrieval-augmented generation (RAG) [11] reduce hallucinations via data grounding. Moreover, recent findings [10] confirm that LLMs require explicit threshold rules to judge environmental metrics accurately. However, existing systems either output raw forecasts without actionable health advice or rely solely on current readings without accounting for user vulnerability and activity intensity. AirWise bridges this gap by unifying forecasting, deterministic rule reasoning, and verifiable LLM explanation.

### 3. Proposed Scheme（擬定架構草稿）
> AirWise orchestrates eight modular components through a central Planner Agent (LLM with Function Calling). First, the Planner extracts intent slots (location, time window, activity, intensity) and triggers a human-in-the-loop clarification if required slots are missing. Second, the Data Acquisition module fetches hourly observations from Taiwan MOENV (`aqx_p_432`) and township weather forecasts from CWA (`F-D0047-075`). Third, the Analytics Engine employs XGBoost with residual quantile estimation to predict future AQI and confidence intervals. Fourth, the Decision module applies a precautionary principle—escalating the risk level if the upper confidence bound crosses an AQI threshold for sensitive groups—and queries a structured YAML rule base alongside Chroma RAG documents. Finally, the Output module generates natural language advice backed by mandatory citations and a deterministic template fallback if citation verification fails.

---

## 三、 繳交 2-B：研究相關論文摘要表（Article Summary Table）

| Ref. / Year | Problem | AI Method | Domain Knowledge | Dataset | Key Findings | Limitation（研究缺口） |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[6]** Gao et al. (2025) | 野火期間空品分析與政策建議 | Instructor-Worker 多代理人 LLM、程式碼生成 | 野火煙霧健康警示 | Google Maps 空品 API（30 天資料） | LLM 可自動串接外部 API 取資料並產生健康建議 | 依賴商業 API；未納入個人敏感度與活動強度 |
| **[7]** Pan & Nipu (2025) | 非專家難以解讀即時感測數據 | LLM + MCP（Model Context Protocol）工具呼叫 | 室內 PM2.5 健康影響 | 自建 IoT 感測器即時資料 | 以即時感測資料錨定 LLM 回答可有效降低幻覺 | 以即時介面為主，缺乏未來預測與規則推理 |
| **[8]** Sky-VLM (2025) | 缺乏測站處之空品推估與視覺溝通 | CNN + 生成模型 + 視覺語言模型（VLM） | 能見度與污染關係 | 天空影像與能見度資料集 | 整合影像空品預測與自然語言視覺化說明 | 影像方法受天候、雲層與夜間光線條件影響大 |
| **[9]** EnQyMo (2026) | 室內空品健康警示在地化 | LLM 代理式流程 + IoT 中介軟體 | 室內空品暴露風險 | 室內感測器即時監測資料 | 代理式流程能針對使用者產生個人化健康警示 | 聚焦於室內環境，未涵蓋戶外運動與時段權衡 |
| **[10]** Edge-LLM (2026) | Prompt 表示方式對 LLM 判斷的影響 | 本地 vs 雲端 LLM、CoT 推理比較 | 空品與熱舒適度門檻 | Tampere 室內與多城市戶外資料 | 在 Prompt 加入明確門檻描述能顯著改善判斷準度 | 僅做二元安全分類，未生成具體替代行動建議 |
| **[11]** EnvSentry (2026) | 環境監測與治理決策效率低 | 多引擎 LLM + 向量知識庫 RAG | 水質與空品預報規範 | 中國環境監測歷史與預報資料 | 推理引擎結合 RAG 使非專家與專家一致率超過 85% | 面向環境管理者，非一般民眾日常個人健康決策 |
| **[12]** Kow & Kow (2026) | 台灣 PM2.5 短期預測準確度 | 微調預訓練 Transformer | 污染物跨時間交互作用 | 台灣環境部空品測站逐時資料 | 深度注意力機制在短期濃度預測優於傳統 Baseline | 僅輸出濃度預測值，未轉化為健康防護行動建議 |
| **[13]** Chuang & Lin (2026) | 台灣全島 PM2.5 時空預測 | iTransformer、PatchTST、LSTM+CNN | 大尺度氣壓場與季風影響 | 台灣測站與大尺度氣象觀測資料 | iTransformer 與 PatchTST 的 $R^2$ 約達 0.86 | 需大量高維度氣象特徵，單機部署與推論成本高 |

---

## 四、 參考文獻（References）

- **[6]** Gao, K. et al. (2025). Instructor-Worker Large Language Model System for Policy Recommendation: a Case Study on Air Quality Analysis of the January 2025 Los Angeles Wildfires. arXiv:2503.00566.
- **[7]** Pan, Y.-E. & Nipu, A. S. (2025). LLM-enhanced Air Quality Monitoring Interface via Model Context Protocol. ISAECT 2025; arXiv:2511.03706.
- **[8]** Sky-VLM Authors (2025). Forecasting and Visualizing Air Quality from Sky Images with Vision-Language Models. arXiv:2509.15076.
- **[9]** EnQyMo Authors (2026). Large Language Model based air quality monitoring and localized alert generation. arXiv:2609.17954.
- **[10]** Edge-LLM Authors (2026). Enabling Cloud-Level Accuracy in Edge AI through IoT Data Preprocessing. arXiv:2606.22496.
- **[11]** EnvSentry Authors (2026). Multi-engine collaborative large language models enhance the intelligence of eco-environmental monitoring and governance in China. *Applied Sciences*, 16(13), 6557.
- **[12]** Kow, P.-Y. & Kow, P.-E. (2026). Transformers for Air Quality: Enhancing PM2.5 Modelling with Deep Attention Mechanisms. EGU General Assembly 2026, EGU26-1459.
- **[13]** Chuang, Y. & Lin, Y.-C. (2026). Spatiotemporal Prediction of PM2.5 in Taiwan Using iTransformer and Large-Scale Atmospheric Pressure Features. EGU General Assembly 2026, EGU26-6363.
- **[20]** Chanapromma, W., Intakot, P. & Inyasri, T. (2025). Performance Comparison of Nonlinear Pre-Calibrate Low-Cost PM2.5 Sensors Using an SPS30 Reference. *Engineering and Technology Horizons*, 42(4).