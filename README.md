# DP-600 Fabric Study Guide

Study notes and official resources for **Microsoft Exam DP-600: Implementing Analytics Solutions Using Microsoft Fabric**, which leads to the **Microsoft Certified: Fabric Analytics Engineer Associate** credential.

## 🎯 What the exam measures (as of 19 Oct 2026)

| Skill area | Weight | What it covers |
| :--- | :--- | :--- |
| Maintain a data analytics solution | 25–30% | Workspace, item, row, column, object and file-level security; sensitivity labels; endorsement; Git version control; .pbip projects; deployment pipelines; XMLA endpoint |
| Prepare data | 45–50% | OneLake catalog and Real-Time hub; choosing lakehouse, warehouse or eventhouse; star schemas; cleaning and transforming data; querying with the Visual query editor, SQL, KQL and DAX |
| Implement and manage semantic models | 25–30% | Storage modes; relationships and bridge tables; DAX calculations; calculation groups and field parameters; composite models; Direct Lake; incremental refresh |

## 🏗️ Architecture & Skilling Resources

This project follows the patterns assessed in **Microsoft DP-600: Implementing Analytics Solutions Using Microsoft Fabric** (skills outline as of 19 Oct 2026). Each layer below maps to the official Microsoft Learn material that explains it.

| Project layer | What it does here | DP-600 skill area | Official resource |
| :--- | :--- | :--- | :--- |
| Platform foundations | Workspace with lakehouse, warehouse and eventhouse items in OneLake | Prepare data (45–50%) | [Get started with Microsoft Fabric](https://learn.microsoft.com/en-us/training/paths/get-started-fabric/?wt.mc_id=studentamb_694500): 8 modules covering lakehouses, warehouses, Real-Time Intelligence, SQL database and semantic model design |
| Warehouse & star schema | T-SQL views, stored procedures and dimensional tables | Prepare data: transform, query with SQL | [Implement a data warehouse with Microsoft Fabric](https://learn.microsoft.com/en-us/training/paths/work-with-data-warehouses-using-microsoft-fabric/?wt.mc_id=studentamb_694500): loading, querying, monitoring and securing a Fabric warehouse |
| Real-time data | Eventstream into an eventhouse, queried with KQL | Prepare data: get data, query with KQL | [Implement Real-Time Intelligence with Microsoft Fabric](https://learn.microsoft.com/en-us/training/paths/explore-real-time-analytics-microsoft-fabric/?wt.mc_id=studentamb_694500): eventstreams, eventhouses and real-time dashboards |
| Semantic model | Star-schema model with DAX measures, calculation groups and RLS/OLS | Implement and manage semantic models (25–30%) | [Work with semantic models in Microsoft Fabric](https://learn.microsoft.com/en-us/training/paths/work-semantic-models-microsoft-fabric/?wt.mc_id=studentamb_694500): scalable design, performance tuning, reusable assets (.pbit/.pbip, XMLA) and model security |
| Storage mode | Direct Lake over Delta tables in the gold layer | Optimize enterprise-scale semantic models | [Direct Lake overview](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-overview?wt.mc_id=studentamb_694500): Direct Lake on OneLake vs. on SQL, DirectQuery fallback, framing and SKU guardrails |
| CI/CD & governance | Git-connected workspace, deployment pipelines, workspace roles | Maintain a data analytics solution (25–30%) | [Manage a Microsoft Fabric environment](https://learn.microsoft.com/en-us/training/paths/manage-microsoft-fabric-environment/?wt.mc_id=studentamb_694500): CI/CD with Git and deployment pipelines, monitoring, multi-layer security and administration |

### 📘 Exam references

- **[Microsoft Certified: Fabric Analytics Engineer Associate](https://learn.microsoft.com/en-us/credentials/certifications/fabric-analytics-engineer-associate/?wt.mc_id=studentamb_694500)**: certification overview, exam scheduling and the free renewal assessment (renews every 12 months).
- **[DP-600 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-600?wt.mc_id=studentamb_694500)**: the full skills-measured list, weightings, change log and a link to the official practice assessment. A score of 700 is needed to pass.
