# 项目进展日志（Project Progress）

## 阶段一：数据集深度核查、方向校准与四题设计（已完成 — 2026-12-01）
- 完成 `listings.csv`、`listings.parquet`、`past_rates.csv`、`past_rates.parquet` 对比审计，确认马来西亚精确样本为 **3,752 个完整 MYR 房源**与 **44,422 条月度记录**。
- 校准 **TT2L (Real Estate & Housing Market)** 领域定位与四道独立技术分析问题，更新 [Airbnb_项目数据初步整理.md](file:///c:/Users/aziel/Downloads/Project/Project/Airbnb_项目数据初步整理.md)。

---

## 阶段二：Notebook 框架与 Sections 1–4 数据清洗验证（已完成 — 2026-12-01）
- 建成 README、单次加载架构（相对路径 `./airbnb market data/`）、APA 文献综述（Section 1）、Data Understanding & Initial Checks（Section 2–3）与缺失值/异常值处理及 `past_rates` 特征聚合（Section 4），生成 [TT2L_GXX_Requirements.txt](file:///c:/Users/aziel/Downloads/Project/Project/TT2L_GXX_Requirements.txt)。

---

## 阶段三：全流程建模、评估、PPT 演示文稿与演讲稿交付（已完成 — 2026-12-13）

### 完成事项
1. **完整实现并端到端无报错跑通 [TT2L_GXX_Notebook.ipynb](file:///c:/Users/aziel/Downloads/Project/Project/TT2L_GXX_Notebook.ipynb)**（27 个 Cell，从头到尾 `jupyter nbconvert --execute` 耗时约 1 分 29 秒，退出码 `0`）：
   - **Section 5（EDA）**：绘制房价偏态分布、房型核密度、入住率 vs. RevPAR、7 类住宅物业 RevPAR 柱状图，以及 Top 8 城市 × 物业类型热力图与 12 个月（2025-02 至 2026-01）月度收益趋势图（12 月均收益高峰 `RM 2,643.74`，4/11 月低谷 `RM 1,466–1,475`）。
   - **Section 6.1（Q1 非参数统计推断与效应量）**：Kruskal-Wallis 显示物业类型对日均房价（$H=915.33, \epsilon^2=0.2428$）和 RevPAR（$H=396.11, \epsilon^2=0.1042$）具大/中等效应；Cliff's delta 成功区分统计显著与实际影响（如 *Swimming Pool* $p_{\text{bonf}}=0.0121$ 但 $\delta=-0.0653$ 为可忽略效应；*Superhost* 不提房价 $\delta=-0.0236$ 却使中位 RevPAR 提升 +65%：`RM 47.60 vs RM 28.90, \delta=+0.2503$）。
   - **Section 6.2（Q2 无泄漏 PCA + K-Means 资产分层）**：严格剔除房价与 RevPAR，仅基于供给侧规模与运营特征聚出 3 类市场分层：*Seg 0 低周转紧凑型*（n=1,765，中位 RevPAR `RM 17.90`）、*Seg 1 高周转城市公寓*（n=1,275，入住率 33%，中位 RevPAR `RM 65.20`）、*Seg 2 大户型团体/别墅*（n=712，中位房价 `RM 443.40`，中位 RevPAR `RM 65.50`）。
   - **Section 6.3（Q3 FP-Growth 关联规则挖掘）**：安装 `mlxtend 0.25.0`，分双轨挖掘 Top-25% RevPAR（$\ge$ `RM 74.33`）组合：`Dining table + Free parking on premises + Microwave + Superhost` 达到 50.4% 置信度、**Lift = 2.02**；纯物理设施轨（不含 Superhost）中该组合达 37.1% 置信度、**Lift = 1.48**。
   - **Section 6.4 & Section 7（Q4 回归建模、调优与诊断）**：5 折交叉验证与 80/20 测试集对比：`OLS` ($R^2=0.6851$, MAE `RM 80.43`) → `Random Forest` ($R^2=0.7453$, MAE `RM 69.85`) → 基线 `HistGradientBoosting` ($R^2=0.7728$, MAE `RM 67.41`) → `GridSearchCV` 调优后 `HGB` 达到 **$R^2=0.7868$, RMSE(log) `0.2867`, MAE `RM 66.65`**；剔除测试集中 99.5% 分位极端占位异常值后达到 **$R^2=0.7988$, MAE `RM 61.28`**。完成 VIF 共线性检查（最高 `bedrooms=5.49`）、残差图与测试集置换特征重要性排序（`guests` `0.2261`、`latitude` `0.1129`、`baths` `0.0632`、`longitude` `0.0384`、`property_category` `0.0356`）。
   - **Section 8–10 & References**：完整回答四道问题、提炼房地产投资者/房东实战建议、区分相关性与因果性，并说明约 300 条/城市采样上限与缺失物理面积/购置成本等局限性。

2. **生成 15 页演示文稿 [TT2L_GXX_Presentation.pptx](file:///c:/Users/aziel/Downloads/Project/Project/TT2L_GXX_Presentation.pptx)**
   - 使用 Notebook 实跑提取的高清图表（已校验全部 15 页图表与文本框边界零重叠）。

3. **编写 10 分钟内全员讲解稿 [presentation_script.md](file:///c:/Users/aziel/Downloads/Project/Project/doc/presentation_script.md)**
   - 按 4 位组员平均拆分为约 9 分 15 秒讲解词，覆盖全部方法理由、业务解释与局限性反思。

---

## 阶段四：正式命名 `TT2L_G10` 并迁移至 GitHub 仓库（已完成 — 2026-12-13）
- 将全部交付文件重命名并同步内部引用为官方组号 **`TT2L_G10`**：
  - [TT2L_G10_Notebook.ipynb](file:///c:/Users/aziel/Downloads/Project/Project/TT2L_G10_Notebook.ipynb)
  - [TT2L_G10_Presentation.pptx](file:///c:/Users/aziel/Downloads/Project/Project/TT2L_G10_Presentation.pptx)
  - [TT2L_G10_Requirements.txt](file:///c:/Users/aziel/Downloads/Project/Project/TT2L_G10_Requirements.txt)
- 新增 [README.md](file:///c:/Users/aziel/Downloads/Project/Project/README.md) 与 [.gitignore](file:///c:/Users/aziel/Downloads/Project/Project/.gitignore)（排除 `airbnb market data/` 原始大文件与课程 PDF/空白模板），初始化 Git 并推送至 `https://github.com/Azieltan/TT2L_G10`。

### 提交前仅剩的人工收尾清单（务必逐项核对）
1. 在 Notebook 第一个 Cell（README）与 PPT 第 1 页填入**全部组员学号、姓名及贡献比例**，并更新 Checklist 勾选状态。
3. 全体组员出镜录制演讲视频（**严禁超过 10 分钟**），上传至 YouTube 设为 **Unlisted（不公开列出）**，测试无登录即可打开后将链接填入 Notebook README。
4. 直接向 EbWise 分别上传 `.ipynb`、`.pptx`、`.txt`（**不要打包成 `.zip`**，**不要上传数据集文件**）。
