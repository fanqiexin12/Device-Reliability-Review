# Device Reliability 知识体系 — 7nm/5nm FinFET CMOS Logic

> 基于 48 篇 IEEE/IRPS/IEDM 论文的系统性梳理 | 面向消费类手机芯片 | 芯片可靠性工程师知识分享材料

---

## 项目概述

本项目系统性地梳理了 CMOS Logic 器件可靠性的两大核心主题——**BTI（偏压温度不稳定性）**与 **HCI（热载流子注入）**，涵盖从经典基础理论（1977—）到先进 FinFET 节点（7nm/5nm）的最新研究进展。

### 技术范围

| 维度 | 范围 |
|------|------|
| 技术节点 | 平面 CMOS → 14nm/10nm/7nm/5nm FinFET |
| 器件类型 | CMOS Logic（手机 SoC） |
| 可靠性机制 | BTI (NBTI / PBTI)、HCI (LEM / 能量驱动 / 三区模型)、自热效应 (SHE) |
| 分析层次 | 器件物理 → 电路老化 → 产品级鉴定 |
| 目标受众 | 可靠性团队（内部）、Product / Quality / FA 团队 |

---

## 文件结构

```
REPaperLearning/
├── README.md                          # 项目说明
├── paper/                             # 48篇原始论文 (PDF)，分5个批次
│   ├── batch1_bti/                    #   10篇 BTI 论文
│   ├── batch2_hci/                    #   10篇 HCI 论文
│   ├── batch3_she/                    #    8篇 Self-Heating 论文
│   ├── batch4_finfet/                 #   10篇 FinFET 论文
│   └── batch5_circuit_product/        #   11篇 电路/产品鉴定论文
└── summaries/                         # 论文分析总结 (全部中文)
    ├── knowledge_graph.md             #   知识图谱 (342行)
    ├── presentation_outline.md        #   汇报模板与大纲 (604行)
    ├── batch1_bti.md                  #   BTI 综合分析 (802行)
    ├── batch2_hci.md                  #   HCI 综合分析 (753行)
    ├── batch3_she.md                  #   自热效应 综合分析 (599行)
    ├── batch4_finfet.md               #   FinFET 综合分析 (715行)
    ├── batch5_circuit_product.md      #   电路/产品鉴定 综合分析 (573行)
    └── txt/                           #   PDF 文本提取文件
```

**核心交付文件**（`summaries/` 目录）：

### 1. [知识图谱](summaries/knowledge_graph.md) (`knowledge_graph.md`)
七个章节的知识网络：
- 核心概念网络（ASCII 结构图）
- BTI 知识演化（1977→2022，R-D vs Trap 范式之辩）
- HCI 知识演化（LEM→能量驱动→三区统一模型）
- 自热效应知识（严重程度层级、SHE×HCI 耦合）
- 工艺节点交叉对照（平面→FinFET→7nm/5nm）
- 论文交叉引用矩阵（综述推荐、学术流派、受众优先级）
- 汇报用概念图谱

### 2. [汇报模板与大纲](summaries/presentation_outline.md) (`presentation_outline.md`)
8 个模块，约 120 分钟完整汇报设计：
| 模块 | 主题 | 时长 |
|------|------|------|
| 一 | 器件可靠性总览（概念、风险地图） | 15 min |
| 二 | BTI 深入（机理、模型、NBTI vs PBTI、恢复） | 25 min |
| 三 | HCI 深入（LEM→能量驱动、三区模型） | 20 min |
| 四 | 自热效应 × HCI（FinFET 特有风险） | 15 min |
| 五 | HCI + BTI 叠加效应 | 10 min |
| 六 | 加速模型与寿命预测 | 15 min |
| 七 | 产品级可靠性实践（三星/台积电鉴定模板） | 15 min |
| 八 | 总结与行动建议 | 5 min |
| 附录 | 受众差异化指南 + 48 篇论文索引 | — |

### 3. 批次分析文件
每篇论文均按统一结构分析：元数据 → 核心论点 → 关键模型/机制 → 实验发现 → 结论 → 论文间关联 → FinFET/7nm/5nm 相关性 → 最适合解释什么概念。

---

## 使用指南

### 按目标受众阅读

| 受众 | 推荐路径 |
|------|---------|
| **可靠性团队成员** | knowledge_graph → batch1-4 → presentation_outline |
| **Product 团队** | presentation_outline 模块一/六/七 → knowledge_graph 第七节 |
| **Quality 团队** | presentation_outline 模块七 → batch5 → knowledge_graph 第六节 |
| **FA 团队** | batch3（自热诊断）→ batch5（Vmin 恢复诊断）→ knowledge_graph 第四节 |
| **新入职工程师** | presentation_outline 模块一至三 → knowledge_graph 第一节 |

### 按主题深度阅读

- **理解 BTI 全貌**：`batch1_bti.md` → `knowledge_graph.md` 第二节
- **理解 HCI 全貌**：`batch2_hci.md` → `knowledge_graph.md` 第三节
- **评估自热风险**：`batch3_she.md` → `knowledge_graph.md` 第四节
- **FinFET 可靠性对比**：`batch4_finfet.md` → `knowledge_graph.md` 第五节
- **产品鉴定方法**：`batch5_circuit_product.md` → `presentation_outline.md` 模块七

---

## 关键技术术语

| 缩写 | 全称 | 中文 |
|------|------|------|
| BTI | Bias Temperature Instability | 偏压温度不稳定性 |
| NBTI | Negative BTI | 负偏压温度不稳定性 (pMOS) |
| PBTI | Positive BTI | 正偏压温度不稳定性 (nMOS) |
| HCI | Hot Carrier Injection | 热载流子注入 |
| SHE | Self-Heating Effect | 自热效应 |
| LEM | Lucky Electron Model | 幸运电子模型 |
| EES | Electron-Electron Scattering | 电子-电子散射 |
| MVE | Multiple Vibrational Excitation | 多振动激发 |
| R-D | Reaction-Diffusion Model | 反应-扩散模型 |
| NMP | Non-radiative Multi-Phonon | 非辐射多声子模型 |
| HTOL | High Temperature Operating Life | 高温工作寿命 |
| VAF | Voltage Acceleration Factor | 电压加速因子 |
| LDA | Layout-Dependent Aging | 版图依赖老化 |
| DiR | Design-in-Reliability | 可靠性设计 |

---

## 论文覆盖

| 批次 | 主题 | 论文数 | 时间跨度 | 代表论文 |
|------|------|--------|---------|---------|
| Batch 1 | BTI | 10 | 1977–2022 | Jeppson 1977, Stathis 2006, Grasser 2011, Mahapatra 2020, Zhang 2022 |
| Batch 2 | HCI | 10 | 1983–2020 | Hu 1985, Tam 1984, Rauch 2005, Guérin 2007, Mahapatra 2020 |
| Batch 3 | Self-Heating | 8 | 2016–2019 | Jiang 2016, Prasad 2017, Arabi 2018, Alam 2019 |
| Batch 4 | FinFET | 10 | 2008–2020 | Groeseneken 2008, Ramey 2013, Intel 10nm 2018, TSMC 7nm 2018 |
| Batch 5 | 电路/产品 | 11 | 1984–2019 | Tam 1984, Pae 2015, Huang 2017, TSMC BTI 2016 |

---

## 免责声明

本仓库包含的论文 PDF 仅供个人学习研究使用，版权归原出版方（IEEE、IRPS、IEDM 等）所有。如需公开使用，请联系版权方获取授权。
