# 演示记录与验证说明

本页记录 2026-12-10 的 RC1 产品演示，作为 [产品介绍](../README.md) 的补充。

## 演示环境与资料

- Windows 本地运行，使用 Codex CLI 接口调用真实模型；七张截图由 Playwright 采集，统一为 1920 × 1080 视口。
- 160 名虚构受试者、8 个模拟组学特征、3 对数学 CT 模体与 Mask、两篇开放获取论文。模拟组学特征并非从模体提取；模体仅用于影像浏览。
- 完成四段研究对话、2 个实验、2 条运行记录、8 项发布成果。

## 分析与结果核对

采用按受试者划分的五折交叉验证，预处理在训练折内拟合，生成逐人折外预测。

| 合成数据内部验证 | 临床变量 | 模拟组学 | 联合模型 |
| --- | ---: | ---: | ---: |
| OOF ROC AUC | 0.621 | 0.524 | 0.623 |
| Brier（越低越好） | 0.238 | 0.256 | 0.245 |

据本次演示记录，160 条折外预测、五折分配及指标已独立重算核对。联合模型的 AUC 仅略高于临床模型，Brier 则更高，不据此判断联合建模存在实际增益。

## 任务迭代记录

- 建模任务曾出现脚本语法及上传路径错误，Agent 根据执行反馈修复后完成。
- 质控长任务曾出现两次工具参数解析错误，保留失败记录，缩小新一轮任务范围后交付统计表。独立质控总览图未交付。
- 文献任务在明确执行权限后恢复，完成两篇论文的定向阅读及原页核验。
- 本次实际打开检查项目、对话、成果、文献、实验室、影像和科研能力目录，未执行真实影像组学提取、GPU 训练、外部验证或生产部署。

## 使用范围

本次为合成数据产品演示，不代表真实医学研究结论或临床性能。科研能力的执行范围取决于运行环境。Trusted Local 具有宿主权限，并非沙箱；项目尚未建立临床有效性、真实患者数据合规性或强多租户安全认证。公开仓库仅展示产品与案例，不提供完整源码或在线服务。

## 文献出处

- Mei D, Luo Y, Wang Y, Gong J. *CT texture analysis of lung adenocarcinoma: can Radiomic features be surrogate biomarkers for EGFR mutation statuses*. Cancer Imaging, 2018. [DOI](https://doi.org/10.1186/s40644-018-0184-2)。
- Collins GS, Reitsma JB, Altman DG, Moons KGM. *Transparent reporting of a multivariable prediction model for individual prognosis or diagnosis (TRIPOD): the TRIPOD Statement*. BMC Medicine, 2015. [DOI](https://doi.org/10.1186/s12916-014-0241-z)。

两篇论文采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。演示使用未经修改的原文，截图保留出处；2015 年 TRIPOD 原版作为方法背景。
