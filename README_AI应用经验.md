# AI 应用经验 · README

> **摘要**：按百度「AI 审计专家」简历叙事顺序整理的 AI 实践：LedgerLens → 德勤数字化精英挑战赛（Sentinel / Arbiter / 对账工具 / AI 复核方法包 / 千帆工单复盘）→ 联合国 ESCAP 数据治理 → 致同 / 国信证券实习中的 AI 工具实操 → 数学建模全国一等奖 → 技能栈。现有证据覆盖 L0–L4 五个层级，L5 做研究暂空白；统一做法是先定验收标准，再让 AI 执行，人工复核留痕。
>
> 🐙 更多详细内容（看板、Demo、源码）以及其他作品见我的 GitHub 目录页：**[kaito-ayano.github.io](https://kaito-ayano.github.io/)**

**能力层级**：L0 用 AI（致同 / 国信）｜ L1 搭应用（Prompt 工程 / Agent 工作流 / 千帆 AppBuilder）｜ L2 定架构（LedgerLens / Sentinel / RAG 条款检索）｜ L3 做治理（Arbiter / AI 复核方法包 / 千帆工单复盘）｜ L4 做算法（全国大学生数学建模一等奖）｜ L5 做研究（暂空白）

---

## 🧮 01 · LedgerLens 内审 Skill 库（L2 定架构 / L1 搭应用）

**概要**：开支审核自动化原型，已上线百度千帆 AppBuilder v7 并上架「模板案例」；把报销制度拆成 23 条可执行条款，确定性规则引擎先判超标与异常，条款检索附制度原文。

**AI 能力**：沉淀三类可复用 Skill——自动执审 / 供应商红线预检 / 审核报告生成；每条意见注明条款编号；模型只做信息提取与意见起草，四条红线强制转人工，结论由人签批、全程留痕。

**人工复核与实测**：60 张合成单据：问题检出 30/30、误报 0/30、红线 4/4、条款检索命中率 100%，规则层约 0.12ms/张；平台先后使用 ERNIE-4.5-Turbo 与 DeepSeek-V4.1-Flash；MIT 开源、Zenodo 归档（DOI）；路线图接 PaddleOCR 票据抽取与爱企查接口。

**链接**：[千帆 AppBuilder 在线应用](https://appbuilder.baidu.com/s/f340ij5s) ｜ [GitHub 仓库](https://github.com/Kaito-Ayano/LedgerLens) ｜ [Zenodo DOI](https://doi.org/10.5281/zenodo.25231432) ｜ [原型验证报告](https://github.com/Kaito-Ayano/LedgerLens/tree/main/docs)

---

## 🛡️ 02 · 德勤 · Sentinel 审计 Demo（L2 定架构）

**概要**：德勤数字化精英挑战赛的电商刷单审计 Demo：5 条可调阈值审计规则做异常检测与风险识别（夜间集中下单、多账号共用收货地址等）。

**AI 能力**：关系图谱把 1,571 个账号串成 8 个刷单团伙并全部识别；14,891 笔合成订单实测，172 个高风险账号仅 1 个误报；规则阈值可调，合成数据可复现。

**人工复核**：高风险账号逐条人工复核（确认 / 排除 / 待定），复核记录可导出留痕；AI 只做初筛与关系发现，结论由人确认。

**链接**：[Sentinel Demo](https://kaito-ayano.github.io/Sentinel/) ｜ [GitHub 仓库](https://github.com/Kaito-Ayano/Sentinel) ｜ [90 秒演示视频](https://kaito-ayano.github.io/Sentinel/media/demo-90s.mp4)

---

## 🛡️ 03 · 德勤 · Arbiter AI 治理工作台（L3 做治理）

**概要**：甲方视角的 AI 治理合规体检，回答「用 AI 做财务分析时数据怎么管、结论怎么核对、出错怎么兜底」，对应挑战赛的数据治理、可解释性与质量控制方案。

**AI 能力**：风险画像 → 成熟度雷达 → 人工裁决 → 90 天治理路线图；输出风险清单、整改排序与整改计划，每条建议注明监管依据（SR 11-7 / BCBS 239 / EU AI Act）。

**人工复核**：风险裁决与整改优先级由人确认；AI 输出的是体检结果和路线建议，不替代最终决策。

**链接**：[Arbiter Demo](https://kaito-ayano.github.io/Arbiter/) ｜ [GitHub 仓库](https://github.com/Kaito-Ayano/Arbiter)

---

## ✅ 04 · 德勤 · AI 复核方法包与千帆工单复盘（L3 做治理）

**概要**：把「AI 给答案、谁来签字」沉淀为可复用的审计工作流，并用真实故障工单检验证据边界。

**AI 能力**：29 条证据编号、7 类角色权限、交接协议，无证据编号的结论只能停在待核；另以 22 席模拟同行评审对参赛论文做赛前自查，合并 7 条 P0 并逐条处置。

**真实工单复盘**：百度智能云千帆 Edge 白屏工单——同账号 Chrome 正常、Edge 白屏，用同账号跨浏览器、无痕窗口、另一网络出口四重对照，并结合响应头与恢复动作把范围收敛到 Edge 本地缓存坏副本；只清「缓存的图像和文件」即恢复、复测通过，工单闭环。口径为用户侧报障与证据定界，不是平台根因修复。

**链接**：[AI 复核与证据留痕在线展示](https://kaito-ayano.github.io/ai-review-evidence-kit/) ｜ [GitHub 仓库](https://github.com/Kaito-Ayano/ai-review-evidence-kit)

---

## ✅ 05 · 德勤 · 银行流水 × 账面逐笔勾稽工具（recon，规则自动化）

**概要**：放在德勤项目内的配套工具，AI Agent 协作生成并加固纯 Python 标准库程序；规则自动化，不涉模型，不计入 AI 层级。

**规则能力**：先按参考号精确配对，未命中再按「金额 + 对方户名 + 方向 + 日期（±3 天）」做 1:1 模糊匹配；输出金额不符、日期错位、重复记账、单边漏记四类差异台账与银行余额调节表。

**人工复核**：需求与验收标准由本人制定，预埋已知差异做 ground truth 回归；57 笔合成流水实测，调节后校验差异 0.00，每条记录带「人工复核」列。

**链接**：[结果报告](https://kaito-ayano.github.io/datasets/recon-tool/recon_report.html) ｜ [源码 recon.py](https://kaito-ayano.github.io/datasets/recon-tool/recon.py) ｜ [调节表 CSV](https://kaito-ayano.github.io/datasets/recon-tool/output/reconciliation.csv)

---

## 🗄️ 06 · 联合国 ESCAP · 多准则财务数据库与可视化（数据治理底座）

**概要**：联合国 ESCAP 经济事务实习生（研究与政策支持）期间的多准则财务数据库与可视化数据看板，个人交付；数据治理底座，不计入 AI 层级。

**数据能力**：抽取多地区企业年报的 IFRS 报表项目，建字段映射与术语表，处理多准则、多语言术语错位；手算基准 + 公式复算，差异逐条回原文判断，口径差异保留原口径；关键数字用 Wind、Choice 双源核验。

**成果**：11 个财年、四版同构 Excel（中/英 IFRS、俄文 МСФО、俄文 РСБУ；17 张表、28+19 项指标）；中英俄三语看板（6 页签 33 张图表）。

**链接**：[交互式看板](https://kaito-ayano.github.io/datasets/huawei/02_Dashboard/Huawei_2015-2025_Dashboard.html) ｜ [中文 IFRS 工作簿](https://kaito-ayano.github.io/datasets/huawei/01_Excel/01_CN_IFRS_Huawei_Annual_Reports_2015-2025.xlsx) ｜ [项目说明](https://kaito-ayano.github.io/datasets/huawei/03_Documentation/Huawei_Coursework_Trilingual_Note.docx)

---

## 💼 07 · 致同 / 国信证券 · 实习中的 AI 工具实操（L0 用 AI）

**概要**：审计与证券研究实习中的 L0「用 AI」实践：生成式 AI 只做辅助，交付前逐条对照原文与口径人工核对。

**致同（2024.01–2024.03，审计实习生）**：以生成式 AI 辅助英文审计底稿中英翻译与措辞润色，逐条对照原文人工核对后交付；参与两家国资矿业公司年报审计、某科技公司研发费用专项审计现场支持，抽检 120 份销售合同并核对银行流水，识别 2 笔万元级确认偏差。

**国信证券（2026.03–2026.06，分析师助理）**：用 Choice 核对财务数据口径，AI 辅助公告与财报信息提取并逐条人工核对；参与沪电股份、东山精密、生益科技毛利差异归因、PE/PB 估值测算与敏感性分析及内控核查。

---

## 🏆 08 · 全国大学生数学建模竞赛 · 全国一等奖（L4 做算法）

**概要**：独立完成论文，方法为整数规划 + NSGA-II。

**AI 能力**：否决 AI 推荐值并回源重算，保留人对最终结果的判断；这是现有证据中唯一达到 L4 做算法层的记录（优化与计算智能，不是机器学习）。

**成果**：182 页论文 + 96 个脚本的复现包；人工否决 AI 推荐值的复核记录收录在 [AI 复核与证据留痕案例集](https://kaito-ayano.github.io/ai-review-evidence-kit/) 中。

---

## 🧰 09 · AI 工程与数据技能栈（L1 / L2）

**RAG 制度条款检索（L2）**：条款参数化入库、确定性检索内核、原文引用切片、断言自检；已在 LedgerLens 上线使用。

**Prompt 工程 / Agent 工作流编排 / AI Coding（L1）**：需求拆解、方案评审、代码生成与加固、ground truth 回归；已落到 LedgerLens、Sentinel、Arbiter 等上线应用。

**平台与模型**：百度千帆 AppBuilder（应用搭建、知识库、模板案例上架）；ERNIE-4.5-Turbo、DeepSeek-V4.1-Flash。

**数据与语言**：Excel（数据透视表、常用函数、财务预测模型）、Choice、Tableau、Power BI、ECharts、Python、SQL（AI 辅助编程并人工复核）；英语托业 875/990；日语、西班牙语、俄语 B 类学科竞赛笔译一等奖。

---

## 🧭 关于方法

现有证据覆盖 L0–L4 五个层级，L5 做研究暂空白。

**L0 用 AI → L1 搭应用 → L2 定架构 → L3 做治理 → L4 做算法**

不变的是验收环节：每个项目在 AI 动手之前先确定验收标准（口径锁定、ground truth 回归、复核留痕、人工测算），AI 的输出必须通过这些标准，才会进入交付物。下一步重点补工程实现与评测口径：把 trace 回放、token / 时延 / 成本、误报与漏报口径写实。

## ℹ️ 数据说明

华为与 miHoYo 的数据来自公开年报；LedgerLens、Sentinel、Arbiter、recon、LightFit 为合成数据或个人原创作品；不含实习单位内部信息、商业秘密或个人敏感信息。