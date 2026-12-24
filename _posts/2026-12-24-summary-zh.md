---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

{% raw %}
> 从 73 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [Thelio Astra Arm 黑苹果：适配 AMD RDNA3 的自定义 Metal 驱动](#item-tech-news-1) ⭐️ 7.0/10
2. [anacron 2.3-46 至 2.3-53 后门可以 root 权限执行载荷](#item-tech-news-2) ⭐️ 7.0/10
3. [荷兰法院下令 Meta 停售智能眼镜](#item-tech-news-3) ⭐️ 7.0/10

**财经新闻**
1. [华尔街股票回购创纪录达 1.2 万亿美元](#item-finance-news-1) ⭐️ 8.0/10
2. [卡斯伯格印度子公司孟买上市，IPO 募资近 4 亿美元](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Thelio Astra Arm 黑苹果：适配 AMD RDNA3 的自定义 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 发布文档，介绍在 Thelio Astra Arm 工作站上运行 macOS，并为 AMD RDNA3 显卡编写了自定义 Metal 驱动。这是第三方 Arm 硬件上的非官方“黑苹果”实验，文中未具体说明支持的 macOS 版本或 RDNA3 型号，也不是苹果官方提供的支持功能。读者应将其视为面向特定硬件的技术项目，而非可广泛使用的产品。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** “黑苹果”是指在非苹果自有硬件上运行 macOS。苹果已将 Mac 从英特尔处理器转向自研 Arm 芯片并停止对英特尔 Mac 的支持，使传统黑苹果更难实现；Metal 是苹果的专有图形 API，未面向第三方驱动开发者公开完整规格。Thelio Astra 是面向开发者的 Arm 工作站平台。

**「影响」** steelbrain 在评论中指出，Metal 缺少面向 GPU 驱动作者的公开规格，并提供了 metal2vulkan 符合性测试套件，可用于检验该自定义驱动的兼容性。这为后续驱动开发提供了具体的验证路径，但方案目前局限于 Thelio Astra 等特定 Arm 平台和 AMD RDNA3 显卡，普通用户不应期待苹果官方支持。

**「社区讨论」** steelbrain 指出 Metal 未面向驱动开发者公开规格，并提供 metal2vulkan 符合性测试套件供该自定义驱动验证；orthogonal\_cube 则认为 M1 芯片和英特尔支持终止曾让黑苹果难以为继，而该方案在第三方 Arm 工作站上的成本更高。以上观点来自评论者，并非已确认事实。

**标签**: `#hackintosh`, `#macos`, `#metal`, `#amd-rdna3`, `#arm`

---

<a id="item-tech-news-2"></a>
### [anacron 2.3-46 至 2.3-53 后门可以 root 权限执行载荷](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 7.0/10

上游 anacron 版本 2.3-46 至 2.3-53 被发现包含后门。受影响的发行版包括 Ubuntu 26.10、Kali Linux 以及 Debian testing/sid（含默认桌面安装），Debian stable trixie（2.3-43）不受影响。这是一个针对性的供应链安全事件，而非广泛的行业性变更。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是用于在系统长期关闭后补运行定时任务的作业调度程序。Google 安全研究人员报告称，受影响版本在解析 anacron 表时隐藏任务，并通过 anacron 的邮件路径运行文件内容，从而以 root 权限执行攻击者控制的单个 4KB 载荷。Debian Security Team 已在 Debian unstable（Sid）以非维护者上传方式发布修复版本 2.3-53.1。

**「影响」** 受影响系统（包括默认预装 anacron 的 Ubuntu 26.10 桌面版和 Debian testing 实时镜像）面临以 root 权限执行攻击者载荷的风险；管理员应检查 /tmp/anacron-\* 中是否存在特定 Message-ID 标记的文件，并优先升级至修复版本。

**「社区讨论」** 评论者 dathery 指出，仅 2.3-46 至 2.3-53 受影响，Debian stable trixie（2.3-43）不在受影响范围；shmulc 提供了在 /tmp/anacron-\* 中通过特定 Message-ID 检测后门的命令，并称 Ubuntu 26.10 桌面版默认预装 anacron。eikenberry 对该变更为何被合并表示质疑，但这属于个人意见，尚未有独立证据表明审核流程存在问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hol.org/blog/debian-anacron-backdoor">Debian anacron backdoor in 2.3-46 to 2.3-53 runs payloads as root</a></li>
<li><a href="https://runtimewire.com/article/debian-ships-anacron-backdoor-fix-for-sid">Debian ships Anacron backdoor fix for Sid - runtimewire.com</a></li>
<li><a href="https://news.lavx.hu/article/google-finds-backdoor-in-anacron-that-runs-payload-as-root">Google finds backdoor in anacron that runs payload as root</a></li>

</ul>
</details>

**标签**: `#security`, `#backdoor`, `#linux`, `#supply-chain`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [荷兰法院下令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

阿姆斯特丹法院于 2026 年 12 月 24 日发布临时裁决，命令 Meta 立即停止在荷兰销售其摄像头智能眼镜。法院认为，眼镜上的微小录像指示灯不足以提醒旁观者，且 Meta 未证明处理荷兰居民录像用于 AI 训练的合法依据。禁令立即生效，若 Meta 不遵守，将从 2027 年 1 月 18 日起每天面临 10 万欧元罚款，上限为 1000 万欧元。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 这类智能眼镜外观与普通眼镜相近，仅在录制时闪烁微小 LED 指示灯；此前英国酒吧和剧院已对其佩戴做出限制，而本案针对的是销售方 Meta 本身。

**「影响」** Meta 必须立即在荷兰下架该款智能眼镜，并停止处理荷兰居民的录像用于 AI 训练，否则将面临每天 10 万欧元、最高 1000 万欧元的罚款。

**「社区讨论」** 评论者 jjallen 质疑，若以被拍摄为由禁止智能眼镜，商店监控摄像头和衣兜里的手机是否也应受限；aenis 指出，在公共场所秘密拍摄他人本身已属荷兰刑法禁止行为。上述内容为读者观点，并非法院认定的新事实。

**标签**: `#smart glasses`, `#Meta`, `#privacy law`, `#wearable hardware`, `#European regulation`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [华尔街股票回购创纪录达 1.2 万亿美元](https://www.ft.com/content/3a95a04c-bdda-468f-ac54-5a979b1890d5) ⭐️ 8.0/10

据《金融时报》报道，华尔街股票回购达到创纪录的 1.2 万亿美元，芯片和硬件公司抵消了大型科技“超规模”公司回购的下降。

rss · Financial Times Markets · 12月24日 05:00

**「背景」** 人工智能支出激增期间，大型科技“超规模”公司（指大规模运营云和数据中心基础设施的科技巨头）削减了股票回购，芯片和硬件公司则填补了这一缺口。

**标签**: `#share buybacks`, `#Wall Street`, `#Big Tech`, `#semiconductors`, `#AI spending`

---

<a id="item-finance-news-2"></a>
### [卡斯伯格印度子公司孟买上市，IPO 募资近 4 亿美元](https://www.ft.com/content/d65ad505-c790-424c-9769-9a9c6ffa8fc4?syn-25a6b1a6=1) ⭐️ 7.0/10

丹麦啤酒巨头卡斯伯格的印度子公司在孟买股市首日交易中大幅上涨，此次首次公开募股（IPO）规模接近 4 亿美元。

rss · Financial Times Markets · 12月24日 06:07

**「背景」** 这是全球两大酒类生产商之一卡斯伯格在印度上市的最新举动，法国烈酒集团保乐力加也在筹划类似上市，两家公司都在抢抓印度啤酒和烈酒少数仍在增长的市场机会。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ft.com/content/d65ad505-c790-424c-9769-9a9c6ffa8fc4?syn-25a6b1a6=1">Carlsberg and Pernod chase growth in India with stock market listings</a></li>

</ul>
</details>

**标签**: `#IPO`, `#India`, `#Carlsberg`, `#Pernod`, `#stock market listing`

---
{% endraw %}
