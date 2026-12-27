---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

{% raw %}
> 从 65 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [GPU JSON 解析算法 JSON Huang 与 SIMD 对比](#item-tech-news-1) ⭐️ 7.0/10
2. [英伟达 AI 芯片占全球 EUV 产能 6–9%，2023 年为 1%](#item-tech-news-2) ⭐️ 7.0/10
3. [Asahi Linux 发布进度报告 7.4，深入 Apple Silicon 驱动逆向工程](#item-tech-news-3) ⭐️ 7.0/10
4. [威利森转发罗纳彻代理工程随笔](#item-tech-news-4) ⭐️ 7.0/10

**时尚与设计**
1. [Dezeen 2026 年中国建筑十佳盘点](#item-fashion-news-1) ⭐️ 6.0/10
2. [基科·科斯塔迪诺夫暂停与亚瑟士十年鞋履合作](#item-fashion-news-2) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [GPU JSON 解析算法 JSON Huang 与 SIMD 对比](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

开发者 matthewmatthew 发布了在 GPU 上并行解析 JSON 的算法“JSON Huang”，并配套开源项目 pleasant，旨在展示基于前缀和（prefix sum）与状态机的并行解析思路。作者正在本地优化，希望在原始吞吐量和能效比上超越 CPU SIMD 解析器 simdjson，但尚未公布针对 simdjson 的基准测试。社区指出，小文档的数据传输开销可能抵消 GPU 收益，目前缺乏包含数据传输的完整测量，实际优势相对 CPU SIMD 解析器仍未证实。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** JSON 通常在 CPU 上使用 SIMD 指令集解析，simdjson 是该领域的常见基准。GPU 并行解析需要将 JSON 的结构化扫描拆分为可并行执行的操作，例如前缀和与状态机转移，以在大量线程上同时处理输入。

**「影响」** 对已将 JSON 数据保留在 GPU 显存中的大批量分析工作负载，在设备端完成解析可能避免把数据拷回 CPU 的开销；但作者尚未公布包含数据传输的完整基准，适用文档大小与批量阈值尚未确定，小文档场景下收益不明显。

**「社区讨论」** 作者 matthewmatthew 称该系列旨在分享算法并展示 pleasant，正在用 graph.profile\(\) 优化并计划对标 simdjson；ashvardanian 指出 StringZilla v6 候选版已提供 NVIDIA、AMD、Apple 的 CPU SIMD 与 GPU 后端，并用于 UStore 数据库将 JSON 暂存为 GPU 显存数据。resarytrew 等人则认为小文档的传输开销会吞噬收益，只有大文件或批量且结果留在 GPU 时才更有意思，目前缺乏计入传输的测量。

**标签**: `#GPU`, `#JSON parsing`, `#parallel computing`, `#performance`, `#systems`

---

<a id="item-tech-news-2"></a>
### [英伟达 AI 芯片占全球 EUV 产能 6–9%，2023 年为 1%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

根据 epoch.ai 的数据分析，英伟达 AI 芯片目前占全球极紫外光刻（EUV）产能的 6–9%，而 2023 年这一比例为 1%。这一变化反映出先进芯片制造产能向 AI 硬件高度集中，但该数字来自单一机构的估算分析，并非英伟达或光刻设备厂商的官方出货数据。该分析未披露具体光刻机型号、制程节点或产能计算方法等细节。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外光刻）是用于大规模生产高精度处理器的光刻工艺，目前全球相关设备主要由荷兰公司 ASML 提供。ASML 于 2023 年向英特尔交付了下一代高数值孔径（High-NA）EUV 光刻机，号称可印制 2 纳米芯片，这表明先进制程对 EUV 产能的依赖持续加深。

**「影响」** 英伟达 AI 芯片产出现在与全球 EUV 产能中更大比例（6–9%）直接挂钩，因此光刻产能受限或 ASML 设备交付中断，对英伟达 AI 芯片供应的影响将比 2023 年更大。

**「社区讨论」** 评论者 waynecochran 指出，EUV 光刻目前似乎仅由一家荷兰公司（ASML）掌握，这构成单点脆弱性；另一位评论者 01100011 则设想未来若硅成本趋近于零，计算瓶颈将转向能耗与散热，暗芯片可能成为常态。这些均为个人推测，并非 epoch.ai 分析的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.thegatewaypundit.com/2026/12/nvidias-ai-chips-are-made-most-complex-machine/">Incredible Technology: Nvidia ’s AI Chips Are Made By...</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#EUV lithography`, `#semiconductor supply chain`, `#chip manufacturing`

---

<a id="item-tech-news-3"></a>
### [Asahi Linux 发布进度报告 7.4，深入 Apple Silicon 驱动逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 发布进度报告 7.4，面向在 Apple Silicon Mac 上运行 Linux 的开发者与用户，详细记录了触控板 Taptic Engine 行为和音频采样率处理的逆向工程及驱动开发工作。这是该项目持续的渐进式文档更新，而非已发布的稳定版本或新硬件支持声明。报告未提供具体功能的稳定版发布时间表或独立测试的性能数据。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是社区驱动项目，旨在将 Linux 移植到 Apple Silicon Mac，由于苹果未公开相关硬件规格，驱动开发依赖逆向工程。进度报告是该项目定期发布的技术文档，用于记录已完成和进行中的驱动工作。

**「影响」** 部分用户在评论中表示，因触控 ID（Touch ID）尚未支持而推迟安装 Asahi Linux，说明特定硬件功能的缺失仍直接影响该系统的采纳决策。

**「社区讨论」** 社区讨论中，kamranjon 称赞报告对触控板 Taptic Engine 的拆解超越了此前见过的资料；semicond 则认为 Asahi 的沟通与文档质量比代码本身更值得其他开源项目借鉴。这些均为评论者个人观点，而非独立验证的技术结论。

**标签**: `#asahi-linux`, `#apple-silicon`, `#reverse-engineering`, `#linux`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [威利森转发罗纳彻代理工程随笔](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

西蒙·威利森在其博客上转发了阿明·罗纳彻的年末随笔《Endings and Beginnings》，回顾代理工程的现状与未来方向。罗纳彻表示，许多有经验的工程师正在退出这一领域，而他们的声音对指导 Python、Rust、JavaScript 等开源社区应对大语言模型影响至关重要。他呼吁这些人重新参与讨论，以应对开源软件面临的道德挑战和劳动力重新配置。这是一篇评论性链接帖子，而非已发布的产品或功能。

rss · Simon Willison · 12月27日 11:54

**「背景」** 代理工程指利用大语言模型和编码代理辅助软件开发的新兴实践。罗纳彻在文中提到，开源和自由软件社区此前为自由可用软件和开源许可进行过重要斗争并取得胜利，而现在需要面对大模型在公开信息上训练但公司正在关闭大门的新环境。

**「影响」** 如果有经验的工程师继续退出代理工程和 AI 讨论，Python、Rust、JavaScript 等开源社区可能失去指导技术方向的关键经验，在面对大模型训练数据闭源和劳动力重新配置时缺乏经验丰富的声音。罗纳彻建议这些人重新参与对话，以应对相关道德挑战。这一评估基于随笔中的观点，而非独立测量。

**标签**: `#agentic engineering`, `#open source`, `#artificial intelligence`, `#software engineering`

---

## 时尚与设计

<a id="item-fashion-news-1"></a>
### [Dezeen 2026 年中国建筑十佳盘点](https://www.dezeen.com/2026/12/27/top-chinese-buildings-2026-review/) ⭐️ 6.0/10

Dezeen 中国编辑 Christina Yao 选出 2026 年十座重要中国建筑，涵盖 Weico、Urbanus、Büro Ziyu Zhuang、OMA 等国际与本土工作室的作品。入选项目包括广州小鹏汽车总部、深圳客家书院、内蒙古 Prairie Ark 画廊及杭州 OMA 棱镜综合体，强调对文化语境与景观的回应。

rss · Dezeen · 12月27日 10:00

**「背景」** Dezeen 为设计与建筑媒体，Christina Yao 担任其中国编辑，本文为其 2026 年度中国建筑盘点。

**标签**: `#Chinese architecture`, `#annual design review`, `#Dezeen`, `#commercial architecture`, `#cultural context`

---

<a id="item-fashion-news-2"></a>
### [基科·科斯塔迪诺夫暂停与亚瑟士十年鞋履合作](https://hypebeast.com/2026/12/kiko-kostadinov-asics-partnership-pause-announcement) ⭐️ 6.0/10

基科·科斯塔迪诺夫在 Instagram 宣布暂停与亚瑟士（ASICS）的鞋履项目，该合作始于 2018 年春夏系列的 GEL-BURZ 1，已持续约十年。他未说明暂停时长，也未说明是否涉及其与亚瑟士的无性别系列 NOVALIS。

rss · Hypebeast · 12月27日 22:09

**「背景」** 科斯塔迪诺夫工作室自 2020 年起参与塑造亚瑟士 SportStyle 系列，包括 GEL-KAYANO 14 等型号。

**标签**: `#Kiko Kostadinov`, `#ASICS`, `#sneaker collaboration`, `#creative leadership`, `#footwear design`

---
{% endraw %}
