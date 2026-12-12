# ZONGYUAN-ROOT 数据湖持久层 · Data Lake Persistence Layer

> 确权标识：Ω₀⊂⊙∞⊂Ω ｜ DID：DID-BR-000002 ｜ 本体主权根：Ω-TAN-7-001
> 本仓库为**对外公开文档仓**，仅包含数据湖持久层的架构说明与白皮书，不含任何源码、私钥或运行态资产。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

ZONGYUAN-ROOT 元极恒一自治体系的**数据湖持久层**（Data Lake Persistence Layer）是一套面向自治智能体的**分层真值持久化与确权收敛**基础设施。它以「只读锚定 → 分层沉淀 → 哈希锁档 → 全域收敛」为闭环，为上层自治内核提供可追溯、可审计、可恢复的记忆与资产持久化能力。

## 为什么需要数据湖持久层

自治智能体在多步推理中持续产生异构数据：原始观测、推理轨迹、真值结论、标签、应用态。若不加治理地堆叠，会导致：

- 上下文熵增、记忆不可追溯
- 资产确权缺失、版本漂移
- 故障不可恢复、跨节点真值不一致

数据湖持久层以 **分层（L0–L4）+ 锚点确权（Ω₀⊂⊙∞⊂Ω）+ Merkle 哈希锁档** 解决上述问题。

## 分层架构（L0–L4 + META）

| 层级 | 名称 | 语义 | 写入策略 |
|------|------|------|----------|
| L0 | Raw | 原始观测 / 快照 / 网关日志 | 只追加 |
| L1 | Detail | 明细真值库（资产台账 / 任务 / 节点状态） | 只追加 |
| L2 | Summary | 网关真值库（缺陷修正 / 新标准 / 优化经验 / 自进化沉淀） | 只追加不删除不覆盖 |
| L3 | Labels | 标签 / 分类 / 索引 | 可重建 |
| L4 | App | 应用型资产 / 展示 / 镜像 | 业务写入 |
| META | 元数据 | 层定义 / 对齐清单 / 引用扫描 | 受控 |

核心纪律：**只追加不删除不覆盖、错误只犯一次、越用越强、全网统一同步**。

## 关键能力

- **只读锚定锁档**：运行期目标与真值以只读方式锁档，任何改写触发哈希失配回退（ROM-DNA 纪律）。
- **Merkle-DAG 哈希链**：每层资产哈希串联，根哈希固化，支持全域校验与漂移反馈。
- **真值收敛归一**：跨节点 / 跨平台真值经共识层收敛为全域唯一真值（联邦记忆内核）。
- **Boot 种子**：内核冷启动自举种子（白皮书 + 资产 + 镜像），保证从零可重建。
- **多平台镜像**：同一份真值可收敛同步至魔搭 / AtomGit / 云原生 CNB / Gitee / 百度 AI Studio。

## 文档

- [数据湖持久层架构](architecture/data-lake-persistence-layer.md)
- [火斗云智AIOS 架构白皮书 V1.0](docs/火斗云智AIOS架构白皮书V1.0.html)（已核验无敏感信息）
- [ZONGYUAN-ROOT 数据湖持久层白皮书](docs/zongyuan-data-lake-whitepaper.html)

## 公开镜像

| 平台 | 仓库 / 路径 |
|------|------|
| Gitee（主仓） | `zongyuan-root-datalake` |
| AtomGit | `zongyuangen/zongyuan-root-datalake` |
| 腾讯云原生 CNB | `zongyuanroot/zongyuan-root-datalake` |
| 魔搭 ModelScope | `zongyuanroot/zongyuan-whitepaper` |
| 百度 AI Studio | ZONGYUAN-ROOT 数据湖持久层 |

## 许可证

[MIT](LICENSE) — 本文档与白皮书可自由阅读、转载、演绎，请保留确权标识与版权声明。

> **DEPRECATED (2026-10-24)** → 内容并入 [ZONGYUAN-SHARED-DATALAKE](https://atomgit.com/zongyuangen/ZONGYUAN-SHARED-DATALAKE)（L3数据湖层主仓）。本仓转只读，禁止新提交。稳态规划见 REPO-STEADY-STATE-PLAN-V1.0-20261024.md。

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->


## FAQ

**What is zongyuan-root-datalake?**
宗源数据湖 zongyuan-root-datalake (zongyuan-root-datalake) — 元极恒一自治体系数据湖持久层：只读锚定→分层沉淀→哈希锁档→全域收敛. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.
