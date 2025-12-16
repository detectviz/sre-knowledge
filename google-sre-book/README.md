# Google SRE Book 核心原則與實踐

- 原出處：[Google SRE Book](https://sre.google/sre-book/)

本文檔旨在提煉 Google SRE 書籍的核心思想，為 Google Agent Development Kit (ADK) 中的 AI 代理提供站點可靠性工程（Site Reliability Engineering）的最佳實踐與知識基礎。

## 目錄

[https://sre.google/sre-book](https://sre.google/sre-book)

- [第一部分 - 前言](./Part-I-Introduction.md)
- [1. 前言](./Chapter-01-Introduction.md)
- [2. 從 SRE 的角度看 Google 的生產環境](./Chapter-02-The-Production-Environment-at-Googlefrom-the.md)
- [第二部分 - 原則](./Part-II-Principles.md)
- [3. 擁抱風險](./Chapter-03-Embracing-Risk.md)
- [4. 服務水準目標 (Service Level Objectives)](./Chapter-04-Service-Level-Objectives.md)
- [5. 消除瑣務 (Eliminating Toil)](./Chapter-05-Eliminating-Toil.md)
- [6. 監控分散式系統](./Chapter-06-Monitoring-Distributed-Systems.md)
- [7. Google 自動化的演進](./Chapter-07-The-Evolution-of-Automation-at-Google.md)
- [8. 發布工程 (Release Engineering)](./Chapter-08-Release-Engineering.md)
- [9. 簡潔性](./Chapter-09-Simplicity.md)
- [第三部分 - 實踐](./Part-III-Practices.md)
- [10. 實用警報](./Chapter-10-Practical-Alerting.md)
- [11. 值班 (On-Call)](./Chapter-11-Being-On-Call.md)
- [12. 高效的故障排除](./Chapter-12-Effective-Troubleshooting.md)
- [13. 緊急應變](./Chapter-13-Emergency-Response.md)
- [14. 事件管理](./Chapter-14-Managing-Incidents.md)
- [15. 事後檢討文化：從失敗中學習](./Chapter-15-Postmortem-CultureLearning-from-Failure.md)
- [16. 追蹤服務中斷](./Chapter-16-Tracking-Outages.md)
- [17. 可靠性測試](./Chapter-17-Testing-for-Reliability.md)
- [18. SRE 中的軟體工程](./Chapter-18-Software-Engineering-in-SRE.md)
- [19. 前端負載平衡](./Chapter-19-Load-Balancing-at-the-Frontend.md)
- [20. 資料中心的負載平衡](./Chapter-20-Load-Balancing-in-the-Datacenter.md)
- [21. 處理過載](./Chapter-21-Handling-Overload.md)
- [22. 解決連鎖故障](./Chapter-22-Addressing-Cascading-Failures.md)
- [23. 管理關鍵狀態：為可靠性而生的分散式共識](./Chapter-23-Managing-Critical-StateDistributed-Consensu.md)
- [24. 使用 Cron 進行分散式定期排程](./Chapter-24-Distributed-Periodic-Scheduling-with-Cron.md)
- [25. 資料處理管線](./Chapter-25-Data-Processing-Pipelines.md)
- [26. 資料完整性：所讀即所寫](./Chapter-26-Data-IntegrityWhat-You-Read-Is-What-You-Wro.md)
- [27. 可靠的大規模產品發布](./Chapter-27-Reliable-Product-Launches-at-Scale.md)
- [第四部分 - 管理](./Part-IV-Management.md)
- [28. 加速 SRE 的值班與後續發展](./Chapter-28-Accelerating-SREs-to-On-Call-and-Beyond.md)
- [29. 處理中斷](./Chapter-29-Dealing-with-Interrupts.md)
- [30. 嵌入 SRE 以從運營過載中恢復](./Chapter-30-Embedding-an-SRE-to-Recover-from-Operational.md)
- [31. SRE 中的溝通與協作](./Chapter-31-Communication-and-Collaboration-in-SRE.md)
- [32. 不斷演進的 SRE 參與模型](./Chapter-32-The-Evolving-SRE-Engagement-Model.md)
- [第五部分 - 結論](./Part-V-Conclusions.md)
- [33. 從其他行業學到的教訓](./Chapter-33-Lessons-Learned-from-Other-Industries.md)
- [34. 結論](./Chapter-34-Conclusion.md)
- [附錄 A. 可用性表格](./Appendix-A-Availability-Table.md)
- [附錄 B. 生產服務最佳實踐集合](./Appendix-B-A-Collection-of-Best-Practices-for-Production.md)
- [附錄 C. 事件狀態文件範例](./Appendix-C-Example-Incident-State-Document.md)
- [附錄 D. 事後檢討範例](./Appendix-D-Example-Postmortem.md)
- [附錄 E. 發布協調清單](./Appendix-E-Launch-Coordination-Checklist.md)
- [附錄 F. 生產會議記錄範例](./Appendix-F-Example-Production-Meeting-Minutes.md)

## 重要詞彙與連結 (Key Glossary & Links)

以下整理了 Google SRE Book 中出現的關鍵術語及其簡短說明與相關章節連結。

### 核心術語

*   **SRE (Site Reliability Engineering)**
    *   **說明**: 網站可靠性工程。一種軟體工程方法，將軟體工程的實踐應用於基礎設施和運營問題。
    *   **章節**: [1. 前言](./Chapter-01-Introduction.md)

*   **SLI (Service Level Indicator)**
    *   **說明**: 服務水準指標。一種量化衡量服務可靠性的指標（例如：請求延遲、錯誤率、系統吞吐量）。
    *   **章節**: [4. 服務水準目標 (Service Level Objectives)](./Chapter-04-Service-Level-Objectives.md)

*   **SLO (Service Level Objective)**
    *   **說明**: 服務水準目標。基於 SLI 設定的目標值（例如：99.9% 的請求需在 200ms 內完成）。
    *   **章節**: [4. 服務水準目標 (Service Level Objectives)](./Chapter-04-Service-Level-Objectives.md)

*   **SLA (Service Level Agreement)**
    *   **說明**: 服務水準協議。與用戶簽訂的合約，規定了若未達到 SLO 時的後果（通常涉及賠償）。
    *   **章節**: [4. 服務水準目標 (Service Level Objectives)](./Chapter-04-Service-Level-Objectives.md)

*   **Error Budget (錯誤預算)**
    *   **說明**: 在一定時間內允許的不可靠性額度（例如：100% - SLO）。只要預算充足，就可以進行高風險的操作（如發布新功能）；預算耗盡則需暫停變更以專注於穩定性。
    *   **章節**: [3. 擁抱風險](./Chapter-03-Embracing-Risk.md)

*   **Toil (瑣務)**
    *   **說明**: 重複性、缺乏持久價值、隨服務規模線性增長的手動操作工作。SRE 的目標是將瑣務控制在 50% 時間以下。
    *   **章節**: [5. 消除瑣務 (Eliminating Toil)](./Chapter-05-Eliminating-Toil.md)

*   **Postmortem (事後檢討)**
    *   **說明**: 一種無指責的文化與流程，用於分析事故的根本原因，並制定行動項目以防止未來再次發生。
    *   **章節**: [15. 事後檢討文化：從失敗中學習](./Chapter-15-Postmortem-CultureLearning-from-Failure.md)

*   **Simplicity (簡潔性)**
    *   **說明**: SRE 的核心原則之一。保持系統簡單是確保可靠性的關鍵，避免不必要的複雜性。
    *   **章節**: [9. 簡潔性](./Chapter-09-Simplicity.md)

*   **Canary (金絲雀部署)**
    *   **說明**: 一種發布策略，先將變更部署到少部分使用者或伺服器上，觀察是否有問題，再決定是否全面推廣。
    *   **章節**: [27. 可靠的大規模產品發布](./Chapter-27-Reliable-Product-Launches-at-Scale.md)

*   **Playbook (劇本)**
    *   **說明**: 為值班工程師準備的操作指南，包含常見問題的故障排除步驟和應對流程，以減少平均修復時間 (MTTR)。
    *   **章節**: [11. 值班 (On-Call)](./Chapter-11-Being-On-Call.md)

### 相關連結

*   [Google SRE 官方網站](https://sre.google/)
*   [Google SRE Book (英文原版)](https://sre.google/sre-book/)
*   [The Site Reliability Workbook](https://sre.google/workbook/) - SRE Book 的實踐篇
*   [Building Secure and Reliable Systems](https://sre.google/books/building-secure-and-reliable-systems/) - 專注於安全與可靠性的書籍
