<div align="center">

# 从 SEO 到 GEO：AI 时代的搜索优化实战手册

**一本基于真实实验数据的搜索优化实战小书**

[![在线阅读](https://img.shields.io/badge/在线阅读-GitHub_Pages-blueviolet?logo=gitbook&logoColor=white)](https://jinghao-leon.github.io/geo-book/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![mdBook](https://img.shields.io/badge/构建-mdBook-181825?logo=rust)](book.toml)
[![原始数据](https://img.shields.io/badge/原始数据-geo--research--cn-orange?logo=github)](https://github.com/JingHao-Leon/geo-research-cn)

</div>

![本书封面](images/cover.png)

这不是又一本翻译国外概念文章的书。2026 年 8 月 5 日，我们用真实浏览器对**豆包、DeepSeek、腾讯元宝、通义千问、文心一言、Kimi** 六大国产 AI 引擎做了 12 题 × 6 引擎逐字实测（72 次回答全文采集）+ 97 次多次采样，在此基础上写成的实战总结。

全书约 6 万字，覆盖搜索优化的完整演进线：**SEO → LSO → VSO → AEO → GEO**，每个概念配生活化比喻，每个论点配真实案例。

## 快速开始

**在线阅读（推荐）**：[jinghao-leon.github.io/geo-book](https://jinghao-leon.github.io/geo-book/)，支持全文搜索与暗色主题。

**本地运行**——本仓库本身就是 mdBook 源码（`src = "."`）：

```bash
# 安装 mdBook（任选其一）
cargo install mdbook        # 或 brew install mdbook

git clone https://github.com/JingHao-Leon/geo-book.git
cd geo-book
mdbook serve --open         # 自动打开 http://localhost:3000
```

## 目录

| 章节 | 内容 | 一句话看点 |
|---|---|---|
| [前言](00-preface.md) | 为什么写这本书、术语表、阅读地图 | 83% 的用户已经在用 AI 做消费功课 |
| [第1章 SEO](01-seo.md) | 网页搜索时代的优化 | 排名是租的铺位，内容是买的房产 |
| [第2章 LSO](02-lso.md) | 本地搜索优化（地图/点评/本地生活） | 在数字商圈里挂对招牌 |
| [第3章 VSO](03-vso.md) | 视频与语音搜索优化 | 豆包 9/12 题引用抖音视频——VSO 是 GEO 的前传 |
| [第4章 AEO](04-aeo.md) | 答案引擎优化 | 从"上架"到"被店员直接递到顾客手里" |
| [第5章 GEO 登场](05-geo-intro.md) | 生成式引擎优化是什么 | SEO 抢货架，GEO 影响导购员的推荐话术 |
| [第6章 实测](06-engines-experiment.md) | 六大引擎引用行为实测 | 全书数据核心：文心 12/12 vs Kimi 3/12 |
| [第7章 信源地图](07-source-map.md) | 内容铺在哪里才会被 AI 看见 | "知乎修正"：实测推翻了推断 |
| [第8章 实战·广告电商](08-ecommerce.md) | 症状型/对比型/信任型问题拆解 | 谁铺内容，谁上榜 |
| [第9章 实战·教育](09-education.md) | 智商税句式与 AI 原生场景 | B 端是全行业最干净的蓝海 |
| [第10章 方法论](10-methodology.md) | GEO 工作流五步走与工具 | 高频抓取触发 DeepSeek 风控的教训 |
| [第11章 未来](11-future.md) | 从 GEO 到 Agent 时代 | 唯一不变的是"成为值得被引用的答案" |

## 数据基础

- 12 个真实业务问题（广告电商 6 + 教育 6），逐字提问、独立新对话
- 六引擎单次实测（12 题 × 6 = 72 次回答全文采集）+ 多次采样 97 次（元宝 54 / DeepSeek 32 / 豆包 11）
- 原始数据与研究过程见配套仓库 [geo-research-cn](https://github.com/JingHao-Leon/geo-research-cn) 与在线报告 [jinghao-leon.github.io/geo-research-cn](https://jinghao-leon.github.io/geo-research-cn/)

## 局限与数据边界

> [!NOTE]
> 本书坦诚标注每条结论的证据强度，请按"方向性结论"而非"统计铁律"使用。

- **单账号采样**：AI 回答具有随机性，引用行为结论应视为方向性参考
- **多次采样未全部完成**：DeepSeek 连续提问约 30 次后触发平台风控，采样中止；千问与文心的多次采样未做，豆包仅覆盖 3 题（11 次）
- **数据采集于 2026-08-05 单日**：各引擎的检索与引用行为会随时间变化
- **行业覆盖有限**：12 题集中在广告电商与教育两个行业，其他行业需自行验证
- **第 11 章为趋势推演**：非实测结论，章内已明确标注

## 阅读说明

- 第 1–4 章是演进史，通用知识为主；第 5 章起进入 GEO 正题，全部基于实测
- 所有实验数据均可回溯到原始记录
- 赶时间的读者：前言 → 第 5 章 → 第 6 章 → 你所在行业的实战章 → 第 10 章

## License

本书内容以 [MIT License](LICENSE) 发布。

---

<sub>成书日期：2026-08-05 ｜ 数据实测日期：2026-08-05 ｜ 作者：JingHao-Leon（与 AI 协作完成）</sub>
