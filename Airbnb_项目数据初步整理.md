# Airbnb 数据集核查报告与项目方向定稿（TT2L）

> **更新日期**：2026-12-01  
> **适用课程**：CDS6214 Data Science Fundamentals（Semester 2630）  
> **截止时间**：2027-02-07（周日）23:59  
> **数据集来源**：[Airbnb Market Data: Asia-Pacific (Kaggle)](https://www.kaggle.com/datasets/jasonairroi/airbnb-market-data-asia-pacific)（许可：CC BY-NC 4.0，已获 tutor 批准）

---

## 1. 数据集全面核查结论（CSV vs. Parquet 实测对比）

本次通过 Python（`pandas 3.0.3` + `pyarrow 23.0.1`）对 `airbnb market data/` 下全部 4 个原始文件进行了完整对比核查，确认如下事实：

### 1.1 文件本质与结构对比
| 文件 | 形状（行 × 列） | 字段类型 | 异常记录情况 | 结论 |
|---|---:|---|---|---|
| `listings.csv`（标准读取） | 29,439 × 61 | 全文本解析 | 277 行列数异常（55~123 列） | 不可直接标准读取 |
| `listings.csv`（`escapechar='\\'`） | 29,440 × 61 | 全文本（需手动转类型） | 与 Parquet 完全一致，含 382 行错位续行 | 根源在上游导出，非仅 CSV 解析问题 |
| `listings.parquet` | 29,440 × 61 | **全部 61 列均为 `str`** | **同样存在 382 行非数字 `listing_id`** | **强烈建议在 Notebook 中优先读取 Parquet**，再在代码中显式转数值/布尔类型 |
| `past_rates.parquet` | 341,367 × 17 | **已正确定义数值/日期类型**（`int64`/`int32`/`float64`/`date`/`str`） | **0 行格式错误**，覆盖全球 29,057 个唯一 `listing_id` | 2025-02-01 至 2026-01-01 共 12 个月的月度面板数据，可与 `listings` 精准关联 |

### 1.2 异常行（382 行）的真实成因
- **并不是“Parquet 就完全干净”**：`listings.parquet` 与 `listings.csv`（加 `escapechar='\\'`）包含完全相同的 29,440 行。
- **真正原因**：上游导出数据时，部分房源的文本字段（如 `listing_type` / 房源标题残留）内嵌了**未转义的换行符与引号**（例如 `listing_id=18572614`、`34222614`），导致一条完整房源被拆成 2～4 行：
  - **前半截孤立行**（全球 295 行）：保留了纯数字 `listing_id` 与末尾的 `country/state/city`，但中间特征列全为 `NaN`；
  - **后半截续行**（全球 382 行）：`listing_id` 列变成了文本残片（如 `Tampoi BBU Larkin JB"`、`Surf-Café-Relax"`），后续列整体左移；
  - **行中截断行**（例如马来西亚 `listing_id=36707544`）：在 `room_type` 之后断裂，导致 `currency` 与全部 `ttm_*` 指标为 `NaN`。

### 1.3 马来西亚（`country == "Malaysia"`）核查后的精确样本量
- 原始 `country == "Malaysia"` 行数：**3,824 行**
  - 非数字 `listing_id` 续行碎片：**40 行**
  - 纯数字 `listing_id`：**3,784 个**
    - 前半截残缺行（`listing_type` 为空）：**31 行**
    - 行中截断行（`listing_id = 36707544`，Kuching）：**1 行**
    - **100% 完整且币种为 `MYR` 的有效马来西亚房源：3,752 个**（无重复 `listing_id`）
- **房源类型分布（基于 3,753 个有效 `room_type` 房源，其中 `36707544` 为 `entire_home`）**：
  - `entire_home`：3,304（完整有效样本中为 3,303）
  - `private_room`：413
  - `hotel_room`：36
  - `shared_room`：0
- **地理覆盖（9 个州 / 14 个城市，单城样本量约 197～299 条）**：
  - George Town (299)、Kuala Lumpur (298)、Iskandar Puteri (297)、Petaling Jaya (297)、Ipoh (297)、Johor Bahru (296)、Malacca City (296)、Sepang (293)、Kota Kinabalu (292)、Shah Alam (270)、Genting Highlands (214)、Kajang Municipal Council (210)、Kuching (197，完整样本 196)、Subang Jaya (197)。
  - **关键采样偏差提示**：多个主要城市均在 **296～299 条附近封顶（约 300 条上限）**，说明这是平台抓取的头部/配额样本，而非当地全量房源，必须在 Notebook 第 2 节 Limitations 与结论中明确指出！
- **关联月度面板 `past_rates.parquet`（对应 3,752 个完整房源）**：
  - 匹配行数：**44,422 行**，覆盖 **100%（3,752 / 3,752）** 的完整马来西亚房源。
  - 时间跨度：**2025-02-01 至 2026-01-01（共 12 个月）**。
  - 面板非平衡性提示：2025-02 至 2025-08 每月为 **3,743 个房源**，2025-09 降至 **3,637**，2025-10 至 2026-01 为 **3,646 个房源**（约 100 个房源缺少后 5 个月数据）。

### 1.4 预处理必须避开的 6 个数据陷阱（写进 Notebook 第 4 节可得高分）
1. **`ttm_adjusted_occupancy` 陷阱**：3,752 条完整房源中有 **2,120 条** 为 `0.000`，原因是当 `ttm_blocked_days == 0` 时该字段直接记为 0（而非实际入住率）。分析入住率必须使用 **`ttm_occupancy`**（均值 `0.213`，中位数 `0.159`，最大值 `0.934`，0 缺失）。
2. **`amenities` 重复标签陷阱**：单个房源的设施字符串内存在重复项（例如 `Wifi` 在 3,752 条房源中累计出现 3,884 次 = 103.5%）。解析设施前必须按房源去重（`set()`）。
3. **高缺失/低方差字段识别**：
   - `instant_book` 缺失 **3,276 / 3,752（87.3%）**，不宜直接用于核心建模；
   - `registration` 中 **3,745 / 3,752** 为 `false`，仅 1 条为 `true`，方差接近 0，应剔除；
   - `bedrooms` 缺失 **752 条**、`guests` 缺失 **239 条**、`professional_management` 缺失 **236 条**、`rating_overall` 缺失 **105 条**，需要结合 `guests`/`beds`/`room_type` 做有依据的插补并**对比插补前后分布**（对应 Rubric 第 2 项 5 分要求）。
4. **极端高价异常值**：例如 `21212913`（Petaling Jaya，Entire loft，仅 4 客 2 房，却标价 `RM 14,703.90/晚`，入住率仅 `3.3%`）和 `36128001`（Kota Kinabalu，Entire loft，`RM 7,618.40/晚`，入住率 `3.3%`）。这类低入住率高标价（防预订/月租占位标价）应在清洗中识别并讨论处理策略（如分位数截尾、对数变换或保留对照敏感性分析）。
5. **币种核实**：`ttm_avg_rate_native / ttm_avg_rate` 中位数为 **4.307**（IQR `4.303–4.311`），确认 `*_native` 字段单位为 **MYR（马来西亚令吉）**，非 native 字段为 **USD**。涉及马来西亚房产收益分析时统一使用 `*_native`（MYR）并标明单位。
6. **季节性波动特征（`past_rates` 实测）**：2025 年 **12 月**为全年收益高峰（月均收益 `RM 2,643.74`，中位数 `RM 1,381.00`，平均入住率 `0.26`），2025 年 **6–8 月**与 **2 月**次之；**4 月**与 **11 月**为低谷（中位入住率仅 `0.10` 与 `0.07`）。

---

## 2. 项目总方向定位（严格对齐 TT2L 领域与评分标准）

### 2.1 为什么必须从“Real Estate & Housing Market”角度切题？
根据 `2630 Project guidelines.pdf` 第 3 节 Domain Allocation：
- **TT1L**：Tourism, Aviation & Hotel Booking
- **TT2L（本组所在班别）**：**Real Estate & Housing Market**
- **TT3L**：Food Nutrition & Restaurants
- 违规惩罚：*Using data from an unassigned domain: -20 marks*。

虽然 Airbnb 数据集天然带有“旅游短租”属性，但本组作为 **TT2L**，**问题陈述（Problem Statement）、文献综述（Literature Review）、四个分析问题以及商业应用建议必须立足于“马来西亚城市住宅短租（STR）房产市场与资产收益表现”**，切勿写成泛泛的“游客出行住宿推荐”。

### 2.2 推荐 Problem Statement（核心问题陈述方向）
> **主题建议**：*Evaluating Pricing Determinants, Asset Segmentation, and Rental Yield Drivers in Malaysia's Urban Residential Short-Term Rental (STR) Housing Market*  
> **核心逻辑**：在马来西亚主要城市（吉隆坡、槟城、新山、马六甲、亚庇等）住宅短租市场高度同质化（以公寓 Condo/Rental Unit 为主）且存在显著城市配额与季节性波动的背景下，房产投资者、业主及城市住房管理者缺乏量化的资产定价与收益（RevPAR / Nightly Rate）评估依据。本项目结合房源静态物业特征（`listings.parquet`）与 12 个月纵向运营表现（`past_rates.parquet`），通过四个递进且技术方法完全独立的数据科学任务，系统揭示不同物业类型、设施组合、市场分层与区位特征对住宅短租定价与收益的影响机制。

---

## 3. 四个分析问题定稿（紧扣 Guidelines + Notebook 模板 + Rubric 满分标准）

> **Guidelines 硬性规定**：四个问题必须使用 **4 种完全不同的分析技术/算法**；方法重叠将被合并计为 1 个分析。  
> **Rubric Criterion 6（5 分 Exemplary）要求**：*Integrates four distinct techniques into a cohesive analytical pipeline where earlier findings inform later modeling.*（四个独立技术构成前序结果赋能后续建模的连贯流水线。）

| 编号 | 研究问题（Real Estate & Housing Market 视角） | 采用的独立技术家族 | 关键指标与假设检验/验证 | 在流水线中的承接关系 |
|---|---|---|---|---|
| **Q1** | **住宅物业结构与配套对房价及单位房源收益（RevPAR）的差异效应**：不同物业类型（公寓/有地住宅/酒店式房间）、Superhost 资质及核心住宅配套（泳池、健身房、免费停车等）是否对日均房价（`ttm_avg_rate_native`）与每可用房收益（`ttm_revpar_native`）产生显著且具实际价值的差异？ | **非参数统计推断与效应量分析**（Kruskal-Wallis H 检验、Mann-Whitney U 检验、Dunn 事后检验 + Bonferroni 校正、Cliff's delta / $\epsilon^2$ 效应量） | 显著区分“统计显著（p 值）”与“实际业务影响（效应量）”，避免在大样本下误把微小差异当重大发现（直接对应 Rubric Criterion 7） | 为 Q2 聚类筛选核心区分变量，为 Q3/Q4 提供先验差异特征 |
| **Q2** | **马来西亚城市短租房产市场资产分层（Market Segmentation）**：综合住宅容量（客容量/卧室/卫浴）、定价水平、入住率及运营特征，马来西亚短租房源可划分为哪些具有清晰房地产画像的资产细分市场？ | **无监督降维与聚类分析**（`StandardScaler` + PCA 降维可视化 + K-Means 聚类；结合手肘法、轮廓系数 Silhouette Score、Davies-Bouldin 指数与层次聚类交叉验证） | 输出 3～4 个可解释的房产资产分层（如“大众高周转公寓”、“家庭型大户型住宅”、“高价低入住率豪宅/占位房源”） | 生成的 **`market_segment`（市场分层标签）** 直接输入 Q3 关联规则与 Q4 预测模型，并用于对比不同分层的 12 个月季节抗风险能力 |
| **Q3** | **高收益房产的设施组合模式挖掘（Amenity Bundle Mining）**：在公寓及住宅房源中，哪些住宅设施组合与物业属性高频共现并显著提升进入“高收益/高 RevPAR 梯队（Top 25%）”的概率？ | **关联规则挖掘（Association Rule Mining）**（`mlxtend` FP-Growth / Apriori 算法，基于去重后的 `amenities` + 物业类型/Q2 市场分层构建事务矩阵） | 设定合理 `min_support` 与 `min_confidence`，以 **Lift > 1.2** 筛选出真正提升高收益概率的“黄金设施组合”（例如 `Pool + Gym + Elevator + Free parking` 等协同效应） | 提取出的 **高 Lift 设施组合二元特征（Amenity Bundle Flags）** 作为关键工程特征输入 Q4 预测模型 |
| **Q4** | **住宅短租日均房价（`log(ttm_avg_rate_native)`）预测与核心驱动因子解析**：结合物业结构、城市区位与经纬度、Q2 资产分层、Q3 高 Lift 设施组合及 `past_rates` 纵向预订特征（平均提前预订天数 `avg_lead_time`、平均入住时长 `avg_los`、季节波动率 `rate_cv`），能否准确预测房源定价并量化各因子的边际贡献？ | **有监督回归建模对比与可解释性分析**（OLS/Ridge 线性基线 vs. Random Forest vs. Gradient Boosting / LightGBM；K-Fold 交叉验证 + 残差诊断 + VIF 共线性检查 + Permutation Importance / SHAP） | 对比 RMSE、MAE 与 $R^2$ 的指标权衡（例如极端高价房源下 MAE vs RMSE 差异）；检验线性模型共线性与残差分布；区分相关性与因果性 | 汇聚 Q1–Q3 及 `past_rates` 特征完成端到端预测与房东/投资者定价决策支持 |

> **说明**：`past_rates.parquet`（44,422 条月度记录）将在 **Section 5（EDA）** 中独立呈现马来西亚各主要城市 12 个月（2025-02 至 2026-01）的入住率、房价与收益季节性热力图/趋势图，并在 **Section 4（特征工程）** 中聚合为房源级运营行为特征（平均提前预订天数、平均住期、旺淡季收益波动系数）注入 Q2 与 Q4，使两张表真正融为一体，同时完全不与 Q1–Q4 的四种技术重叠！

---

## 4. 确保未来项目完全合规的行动路线图（Checklist & 避坑指南）

### 4.1 必须严格遵守的课程红线（任一违反将直接重扣分甚至挂科）
1. **文件命名规范**：将模板文件名修改为小组真实编号（假设为第 X 组）：
   - `TT2L_GXX_Notebook.ipynb`
   - `TT2L_GXX_Presentation.pptx`（约 15 页）
   - `TT2L_GXX_Requirements.txt`（强烈建议提供，并在 Notebook 中打印 Python 与关键库版本）
   - **不可提交压缩包（NO `.zip`）**，**不可提交修改后的数据文件**。
2. **数据单次加载规则（Strict）**：
   - 只能在 Notebook **同一个初始数据加载 Cell** 中读取原始文件（`listings.parquet` 与 `past_rates.parquet` 各读一次），后续所有过滤、清洗、复制必须在内存中通过 `.copy()` 完成；**任何其他 Cell 再次从磁盘读取数据文件将被判 0 分**。
   - **全部使用相对路径**（例如 `./airbnb market data/listings.parquet`），并在 README 中写明考官从 Kaggle 下载原始数据后应放置的文件夹名称与相对路径。
3. **可复现性要求**：
   - 固定随机种子（如 `RANDOM_STATE = 42`）；
   - Notebook 必须能在全新环境中 **Top-to-Bottom 一键无报错运行**（*Non-Negotiable Rule: 考官端无法运行则 Code 与 Presentation 两部分同时判 Fail*）。
4. **README 首格完整填写**：
   - 项目标题、Tutorial (`TT2L`)、Group ID、全体组员学号/姓名/贡献百分比（需全员同意）、数据集原始 Kaggle 链接、下载步骤、2–4 句简介、1–3 步运行说明、以及**有效且可公开/不公开访问（Unlisted）的 YouTube 视频链接**（限时 ≤ 10 分钟，全体组员需出镜讲解，缺失或打不开视频链接直接扣 20 分甚至演示部分 0 分）。
5. **学术诚信与文献引用**：
   - 全文引用（学术论文、Kaggle 数据集、Python 库文档等）必须统一采用 **APA 格式**（例如在 Introduction 与 References 中列出真实可核查的 Airbnb 房产定价/短租经济文献与库文档）。

### 4.2 建议的开发推进阶段
- **阶段 1（已完成）**：原始 CSV/Parquet 数据审计、异常行原因定位、TT2L 领域定位与四题流水线设计。
- **阶段 2（下一步建议）**：组员确认组号（`GXX`）、分工比例，并在 `TT2L_GXX_Notebook.ipynb` 中完成 **Section 1–4**（README、APA 文献综述、单次数据加载、异常行清洗、缺失值插补前后分布验证、特征工程与 `past_rates` 特征聚合）。
- **阶段 3**：完成 **Section 5–7**（多变量 EDA + 12 个月季节性可视化、Q1 非参数检验、Q2 PCA+K-Means 聚类、Q3 FP-Growth 关联规则、Q4 回归建模对比与残差/VIF/SHAP 分析）。
- **阶段 4**：完成 **Section 8–10 & 演示材料**（四题结构化回答、房地产业务洞察与局限性反思、制作约 15 页 `TT2L_GXX_Presentation.pptx`、录制 ≤10 分钟全员出镜视频并测试、在干净虚拟环境中从头到尾跑通 Notebook）。
