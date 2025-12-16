# SRE Conference & SREcon25 深度分析報告

**文件狀態**：正式版
**最後更新**：2025-05-27
**分析來源**：
1. SRE Conference 2022 (Google ML SRE, Taiwan Enterprise Adoption)
2. SREcon25 Global Trends
3. FinOps State of the State 2025

---

## 1. 執行摘要 (Executive Summary)

本報告針對 **SRE Conference** 與 **SREcon25** 的關鍵議程進行深度剖析。2025 年的 SRE 發展已從單純的「系統穩定性」轉向 **「價值驅動工程 (Value-Driven Engineering)」**。

核心趨勢轉變：
*   **從 Uptime 到 Latency**：穩定性不再只是「網站沒掛」，而是「回應夠快 (Slow is the new Down)」。
*   **從 Cost Optimization 到 FinOps Governance**：省錢不再是單次專案，而是持續性的治理政策，並擴及地端 (On-Prem) 與 SaaS 授權。
*   **從 Human Ops 到 AI-Assisted SRE**：雖然自動化提升，但維護自動化工具本身的成本 (Toil) 成為新挑戰，需透過更好的平台工程 (Platform Engineering) 來解決。

---

## 2. 案例深度分析 (Case Study Deep Dive)

### 2.1 Google ML SRE：機器學習系統的可靠性工程
**(來源：Google ML SRE Team, Todd Underwood & Mary McGlohon)**

**背景與挑戰**：
Google 早在 13 年前即成立 ML SRE 團隊。ML 系統與傳統分散式系統最大的不同在於 **「資料相依性 (Data Dependency)」** 與 **「非典型工作負載」**。Google 分析發現，ML 系統故障中有 **40% 來自基礎設施問題** (如負載平衡、排程)，僅 30% 是模型本身的問題。

**核心解決方案 (4大戰略)**：
1.  **讓失效看得見 (Visibility)**：
    *   不僅監控 CPU/RAM，更要建立 **「模型品質預警」**。當準確度下滑時，必須在用戶發現前通知開發者。
    *   **Dashboard 設計重點**：除了系統指標，必須包含「模型推論延遲」與「特徵分佈偏移」。
2.  **驗證各種異動 (Validate Changes)**：
    *   **二進位檔與配置檔**：所有 Config 變更都必須經過 Staging 驗證。
    *   **資料變動追蹤**：偵測原始資料 (Raw Data) 與特徵資料 (Features) 的 Schema 變更，這是最常導致模型崩潰的原因。
3.  **資料完整性要求 (Data Integrity)**：
    *   **輸入檢查**：在訓練前過濾異常資料 (Outliers)。
    *   **SRE 介入權**：外部資料源 (Upstream Data) 若有變更，必須通知 SRE，不能視為黑盒子。
4.  **工作流程管理 (Workflow Management)**：
    *   ML 訓練通常是批次處理 (Batch)，容易造成資源壅塞。必須建立 **「優先順序機制」** 與 **「降級策略 (Fallback)」**，當資源不足時，優先保證高價值模型的運算。

**關鍵成效**：
*   將 ML 系統維運標準化，讓模型開發者專注於算法，而非基礎設施救火。
*   建立了「模型上線檢查清單 (Launch Checklist)」，明確定義了模型的 SLO。

---

### 2.2 台灣大型企業 SRE 導入實錄
**(來源：Google Taiwan, 17Live, Garmin, 金融業案例)**

**背景與挑戰**：
台灣傳統企業（製造、金融）與數位原生企業（17Live, 91APP）在 SRE 導入上面臨截然不同的挑戰。
*   **數位原生**：挑戰在於工具鏈的整合與 AI 預警。
*   **傳統企業**：最大阻力來自 **「組織穀倉 (Silos)」** 與 **「究責文化 (Blaming Culture)」**。開發 (Dev) 與維運 (Ops) 目標衝突（求快 vs. 求穩）。

**Google 建議的傳統企業轉型四步驟**：
1.  **定義 SLO (Service Level Objective)**：
    *   這是 Dev 與 Ops 唯一的共通語言。不再爭論「為什麼網站掛了」，而是討論「錯誤預算 (Error Budget) 還剩多少」。
2.  **建立軟體工程能力**：
    *   SRE 必須具備開發能力（寫 Code 做工具），而不僅僅是寫 Script 或操作 GUI。目標是將手動操作時間降至 50% 以下。
3.  **高層支持 (Error Budget Policy)**：
    *   這是一把「尚方寶劍」。當錯誤預算耗盡，SRE 必須有權力 **「停止新功能發布」**，直到系統穩定。若無高層支持，SRE 淪為高級網管。
4.  **建立反饋迴圈 (Feedback Loop)**：
    *   實施 **Blameless Post-mortem (不究責事後檢討)**。重點是「流程哪裡有漏洞」，而非「誰按錯了按鈕」。

---

### 2.3 SREcon25 全球趨勢：FinOps 與觀測性
**(來源：SREcon25, FinOps State 2025)**

**關鍵洞察**：
*   **FinOps 治理化**：2025 年企業首要任務是 **Governance (治理)**。對於混合雲企業，這意味著要建立統一的 **Tagging Policy**，並將地端授權費用納入成本視圖。
*   **Slow is the New Down**：53% 組織認為效能低落等同於當機。監控重點從後端 (Backend) 轉向 **前端真實用戶體驗 (RUM)**。
*   **Toil 的反撲**：隨著工具增多，維護工具本身變成新的 Toil。解決方案是採用 **Platform Engineering (平台工程)** 思維，提供自助服務 (Self-service) 給開發者。

---

## 3. 綜合分析結論

從 Google ML SRE 到台灣傳統產業轉型，我們可以看到一個清晰的路徑：
1.  **起步**：從 **SLO** 開始，建立溝通標準。
2.  **深化**：引入 **軟體工程** 方法解決維運問題 (Automation)。
3.  **成熟**：結合 **FinOps** 與 **資料可靠性**，讓 SRE 直接貢獻商業價值 (Cost & Quality)。

對於混合雲與製造背景的企業，直接複製 Google 的做法不可行，必須先解決「可視性 (Visibility)」與「文化 (Culture)」問題，再逐步引入自動化。
