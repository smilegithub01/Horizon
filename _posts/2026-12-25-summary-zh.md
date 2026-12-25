---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 71 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [零点击 AirDrop 攻击链源于 TLS 漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [荷兰法院下令 Meta 停售智能眼镜](#item-tech-news-2) ⭐️ 7.0/10
3. [Arm Hackintosh 项目为 macOS 增加 AMD RDNA3 Metal 驱动支持](#item-tech-news-3) ⭐️ 7.0/10

**财经新闻**
1. [FT 探讨 SpaceX 潜在 1.8 万亿美元 IPO](#item-finance-news-1) ⭐️ 7.0/10
2. [华尔街股票回购创纪录达 1.2 万亿美元](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [零点击 AirDrop 攻击链源于 TLS 漏洞](https://calif.io/research/airdrop) ⭐️ 8.0/10

安全研究人员在 calif.io 发布研究，描述一条从 TLS 漏洞起步、针对苹果 AirDrop 的完整零点击攻击链。该攻击链可在目标设备无需用户交互的情况下触发，讨论暗示可能组合多个 iOS 漏洞，但条目未提供具体 iOS 版本、补丁状态或披露情况。社区评论还提到 PDF 查看器漏洞、沙箱逃逸，以及锁定模式仅阻止自动接收文件，不能阻止伪造身份的投递请求。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 是苹果设备之间基于蓝牙与 Wi-Fi 的无线文件传输功能，传输过程涉及 TLS 连接。零点击攻击指攻击者无需目标用户点击、接受或任何交互即可触发漏洞。此类攻击链通常需要将多个漏洞串联，以绕过沙箱并获得更高权限。

**「影响」** 开启 AirDrop 的苹果设备用户可能受影响；社区评论指出，即使开启锁定模式，设备也不会自动接收文件，但伪造身份的投递请求仍可能以本机或联系人身份出现，用户仍需谨慎处理异常的文件传输请求。

**「社区讨论」** 评论者 cromka 质疑 iOS 为何频繁遭遇 PDF 查看器这类漏洞，并认为该查看器或库应被置于沙箱中；neverrroot 表示此类 PDF 漏洞不仅限于 iOS，并称 AirDrop 漏洞与 PDF 漏洞组合“绝对致命”。neuralkoi 推测研究人员可能掌握包括沙箱逃逸在内的三个关键 iOS 漏洞，并质疑是否已向苹果披露，但上述均为评论者观点，非已证实事实。

**标签**: `#iOS security`, `#zero-click exploit`, `#AirDrop`, `#TLS vulnerability`

---

<a id="item-tech-news-2"></a>
### [荷兰法院下令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰法院下令 Meta 停止在荷兰销售其智能眼镜，理由是隐蔽录制功能可能侵犯旁观者隐私。禁令适用于 Meta 在荷兰的销售行为，涉及其智能眼镜产品线。这是一项法院强制执行的司法命令，而非厂商自愿的产品下架或仅有的监管建议。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 智能眼镜可在日常场景中隐蔽拍摄音视频，旁观者往往难以判断是否正在被录制。这类设备的隐私争议，正是法院审理并作出销售禁令的直接背景。

**「影响」** 直接后果是 Meta 在荷兰的官方销售渠道必须下架该产品，荷兰消费者暂时无法通过正规渠道购买新设备；若要恢复销售，Meta 需要满足法院提出的隐私合规要求。

**「社区讨论」** 部分评论者质疑为何单独针对智能眼镜，而商店监控和口袋手机等其他录制设备未受同等限制；另一部分评论者则指出，荷兰法律已将未经同意的秘密录制定为犯罪，法院关注的核心在于旁观者难以辨认普通眼镜是否在录制。

**标签**: `#smart glasses`, `#Meta`, `#privacy law`, `#wearable hardware`, `#tech regulation`

---

<a id="item-tech-news-3"></a>
### [Arm Hackintosh 项目为 macOS 增加 AMD RDNA3 Metal 驱动支持](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 的 Thelio Astra Arm Hackintosh 项目将 macOS 带到非苹果 Arm 硬件上，并配套开发了支持 AMD RDNA3 显卡的自定义 Metal 驱动。该驱动通过逆向苹果专有图形 API 实现，属于开发者自行维护的项目，并非苹果官方发布或认证的能力。这表明特定 Arm 工作站与 RDNA3 显卡组合可运行 macOS 图形栈，但兼容性与稳定性尚未独立验证。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Hackintosh 传统上指在非苹果 Intel 硬件上安装 macOS；苹果转向 Apple Silicon 并停止对 Intel Mac 的支持后，这类项目面临全新的架构与驱动缺失问题。Metal 是苹果自有的图形与计算 API，官方未向第三方 GPU 驱动开发者公开完整规格，因此在非苹果硬件上实现 Metal 驱动需要自行逆向工程。

**「影响」** 开发者可将该自定义驱动作为在 Arm 非苹果硬件上适配 AMD RDNA3 显卡的参考实现，但需自行通过 Metal 一致性套件验证兼容性，且无法获得苹果官方支持或后续驱动更新。

**「社区讨论」** 评论者 steelbrain 指出 Metal 缺乏面向 GPU 驱动作者的公开规格，并提供了其 metal2vulkan 一致性套件供该驱动测试，这属于个人建议而非已验证结果；orthogonal\_cube 则表示 M1 Mac 发布后曾认为 Hackintosh 时代已终结，但该项目表明该领域仍有活力，尽管成本更高。

**标签**: `#hackintosh`, `#macos`, `#metal`, `#amd-rdna3`, `#arm`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [FT 探讨 SpaceX 潜在 1.8 万亿美元 IPO](https://www.ft.com/content/1e85e63f-dc8c-40a4-b47d-76f3ce231ca1?syn-25a6b1a6=1) ⭐️ 7.0/10

金融时报纪录片审视 SpaceX 潜在的 1.8 万亿美元首次公开募股（IPO），并质疑埃隆·马斯克能否兑现这一估值。该 1.8 万亿美元数字为 FT 报道中提及的潜在估值，而非已敲定的交易条款。

rss · Financial Times Markets · 12月24日 05:01

**「背景」** SpaceX 是一家由埃隆·马斯克创立的私营航空航天公司；首次公开募股（IPO）是指公司首次向公众投资者出售股票。

**标签**: `#SpaceX`, `#IPO`, `#aerospace`, `#Elon Musk`, `#financial markets`

---

<a id="item-finance-news-2"></a>
### [华尔街股票回购创纪录达 1.2 万亿美元](https://www.ft.com/content/3a95a04c-bdda-468f-ac54-5a979b1890d5) ⭐️ 7.0/10

金融时报报道，华尔街股票回购达到 1.2 万亿美元的纪录水平，芯片和硬件公司抵消了大型科技“超规模”企业因人工智能支出而削减的回购。

rss · Financial Times Markets · 12月24日 05:00

**「背景」** 金融时报引用德意志银行数据显示，这是标普 500 成分公司 2026 年的预计回购额，将超过 2025 年的纪录；“超规模”指运营大规模云计算和数据中心的科技公司。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ft.com/content/3a95a04c-bdda-468f-ac54-5a979b1890d5">Wall Street buybacks hit record $1.2tn despite AI spending ...</a></li>
<li><a href="https://startupfortune.com/deutsche-bank-sees-sp-500-buybacks-hitting-12-trillion-as-chipmakers-buy/">Deutsche Bank sees S&amp;P 500 buybacks hitting $1.2 trillion as ...</a></li>
<li><a href="https://stockcircle.com/feed/s-p-500-buybacks-are-set-to-hit-a-record-1-2-trillion-even-as-big-tech-slashed-24c2c18a">S&amp;P 500 buybacks are set to hit a record $1.2 trillion — even ...</a></li>

</ul>
</details>

**标签**: `#buybacks`, `#stock repurchases`, `#capital allocation`, `#Big Tech`, `#semiconductors`

---
{% endraw %}
