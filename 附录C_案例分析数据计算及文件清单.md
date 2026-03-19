# 附录C 第六章制度机会结构定量检验的方法与详细结果

本附录为第六章制度机会结构与多边卫生机构资金指定化（earmarking）的定量分析提供完整的方法说明、数据表格与统计结果，包括机构分类与描述性统计、Fisher精确检验与卡方检验结果、面板回归模型比较、以及参照组轮换稳健性检验。

---

## C.1 机构分类与分期描述性统计

### C.1.1 分类依据

本研究将DAC卫生ODA流向的多边机构依据治理结构分为三大类（五细类）：

- **平权型（Egalitarian, E）**：一国一票或近似平权治理的联合国专门机构，包括WHO (E1)、UNICEF (E2)、UNFPA (E3)、UNAIDS (E4)。
- **股东型-优惠窗口（Shareholder-Concessional, S_C）**：以加权投票为治理基础的多边开发银行优惠贷款窗口，包括WB-IDA (S1a)、AfDF (S2a)、AsDF (S3a)、IDB Fund/FSO (S4a)。
- **股东型-非优惠窗口（Shareholder-Non-Concessional, S_NC）**：多边开发银行非优惠窗口，包括WB-IBRD (S1b)、WB-IFC (S1c)、AfDB (S2b)、AsDB (S3b)、IDB Bank/Capital (S4b)。
- **混合型（Hybrid, H）**：采用多方利益相关者治理的新型全球卫生机构，包括Gavi (H1)、Global Fund (H2)、Unitaid (H3)、CEPI (H4)。

三大类合并方案为：E（平权型）、S（股东型，含S_C与S_NC）、H（混合型）。

### C.1.2 分期描述性统计

**表C-1：各机构分期资金结构（百万美元，2016至2019 vs. 2020至2023）**

#### 2016至2019年（常态期II）

| 细类 | 代码 | 机构名称 | 核心资金 (M) | 指定资金 (M) | 指定比率 (%) | 指定程度 |
|------|------|---------|-------------|-------------|-------------|---------|
| E | E1 | WHO | 3,223.8 | 6,358.7 | 66.4 | High |
| E | E2 | UNICEF | 0 | 21,709.3 | 100.0 | High |
| E | E3 | UNFPA | 3,010.6 | 4,383.0 | 59.3 | High |
| E | E4 | UNAIDS | 1,704.1 | 103.2 | 5.7 | Low |
| H | H1 | Gavi (incl. AMC/IFFIm) | 10,458.3 | 870.4 | 7.7 | Low |
| H | H2 | Global Fund | 28,881.8 | 112.4 | 0.4 | Low |
| H | H3 | Unitaid | 1,596.2 | 7.0 | 0.4 | Low |
| H | H4 | CEPI | 198.0 | 0 | 0.0 | Low |
| S_C | S1a | WB - IDA | 68,224.9 | 741.1 | 1.1 | Low |
| S_C | S2a | AfDF (African Fund) | 13,775.9 | 93.4 | 0.7 | Low |
| S_C | S3a | AsDF (Asian Fund) | 5,273.8 | 21.5 | 0.4 | Low |
| S_C | S4a | IDB Fund (FSO) | 305.6 | 50.6 | 14.2 | Low |
| S_NC | S1b | WB - IBRD | 3,656.9 | 12,980.2 | 78.0 | High |
| S_NC | S1c | WB - IFC | 47.5 | 3,649.7 | 98.7 | High |
| S_NC | S2b | AfDB (African Bank) | 1,709.3 | 1,858.0 | 52.1 | High |
| S_NC | S3b | AsDB (Asian Bank) | 668.9 | 1,897.9 | 73.9 | High |
| S_NC | S4b | IDB Bank (Capital) | 1,046.7 | 1,186.6 | 53.1 | High |

#### 2020至2023年（危机期）

| 细类 | 代码 | 机构名称 | 核心资金 (M) | 指定资金 (M) | 指定比率 (%) | 指定程度 |
|------|------|---------|-------------|-------------|-------------|---------|
| E | E1 | WHO | 5,009.1 | 10,710.2 | 68.1 | High |
| E | E2 | UNICEF | 0 | 24,036.7 | 100.0 | High |
| E | E3 | UNFPA | 3,260.6 | 4,255.5 | 56.6 | High |
| E | E4 | UNAIDS | 1,601.8 | 168.0 | 9.5 | Low |
| H | H1 | Gavi (incl. AMC/IFFIm) | 24,468.0 | 11,771.8 | 32.5 | Medium |
| H | H2 | Global Fund | 39,326.3 | 3,368.1 | 7.9 | Low |
| H | H3 | Unitaid | 1,026.6 | 408.6 | 28.5 | Medium |
| H | H4 | CEPI | 1,099.0 | 772.1 | 41.3 | Medium |
| S_C | S1a | WB - IDA | 60,876.1 | 1,071.8 | 1.7 | Low |
| S_C | S2a | AfDF (African Fund) | 16,146.1 | 481.3 | 2.9 | Low |
| S_C | S3a | AsDF (Asian Fund) | 3,245.7 | 15.5 | 0.5 | Low |
| S_C | S4a | IDB Fund (FSO) | 1.3 | 11.4 | 89.6 | High |
| S_NC | S1b | WB - IBRD | 7,178.0 | 15,297.6 | 68.1 | High |
| S_NC | S1c | WB - IFC | 3,858.0 | 2,143.7 | 35.7 | Medium |
| S_NC | S2b | AfDB (African Bank) | 3,419.9 | 2,194.0 | 39.1 | Medium |
| S_NC | S3b | AsDB (Asian Bank) | 851.0 | 1,734.5 | 67.1 | High |
| S_NC | S4b | IDB Bank (Capital) | 226.7 | 925.4 | 80.3 | High |

说明：指定比率 = 指定资金 / (核心资金 + 指定资金) × 100%。"指定程度"按50%为界划分High/Low，Medium为危机期新增的中间状态（30%–50%区间）。

---

## C.2 指定比率分布的独立性检验

### C.2.1 Fisher精确检验（机构计数）

Fisher精确检验以机构为单位，检验治理类型与指定程度分类（High vs. Low）之间的独立性。

**表C-2：Fisher精确检验结果**

| 时期 | 检验规格 | p值 | 显著性 |
|------|---------|-----|--------|
| 全时期合并 | 3×2 (E/S/H) | 0.298 | 否 |
| 全时期合并 | 5×2 (五细类) | 0.014 | 是 ** |
| 2016–2019 | 3×2 (E/S/H) | 0.154 | 否 |
| 2016–2019 | 5×2 (五细类) | 0.001 | 是 *** |
| 2020–2023 | 3×2 (E/S/H) | 0.735 | 否 |
| 2020–2023 | 5×2 (五细类) | 0.165 | 否 |

解读：在常态期（2016–2019），五细类分类下治理类型与指定程度之间存在高度显著的非独立性（p = 0.001），主要驱动力来自股东型优惠窗口（S_C）与非优惠窗口（S_NC）之间的系统性差异。当合并为三大类（E/S/H）后，S_C与S_NC的内部异质性被掩盖，检验不再显著。危机期（2020–2023）中，混合型机构的指定比率普遍上升（Gavi从7.7%升至32.5%，CEPI从0%升至41.3%），使得类型间分布差异趋于模糊。

### C.2.2 卡方检验（金额加权）

卡方检验以实际资金流量为权重，检验治理类型与资金配置方式之间的关联。

**表C-3：卡方检验结果（金额加权）**

| 时期 | 检验规格 | χ² | p值 | 显著性 |
|------|---------|------|-----|--------|
| 全时期合并 | 3×2 (E/S/H) | 197,458.6 | < 0.001 | 是 *** |
| 全时期合并 | 5×2 (五细类) | 350,743.1 | < 0.001 | 是 *** |
| 2016–2019 | 3×2 (E/S/H) | 73,345.9 | < 0.001 | 是 *** |
| 2016–2019 | 5×2 (五细类) | 132,380.0 | < 0.001 | 是 *** |
| 2020–2023 | 3×2 (E/S/H) | 65,614.6 | < 0.001 | 是 *** |
| 2020–2023 | 5×2 (五细类) | 104,496.3 | < 0.001 | 是 *** |

解读：金额加权后所有检验均高度显著，表明不同治理类型的资金在核心与指定之间的配置存在系统性差异。大体量机构（如IDA、Global Fund）的资金集中于核心渠道，而平权型机构和股东型非优惠窗口的资金则更多通过指定渠道流出。

---

## C.3 面板回归模型比较

### C.3.1 模型设定

以机构-年度为观测单位，因变量为指定比率（earmarked / total），自变量包括治理类型虚拟变量、时期虚拟变量（Post = 2020–2023）、交互项、以及控制变量（机构总资金规模对数、G7国家出资份额）。

- **M1（基线模型）**：固定效应面板模型（plm），含治理类型主效应与控制变量，无时期效应
- **M2（冲击模型）**：在M1基础上加入时期虚拟变量（Post），无交互项
- **M3（交互模型）**：混合效应模型（lmer），含治理类型主效应、时期效应与类型×时期交互项
- **M4（简化模型）**：将S与E合并为"non-egalitarian"对照H，检验混合型的独特性

### C.3.2 模型系数表

**表C-4：面板回归模型比较**

| 变量 | M1: Baseline (plm) | M2: Shock (plm) | M3: Interaction (lmer) | M4: Simplified (lmer) |
|------|---------------------|------------------|------------------------|----------------------|
| (Intercept) | 0.5157 (0.2021)\* | 0.5114 (0.2042)\* | 0.7562 (0.2415)\*\* | 0.5318 (0.2504)\* |
| type\_S\_C | −0.4670 (0.1487)\*\* | −0.4656 (0.1512)\*\* | — | — |
| type\_S\_NC | 0.0714 (0.1364) | 0.0716 (0.1388) | — | — |
| type\_H | −0.4380 (0.1504)\*\* | −0.4366 (0.1529)\*\* | −0.5426 (0.2262)\* | — |
| log\_total | 0.0024 (0.0206) | 0.0026 (0.0208) | −0.0174 (0.0241) | 0.0180 (0.0245) |
| g7\_share | 0.0764 (0.1838) | 0.0701 (0.1845) | −0.0834 (0.1760) | −0.1524 (0.1881) |
| period\_post | — | 0.0121 (0.0327) | 0.0101 (0.0611) | 0.0062 (0.0662) |
| type\_S | — | — | −0.1141 (0.1887) | — |
| type\_S × post | — | — | −0.1052 (0.0740) | — |
| type\_H × post | — | — | 0.2596 (0.0883)\*\* | — |
| non\_egalitarian | — | — | — | −0.2144 (0.1896) |
| non\_egal. × post | — | — | — | 0.0076 (0.0757) |

注：括号内为标准误。\* p < 0.05，\*\* p < 0.01，\*\*\* p < 0.001。plm为固定效应面板模型，lmer为混合效应模型。

### C.3.3 核心发现

1. **混合型机构的危机响应独特性**：M3中type\_H × post的交互项系数为0.2596（p < 0.01），表明混合型机构在危机期的指定比率上升幅度显著高于平权型（参照组）。这一效应在控制机构规模和G7出资份额后依然稳健。

2. **股东型优惠窗口的制度刚性**：M1和M2中type\_S\_C的主效应系数约为−0.47（p < 0.01），表明股东型优惠窗口的指定比率系统性低于平权型机构约47个百分点，反映其增资周期锁定的核心资金结构。

3. **非优惠窗口与平权型的趋同**：type\_S\_NC的系数在所有模型中均不显著，说明股东型非优惠窗口的指定比率与平权型机构无系统性差异。

4. **简化模型的对比失败**：M4将E与S合并后，交互项不再显著（0.0076, ns），印证了混合型的独特性来自与平权型的对比，而非与所有非混合型的对比。

---

## C.4 参照组轮换稳健性检验

为验证M3交互模型的稳健性，分别以平权型（E）、股东型（S）和混合型（H）为参照组重新估计模型，检查核心结论是否因参照组选择而改变。

### C.4.1 系数森林图

**图C-1：参照组轮换系数比较**

![参照组轮换系数比较](Fig_RefGroup_Rotation_Comparison.png)

说明：红色圆点表示95%置信区间不包含零（p < 0.05），灰色圆点表示不显著。交互项的正值表示相对于参照组，该类型在危机后Earmarking上升更多。

### C.4.2 三组参照的交叉验证

**以E（平权型）为参照**：

- H × Post = 0.2596\*\*：混合型的危机期指定比率上升幅度显著高于平权型
- S × Post = −0.0051 (ns)：股东型与平权型无显著差异
- H (main) = −0.5426\*：混合型在常态期指定比率显著低于平权型

**以S（股东型）为参照**：

- H × Post = 0.3648\*\*：混合型的危机期上升幅度显著高于股东型
- E (main) = 0.1141 (ns)：平权型与股东型无显著差异
- E × Post = 0.1052 (ns)：平权型与股东型在危机响应上无显著差异
- Period (Post) = −0.0952\* ：股东型在危机期指定比率有微弱下降趋势

**以H（混合型）为参照**：

- E (main) = 0.5426\*：平权型在常态期指定比率显著高于混合型
- S (main) = 0.4285\*：股东型在常态期指定比率同样显著高于混合型
- E × Post = −0.2596\*\*：平权型的危机期上升幅度显著低于混合型（即M3结论的镜像）
- S × Post = −0.3648\*\*：股东型的危机期上升幅度同样显著低于混合型

### C.4.3 稳健性结论

三组参照轮换的结果完全一致：无论以何种治理类型为基准，混合型（Hybrid）机构在危机期的指定比率上升幅度均显著高于平权型和股东型。这一发现具有参照组无关的稳健性，支持第六章关于"新型多边平台的治理弹性为捐助国提供了危机条件下的制度机会结构"的核心论点。

---

## C.5 变量定义与数据来源

**表C-5：变量操作化**

| 变量 | 操作化定义 | 数据来源 |
|------|-----------|---------|
| 指定比率（因变量） | Earmarked / (Core + Earmarked)，机构-年度层面 | OECD CRS |
| 治理类型 | E（平权型）/ S\_C（股东-优惠）/ S\_NC（股东-非优惠）/ H（混合型） | 各机构章程与治理文件 |
| 时期 | Pre = 2016–2019，Post = 2020–2023 | — |
| log\_total | ln(核心资金 + 指定资金)，控制机构规模 | OECD CRS |
| g7\_share | G7国家出资占该机构总出资的比重，控制大国影响 | OECD CRS |

---
---

# 附录D 案例分析核心政策文件与国际组织报告清单

本附录汇总第六章（制度机会结构与国家卫生外交偏好）和第七章（典型国家卫生外交模式案例比较分析）案例追踪所依据的核心政策文件与国际组织报告。文件按章节和分析对象分类编排，不重复列出已在各章参考文献中标注的学术期刊论文。

---

## 第一部分 第六章：制度机会结构案例分析文件

### 一、多边机构治理与融资文件

| 序号 | 文件名称 | 发布机构 | 日期 |
|------|---------|---------|------|
| 1 | Programme Budget 2022-2023 | WHO | 2022 |
| 2 | Sustainable Financing: Report of the Working Group (Document A75/9) | WHO | 2022 |
| 3 | Voluntary Contributions by Fund and by Contributor, 2023 (Document A77/INF./2) | WHO | 2024 |
| 4 | Report of the Ebola Interim Assessment Panel | WHO | 2015 |
| 5 | World Health Assembly Agrees Historic Decision to Sustainably Finance WHO（新闻稿） | WHO | 2022-05-24 |
| 6 | IDA19: Ten Years to 2030 — Growth, People, Resilience | World Bank | 2019 |
| 7 | IDA20: Building Back Better from the Crisis — Toward a Green, Resilient, and Inclusive Future | World Bank | 2021 |
| 8 | IDA18: Setting the Agenda — Strategic Directions | World Bank | 2016 |
| 9 | IDA18 Donor Contributions | World Bank | 2017 |
| 10 | IBRD Subscriptions and Voting Power of Member Countries | World Bank | 2025 |
| 11 | Bylaws of the Global Fund to Fight AIDS, Tuberculosis and Malaria (Board Decision B38-DP05) | Global Fund | 2023 |
| 12 | Statutes of the Gavi Alliance | Gavi | 2023 |
| 13 | COVAX Facility: Structure and Principles | Gavi | 2020 |
| 14 | COVAX Facility Governance Explained | Gavi | 2020 |
| 15 | Global Fund Donors Pledge US$14 Billion in Fight to End Epidemics（第六次增资里昂会议） | Global Fund | 2019 |
| 16 | Pledges at the Global Fund Seventh Replenishment Conference | Global Fund | 2022 |

### 二、法国案例文件

| 序号 | 文件名称 | 发布机构 | 日期 |
|------|---------|---------|------|
| 1 | Stratégie française en santé mondiale 2023-2027（法国全球卫生战略） | 法国外交部（MEAE） | 2023 |
| 2 | Report on French Official Development Assistance Figures for 2021 | 法国外交部 | 2022 |
| 3 | L'aide au développement（发展援助概况） | 法国财政总司（DGT） | 2023 |
| 4 | Le Fonds Français Muskoka: Rapport 2010-2020（穆斯科卡基金十年报告） | Fonds Français Muskoka | 2021 |
| 5 | Loi n° 2005-1720 du 30 décembre 2005, Article 22（航空团结税法案） | 法国法律公报（Legifrance） | 2005 |
| 6 | Summary Evaluation of France's Contribution to Unitaid (2006-2022) | 法国外交部 | 2023 |
| 7 | France's Contribution to the ACT-A Program | WHO | 2020 |
| 8 | With COVAX: France Is a Major Player in Vaccine Solidarity | 法国外交部 | 2022 |
| 9 | France Has Fulfilled and Gone Beyond Its Commitment to Donate COVID-19 Vaccine Doses | 法国常驻联合国代表团 | 2022 |
| 10 | France Makes Important Vaccine Dose Donation to COVAX | Gavi | 2021 |
| 11 | Global Solidarity Levies in Real Life: Lessons from the French Taxes | Friends of the Global Fund Europe | 2025 |
| 12 | Global Forum for Vaccine Sovereignty and Innovation（巴黎疫苗主权论坛） | Gavi | 2024 |
| 13 | Government Donor Profile: France | Global Fund | 2025 |
| 14 | Donor Profile: France | Gavi | 2025 |
| 15 | France: Partner in Global Health (Contributor Profile) | WHO | 2025 |

### 三、韩国案例文件

| 序号 | 文件名称 | 发布机构 | 日期 |
|------|---------|---------|------|
| 1 | KOICA Annual Report 2022 | 韩国国际合作机构（KOICA） | 2022 |
| 2 | Global Disease Eradication Fund Act (Act No. 14404; amended Act No. 19273) | 韩国法律信息中心 | 2016/2023 |
| 3 | 3rd Meeting of Committee on Operation of Global Disease Eradication Fund Held | 韩国外交部 | 2024 |
| 4 | Apply for Junior Professional Officer (JPO) Program（JPO项目公告） | 韩国外交部 | 2017 |
| 5 | Go WHO-KDCA Fellowship Programme | WHO 西太区办事处 | 2023 |
| 6 | Go WHO Korea Fellowship Programme | WHO 西太区办事处 | 2023 |
| 7 | Republic of Korea Enhances Health Emergency Workforce through Partnership with GOARN | WHO 西太区办事处 | 2024 |
| 8 | Professor Shin Young-soo Elected as the Regional Director of the WHO（申荣洙当选） | 韩国外交部 | 2008 |
| 9 | Asia-Pacific Centre for Environment and Health（亚太环境与健康中心） | WHO 西太区办事处 | 2019 |
| 10 | Republic of Korea Prepays Outstanding Credits to IDA | World Bank | 2009 |
| 11 | A Decade of Innovation: Republic of Korea and World Bank Group Partnership for Sustainable Development | World Bank 韩国办公室 | 2023 |
| 12 | Can IDA Weather the Development Finance Storm? | Center for Global Development | 2025 |
| 13 | Republic of Korea Strengthens Global Health Efforts with US$22 Million in Support for Unitaid | Unitaid | 2024 |
| 14 | CEPI Expands Global Manufacturing Network | CEPI | 2021 |
| 15 | Government Donor Profile: Republic of Korea | Global Fund | 2025 |
| 16 | Donor Profile: Republic of Korea | Gavi | 2025 |

---

## 第二部分 第七章：四国过程追踪核心文件

### 一、美国（战略控制模式）

#### （一）立法与行政文件

| 序号 | 文件名称 | 类型 | 日期 |
|------|---------|------|------|
| 1 | United States Leadership Against HIV/AIDS, Tuberculosis, and Malaria Act of 2003 (P.L. 108-25, 117 Stat. 711) | 联邦法律 | 2003-05-27 |
| 2 | Tom Lantos and Henry J. Hyde United States Global Leadership Against HIV/AIDS, Tuberculosis, and Malaria Reauthorization Act of 2008 (P.L. 110-293) | 联邦法律 | 2008-07-30 |
| 3 | PEPFAR Stewardship and Oversight Act of 2013 (P.L. 113-56, 127 Stat. 648) | 联邦法律 | 2013-12-02 |
| 4 | PEPFAR Extension Act of 2018 (P.L. 115-305) | 联邦法律 | 2018-12-11 |
| 5 | Further Consolidated Appropriations Act, 2024 (P.L. 118-47)，含PEPFAR一年期重新授权 | 联邦法律 | 2024-03-23 |
| 6 | American Rescue Plan Act of 2021 (P.L. 117-2) | 联邦法律 | 2021-03-11 |
| 7 | James M. Inhofe National Defense Authorization Act for Fiscal Year 2023 (P.L. 117-263), Title LV（全球卫生安全条款） | 联邦法律 | 2022 |
| 8 | Consolidated Appropriations Act, 2021 (P.L. 116-260)，含COVAX AMC拨款 | 联邦法律 | 2020-12-27 |
| 9 | Executive Order 13747: Advancing the Global Health Security Agenda | 行政命令 | 2016-11-04 |
| 10 | Executive Order 14155: Withdrawing the United States from the World Health Organization (90 Fed. Reg. 8361) | 行政命令 | 2025-01-20 |
| 11 | Presidential Memorandum: Mexico City Policy Reinstatement（特朗普第一任期） | 总统备忘录 | 2017-01-23 |
| 12 | Presidential Memorandum: Protecting Women's Health at Home and Abroad（拜登废除） | 总统备忘录 | 2021-01-28 |
| 13 | Promoting Human Flourishing in Foreign Assistance (PHFFA)（三项联邦公报最终规则） | 联邦法规 | 2026-01-27 |
| 14 | Global Health Security Strategy 2019 | 白宫 | 2019-05 |
| 15 | Global Health Security Strategy 2024（更新版） | 白宫 | 2024-04-16 |
| 16 | National Security Strategy 2022 | 白宫 | 2022-10 |
| 17 | National Biodefense Strategy and Implementation Plan | 白宫 | 2022-10 |
| 18 | State/USAID Joint Strategic Plan FY 2022-2026 | 国务院/USAID | 2022 |
| 19 | USAID Private-Sector Engagement Policy | USAID | 2018 |
| 20 | Fact Sheet: President Biden to Announce $4 Billion Commitment to COVAX | 白宫 | 2021-02-19 |

#### （二）审计与评估报告

| 序号 | 文件名称 | 发布机构 | 日期 |
|------|---------|---------|------|
| 1 | GAO-20-347: Global Health Assistance — Awardees' Declined and Discontinued Activities from the Protecting Life in Global Health Assistance Policy | GAO | 2020 |
| 2 | GAO-21-374: President's Emergency Plan for AIDS Relief — State Should Improve Data Quality and Assess Long-Term Resource Needs | GAO | 2021-05 |
| 3 | GAO-23-105347: Global Health — PEPFAR Has Not Ensured Country Team Staffing Aligns with Targets | GAO | 2023 |
| 4 | GAO报告：Operation Warp Speed相关审计 | GAO | 2021-2022 |

#### （三）数据与统计来源

| 序号 | 文件名称 | 发布机构 |
|------|---------|---------|
| 1 | U.S. Federal Funding for HIV/AIDS: Trends Over Time（更新至2024） | KFF |
| 2 | The U.S. President's Emergency Plan for AIDS Relief (PEPFAR) Fact Sheet | KFF |
| 3 | PEPFAR Funding: Fact Sheet | KFF |
| 4 | U.S. Global Health Budget: Fact Sheet | KFF |
| 5 | The U.S. Government and Global Health Security | KFF |
| 6 | The Trump Administration's FY2026 Budget Request for Global Health | KFF |
| 7 | The U.S. and the WHO（捐资数据） | KFF |
| 8 | The U.S. and the Global Fund（捐资数据） | KFF |
| 9 | The U.S. and Gavi（捐资数据） | KFF |
| 10 | Global COVID-19 Vaccine Donations（更新至2024年2月） | KFF |
| 11 | PEPFAR Reauthorization: Fact Sheet | KFF |
| 12 | Trends in U.S. Global Health Appropriations | CSIS |
| 13 | Financing Global Health 2023 | IHME |

#### （四）其他关键文件

| 序号 | 文件名称 | 来源 | 日期 |
|------|---------|------|------|
| 1 | George W. Bush, "I Saw a Problem and Launched PEPFAR. Congress Should Reauthorize It" | *Washington Post* | 2023-09 |
| 2 | Pandemic Fund Governance Framework | World Bank | 2022-06-30 |
| 3 | Pandemic Fund: Two-Year Progress Report | World Bank | 2026-02 |

---

### 二、英国（制度杠杆模式）

#### （一）立法与行政文件

| 序号 | 文件名称 | 类型 | 日期 |
|------|---------|------|------|
| 1 | International Development Act 2002 (c.1) | 议会法案 | 2002-02-26 |
| 2 | International Development (Official Development Assistance Target) Act 2015 | 议会法案 | 2015 |
| 3 | Hansard, HC Deb, Vol. 677, c.670（约翰逊宣布DFID-FCO合并） | 议会记录 | 2020-06-16 |
| 4 | HM Treasury, Spending Review 2020（ODA削减至0.5%） | 财政部 | 2020-11-25 |
| 5 | HC Division, July 13, 2021, 333-298（0.7%恢复条件投票） | 下院表决记录 | 2021-07-13 |
| 6 | Health is Global: A UK Government Strategy 2008-2013 | HM Government | 2008-09-30 |
| 7 | Global Britain in a Competitive Age: The Integrated Review of Security, Defence, Development and Foreign Policy | Cabinet Office | 2021-03-16 |
| 8 | Global Health Framework | DHSC/FCDO联合发布 | 2023-05 |
| 9 | International Development White Paper | HM Government | 2023-11 |

#### （二）国际组织与多边机制文件

| 序号 | 文件名称 | 发布机构 | 日期 |
|------|---------|---------|------|
| 1 | Multilateral Aid Review | DFID | 2011-03 |
| 2 | IFFIm inaugural bonds（新闻稿） | IFFIm | 2006-11-07 |
| 3 | About IFFIm: UK Commitments（更新至2024） | IFFIm | 2024 |
| 4 | CEPI founding documents | CEPI | 2017-01-19 |
| 5 | Carbis Bay Health Declaration | G7 | 2021-06-12 |
| 6 | 100 Days Mission Report | G7/Pandemic Preparedness Partnership | 2021-06-12 |
| 7 | UK Pledges and Contributions（全球基金第六至第八次增资，含绩效协议） | Global Fund | 2019-2025 |
| 8 | Pledges and Contributions（Gavi布鲁塞尔峰会） | Gavi | 2025-06 |
| 9 | First Pledging Conference, London | Gavi | 2011-06-13 |
| 10 | UK Support for COVAX | UK Government | 2021 |

#### （三）审计评估与独立报告

| 序号 | 文件名称 | 发布机构 | 日期 |
|------|---------|---------|------|
| 1 | The UK Aid Response to Global Health Threats | ICAI | 2018 |
| 2 | ICAI Report on Projected ODA Trajectory | ICAI | 2025 |
| 3 | FCDO Bilateral Programme Budgets, 2020-2021（各国/地区办公室预算数据） | FCDO | 2020-2021 |
| 4 | Statistics on International Development（历年版本） | UK Government | 2019-2024 |
| 5 | Statistics on International Development: Final UK Aid Spend 2024 | UK Government | 2024 |
| 6 | Brexit and International Development | House of Commons Library | 2021 |

#### （四）其他关键文件

| 序号 | 文件名称 | 来源 | 日期 |
|------|---------|------|------|
| 1 | R v Secretary of State for Foreign and Commonwealth Affairs, ex parte World Development Movement Ltd [1995] 1 WLR 386（佩尔高坝案判例） | 英国法院 | 1995 |
| 2 | Tackling Drug-Resistant Infections Globally: Final Report and Recommendations（奥尼尔AMR报告） | AMR Review | 2016 |
| 3 | Fleming Fund Phase 2 Announcement | GOV.UK | 2023-08 |
| 4 | Ross Fund Announcement | GOV.UK | 2016-01-25 |
| 5 | UNFPA Supplies Partnership（捐资数据，萨格辞职背景） | UNFPA | 2020 |
| 6 | YouGov November 2020 Poll（公众对外援态度） | YouGov | 2020-11 |
| 7 | Red Wall Voter Attitudes（防疫合作支持率） | Coalition for Global Prosperity | 2021 |
| 8 | Wellcome Trust Annual Report 2024-25 | Wellcome Trust | 2025 |

---

### 三、德国（功能-发展模式）

#### （一）政府战略与政策文件

| 序号 | 文件名称 | 发布机构 | 日期 |
|------|---------|---------|------|
| 1 | Globale Gesundheitspolitik gestalten — Gemeinsam handeln — Verantwortung wahrnehmen（2013年全球卫生战略） | 联邦政府 | 2013-07-10 |
| 2 | Strategy of the Federal Government on Global Health（2020年更新版） | 联邦政府 | 2020-10-07 |
| 3 | Marshallplan mit Afrika | BMZ | 2017-01-18 |
| 4 | BMZ Federal Budget 2026（批准拨款） | BMZ | 2026 |
| 5 | BMG Global Health Budget 2026 | BMG | 2026 |
| 6 | BMBF Announcement of BioNTech Funding（3.75亿欧元） | BMBF | 2020-09-15 |

#### （二）国际组织与多边机制文件

| 序号 | 文件名称 | 发布机构 | 日期 |
|------|---------|---------|------|
| 1 | Inauguration of WHO Hub for Pandemic and Epidemic Intelligence, Berlin（含谭德塞致辞） | WHO | 2021-09 |
| 2 | Contributors to WHO, Programme Budget Web Portal, 2022-2023 Biennium | WHO | 2023 |
| 3 | WHA75 Resolution on Assessed Contributions（评定会费改革决议） | WHO | 2022-05 |
| 4 | Global Fund Pledges and Contributions: Germany（历次增资数据） | Global Fund | 2025 |
| 5 | Debt2Health Factsheet（累计成果） | Global Fund | 2025 |
| 6 | Gavi German Pledges Data; AVMA Contribution Announcement | Gavi | 2024 |
| 7 | BMZ/BMG ACT-Accelerator Contribution Data (through G7 Presidency 2022) | BMZ/BMG | 2022 |
| 8 | WTO TRIPS Waiver Decision（仅限疫苗的折衷方案） | WTO | 2022-06 |

#### （三）实施机构与产业数据

| 序号 | 文件名称 | 发布机构 |
|------|---------|---------|
| 1 | GIZ Facts and Figures, End-2024（含卫生部门数据） | GIZ |
| 2 | GIZ Health Sector Portfolio Data 2022; BACKUP Health Programme; WHO Collaboration Centre Designation | GIZ |
| 3 | KfW Development Finance Annual Report 2020; Sehat Sahulat Programme, Pakistan | KfW |
| 4 | BPI/vfa Pharmaceutical Industry in Germany Data 2023 | BPI/vfa |
| 5 | BVMed Medical Technology Data 2023 | BVMed |
| 6 | German Health Alliance (GHA) "About Us"（2020年1月三机构合并） | GHA/BDI |
| 7 | BMZ Budget Trajectory: €13.8B (2022) → €10.06B (2026) | BMZ |

#### （四）领导人讲话

| 序号 | 文件名称 | 场合 | 日期 |
|------|---------|------|------|
| 1 | Merkel, Speech at the 68th World Health Assembly（首次国家元首级WHA发言） | WHA | 2015-05 |
| 2 | Merkel, G7 Elmau Summit（将AMR和NTD纳入G7议程） | G7 | 2015-06 |
| 3 | Merkel, G20 Hamburg Summit（创建首个G20全球卫生工作组） | G20 | 2017-07 |
| 4 | Merkel, Speech at the Special Session of the World Health Assembly | WHA特别会议 | 2021-11 |
| 5 | Spahn, Public Statements on TRIPS Waiver | 公开声明 | 2021 |
| 6 | Kümmel, Statement on WHO Sustainable Financing | WHO成员国工作组 | 2022 |

---

### 四、挪威（规范治理模式）

#### （一）政府战略与政策文件

| 序号 | 文件名称 | 发布机构 | 日期 |
|------|---------|---------|------|
| 1 | Meld. St. 11 (2011-2012): Global helse i utenriks- og utviklingspolitikken（外交与发展政策中的全球卫生白皮书） | 挪威外交部 | 2011-2012 |
| 2 | Innst. 300 S (2011-2012)（外交与国防委员会审议报告） | 挪威议会 | 2012 |
| 3 | Meld. St. 27 (2018-2019): Norges rolle og interesser i multilateralt samarbeid（挪威在多边合作中的角色与利益白皮书） | 挪威外交部 | 2019-06-14 |

#### （二）国际倡议与多边机制文件

| 序号 | 文件名称 | 发布机构 | 日期 |
|------|---------|---------|------|
| 1 | Oslo Ministerial Declaration（发表于*The Lancet* 369(9570):1373-1378） | 七国外长 | 2007-03-20 |
| 2 | UNGA Resolution A/RES/63/33: Global Health and Foreign Policy（首次UNGA全球卫生与外交政策决议） | 联合国大会 | 2008-11 |
| 3 | CEPI Founding Documents | CEPI | 2017-01-19 |
| 4 | Norway CEPI Pledges: NOK 1B (initial); $111M (CEPI 2.0); estimated total >$600M | CEPI/挪威政府 | 2017-2025 |
| 5 | Global Fund Pledges and Contributions: Norway（累计NOK 14.04B pledged） | Global Fund | 2025 |
| 6 | Gavi Norway Donor Profile（含直接捐资、IFFIm承诺$1.068B/25年、Pneumococcal AMC） | Gavi | 2025 |
| 7 | WHO Programme Budget Web Portal, Contributors Data 2020-2023 | WHO | 2023 |
| 8 | ACT-Accelerator Facilitation Council（挪威与南非共同主席，总捐资$598M） | ACT-A | 2020-2022 |
| 9 | Pandemic Fund Contribution +NOK 240M | World Bank | 2023 |

#### （三）国内制度与数据来源

| 序号 | 文件名称 | 发布机构 |
|------|---------|---------|
| 1 | Norad Norwegian Aid Statistics; OECD DAC Profiles（卫生援助渠道数据） | Norad/OECD |
| 2 | Norad Health ODA Statistics 2021（含COVID-19指定资金） | Norad |
| 3 | Norad "About Norad"（组织架构，约320人，无驻外机构） | Norad |
| 4 | Norad RBM Practical Guide（结果导向管理指南） | Norad |
| 5 | Itad/CMI RBM Evaluation（14个案例，83次访谈） | Itad/CMI |
| 6 | OECD DAC Earmarked Funding for Global Public Goods, Norway Country Data | OECD |
| 7 | NBIM Government Pension Fund Global（截至2025年底逾21.27万亿挪威克朗） | NBIM |
| 8 | Fremskrittspartiet Party Platform on Foreign Aid and Global Health（进步党政纲） | FrP |
| 9 | Norad Vaccine Donation Statistics（含700,000剂COVAX重新分配） | Norad |

#### （四）领导人讲话与外交活动

| 序号 | 文件名称 | 场合 | 日期 |
|------|---------|------|------|
| 1 | Støre JG, "Global Health and Foreign Policy"（发表于*Bulletin of the WHO*） | WHO | 2008 |
| 2 | PM Støre Meeting with WHO DG Tedros（讨论大流行病条约谈判） | 双边会晤 | 2023-09 |

---

## 共同数据来源

以下数据来源贯穿第六章和第七章全部案例分析：

| 序号 | 数据来源 | 说明 |
|------|---------|------|
| 1 | OECD DAC Creditor Reporting System (CRS) 数据库 | 2011-2023年度，卫生援助渠道分类统计（双边、联合国核心、联合国指定、多边开发银行、新型多边机构），为全部渠道占比分析的基础数据 |
| 2 | IHME Financing Global Health 系列报告 | 全球卫生援助总额与渠道结构的补充数据 |
| 3 | WHO Programme Budget Web Portal（出资方数据） | 各国对WHO出资的双年度明细 |
| 4 | Global Fund Pledges and Contributions Database | 各国历次增资认捐与实际拨付数据 |
| 5 | Gavi Pledges and Contributions Database | 各国直接捐资、IFFIm与COVAX AMC捐资数据 |
