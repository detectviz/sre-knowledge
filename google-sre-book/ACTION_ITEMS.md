# Google SRE 實踐執行事項檢核表 (Action Items Checklist)

本清單旨在協助個人或團隊按部就班地學習與實踐 Google SRE Book 中的核心概念。您可以依序檢核以下項目，以評估 SRE 的導入進度。

## 第一階段：基礎建立 (Foundations)

- [ ] **閱讀核心原則**
    - [ ] 閱讀 [第 1 章：前言](./Chapter-01-Introduction.md) 了解 SRE 定義。
    - [ ] 閱讀 [第 2 章：生產環境](./Chapter-02-The-Production-Environment-at-Googlefrom-the.md) 了解基礎設施全貌。
    - [ ] 閱讀 [第 3 章：擁抱風險](./Chapter-03-Embracing-Risk.md) 建立風險管理思維。

- [ ] **定義 SLI/SLO** (參考 [第 4 章](./Chapter-04-Service-Level-Objectives.md))
    - [ ] 識別關鍵使用者旅程 (Critical User Journeys)。
    - [ ] 為每個關鍵旅程選擇合適的 SLI (例如：延遲、錯誤率)。
    - [ ] 設定初始的 SLO 目標值。
    - [ ] (選用) 建立 SLA 草案（若有外部客戶）。

- [ ] **建立錯誤預算 (Error Budget) 機制** (參考 [第 3 章](./Chapter-03-Embracing-Risk.md))
    - [ ] 計算目前的錯誤預算。
    - [ ] 定義當預算耗盡時的政策（例如：凍結發布、進行可靠性衝刺）。

## 第二階段：日常運營優化 (Operational Optimization)

- [ ] **消除瑣務 (Eliminating Toil)** (參考 [第 5 章](./Chapter-05-Eliminating-Toil.md))
    - [ ] 測量團隊花在瑣務上的時間比例。
    - [ ] 識別前三大瑣務來源。
    - [ ] 制定自動化計畫以減少這些瑣務。

- [ ] **監控與警報優化** (參考 [第 6 章](./Chapter-06-Monitoring-Distributed-Systems.md) & [第 10 章](./Chapter-10-Practical-Alerting.md))
    - [ ] 審查現有警報：是否每條警報都可操作 (Actionable)？
    - [ ] 移除無效或雜訊過多的警報。
    - [ ] 確保監控系統能呈現 SLO 狀態。

- [ ] **建立值班與事故管理流程**
    - [ ] 建立或優化值班輪換制度 (參考 [第 11 章](./Chapter-11-Being-On-Call.md))。
    - [ ] 撰寫關鍵服務的 Playbook (劇本)。
    - [ ] 定義事故等級與升級流程 (參考 [第 14 章](./Chapter-14-Managing-Incidents.md))。

## 第三階段：文化與學習 (Culture & Learning)

- [ ] **實施事後檢討 (Postmortem)** (參考 [第 15 章](./Chapter-15-Postmortem-CultureLearning-from-Failure.md))
    - [ ] 建立「無指責 (Blameless)」的檢討文化。
    - [ ] 為每次重大事故撰寫事後檢討報告 (可參考 [附錄 D](./Appendix-D-Example-Postmortem.md))。
    - [ ] 追蹤並落實檢討報告中的行動項目 (Action Items)。

- [ ] **災難恢復演練** (參考 [第 22 章](./Chapter-22-Addressing-Cascading-Failures.md))
    - [ ] 規劃並執行 DiRT (Disaster Recovery Training) 或類似演練。
    - [ ] 測試備份與還原流程。

## 第四階段：進階實踐 (Advanced Practices)

- [ ] **發布工程** (參考 [第 8 章](./Chapter-08-Release-Engineering.md) & [第 27 章](./Chapter-27-Reliable-Product-Launches-at-Scale.md))
    - [ ] 實施自動化部署管線。
    - [ ] 引入金絲雀部署 (Canary Deployment) 機制。
    - [ ] 建立快速回滾 (Rollback) 機制。

- [ ] **容量規劃** (參考 [第 21 章](./Chapter-21-Handling-Overload.md))
    - [ ] 進行負載測試 (Load Testing)。
    - [ ] 建立自動擴展 (Auto-scaling) 或過載保護機制 (如限流)。

## 檢核記錄

| 日期 | 檢核階段 | 完成項目數 | 備註 |
| --- | --- | --- | --- |
| | | | |
