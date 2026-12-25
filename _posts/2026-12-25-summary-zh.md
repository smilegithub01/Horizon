---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 70 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [iOS AirDrop 零点击攻击链源于 TLS 证书验证漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [anacron 2.3-46 至 2.3-53 版本含后门，Ubuntu 26.10 和 Kali 受影响](#item-tech-news-2) ⭐️ 7.0/10
3. [荷兰法院下令 Meta 停售智能眼镜](#item-tech-news-3) ⭐️ 7.0/10

**财经新闻**
1. [华尔街股票回购创纪录达 1.2 万亿美元](#item-finance-news-1) ⭐️ 7.0/10

**时尚与设计**
1. [EssilorLuxottica 同意收购 New Look Vision Group](#item-fashion-news-1) ⭐️ 7.0/10
2. [意大利消费者协会就古驰包袋定价提起反垄断投诉](#item-fashion-news-2) ⭐️ 7.0/10
3. [阿诺家族将 Christian Dior SE 剩余股份要约价定为每股 426 欧元](#item-fashion-news-3) ⭐️ 7.0/10
4. [Dado Castello Branco 在圣保罗设计 KAS 住宅](#item-fashion-news-4) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [iOS AirDrop 零点击攻击链源于 TLS 证书验证漏洞](https://calif.io/research/airdrop) ⭐️ 8.0/10

安全研究人员公布了一条针对 iOS AirDrop 的完整零点击攻击链，入口是 TLS 证书验证漏洞，可使攻击设备冒充目标手机所有者，从而诱使 AirDrop 在用户无任何操作的情况下自动接收并打开恶意 PDF。研究还指出，该链可与 PDF 渲染器漏洞和沙箱逃逸漏洞链式利用，但目前属于具体漏洞披露，并非已在野广泛利用的行业性威胁。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** 该攻击链分多个阶段：利用 TLS 证书验证漏洞 CVE-2026-114015 使攻击设备冒充 iPhone 所有者，绕过 AirDrop 身份校验；随后恶意 PDF 被自动接收并由系统 PDF 查看器打开，研究人员还列出了随后的沙箱逃逸与内核利用阶段，形成从 AirDrop 伪装到内核代码执行的五环链条。该漏洞由 Substrate 和 OpenAI 的研究人员发现。

**「影响」** 拥有 AirDrop 接收功能的 iOS 用户可能在不点击任何文件的情况下，收到并自动打开攻击者传送的恶意 PDF；完整利用依赖多个漏洞链式组合，目前属特定漏洞报告。用户和组织应关注 Apple 针对 TLS 证书验证及相关组件发布的安全更新，并在不需要时将 AirDrop 接收范围收紧。

**「社区讨论」** 评论者 cromka 质疑 iOS 为何频繁出现 PDF 查看器类漏洞，并建议应将该查看器或相关库置于沙箱中；neverrroot 指出此类 PDF 漏洞并非 iOS 独有，但 AirDrop 与 PDF 漏洞的组合“绝对致命”；neuralkoi 则质疑研究人员是否已将包括沙箱逃逸在内的多个关键 iOS 漏洞披露给 Apple，还是在持有以待利用。另一位评论者提到，启用隔离模式后手机不会自动接收文件，但伪造的发件人身份仍然有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>
<li><a href="https://dtf.ru/software/5495389-issledovateli-pokazali-zero-click-vzlom-iphone-cherez-airdrop-na-ios-273">Исследователи показали zero - click взлом iPhone через AirDrop на...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-click exploit`, `#AirDrop`, `#TLS vulnerability`

---

<a id="item-tech-news-2"></a>
### [anacron 2.3-46 至 2.3-53 版本含后门，Ubuntu 26.10 和 Kali 受影响](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 7.0/10

上游 anacron 的 2.3-46 至 2.3-53 版本自 2025 年 12 月起即含后门，该版本已出现在 Ubuntu 26.10 和 Kali Linux 中。后门允许能够向 /tmp 写入文件的本地攻击者，以 root 权限运行匹配特定 SHA-256 哈希的约 4KB 载荷。Debian 稳定版（trixie）使用 2.3-43，未受此问题影响。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是 cron 的变体，用于在系统挂起后或未全天运行时延迟执行任务，常见于桌面和笔记本电脑。Rapid7 将此问题记为 CVE-2026-159651，并确认受影响版本为 2.3-46 至 2.3-53（包括 Ubuntu 26.10 的 2.3-50ubuntu1）。披露源自 Google 安全研究员 Charlie Schaezlein，他于 2026 年 12 月 23 日通报 Debian 安全团队，次日在 oss-security 邮件列表公开。

**「影响」** Ubuntu 26.10 和 Kali Linux 用户若系统中安装了受影响版本的 anacron，本地用户可通过向 /tmp 写入特定内容获得 root 权限代码执行；管理员应核对 anacron 版本，避免使用 2.3-46 至 2.3-53，Debian 稳定版用户无需为此采取行动。

**「社区讨论」** 评论者指出，Debian 稳定版（trixie）仅提供 2.3-43，因此非测试或 unstable 分支的 Debian 用户不受影响；另一用户给出了在 /tmp 中查找后门载荷的 grep 命令，并提醒 anacron 会为文件添加邮件头，使实际体积略大于 4KB。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-159651/">CVE-2026-159651: itzur Anacron: anacron 2.3-46 through 2.3-53 ...</a></li>
<li><a href="https://hol.org/blog/debian-anacron-backdoor">Debian anacron backdoor in 2.3-46 to 2.3-53 runs payloads as root</a></li>

</ul>
</details>

**标签**: `#security`, `#backdoor`, `#supply-chain`, `#linux`, `#anacron`

---

<a id="item-tech-news-3"></a>
### [荷兰法院下令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰法院下令 Meta 停止在荷兰销售其智能眼镜，理由是该设备可隐蔽录制，且旁观者难以判断自己是否被拍摄。法院指出，这类眼镜外观与普通眼镜相近，录制指示灯难以被周围人注意到。该禁令是针对荷兰市场的法律裁定，并非对产品功能的技术变更。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 这类智能眼镜可在佩戴者周围人群未察觉的情况下录制音视频，而荷兰隐私法对隐蔽录音录像及未经同意传播已有相关限制。法院此次裁定聚焦于旁观者辨别录制状态的困难，而非设备本身的技术规格。

**「影响」** 荷兰消费者和零售商将无法通过正常渠道购买 Meta 智能眼镜，Meta 需在荷兰市场下架该产品；禁令是否适用于其他欧盟国家，以及现有用户是否受影响，文中未说明。

**「社区讨论」** 评论者 aenis 指出，荷兰刑法已将在公共场所秘密拍摄他人定为刑事犯罪，未经同意发布还需承担民事责任；另一评论者 jjallen 则质疑执法一致性，认为商店监控和口袋里的手机同样可拍摄他人，为何只针对智能眼镜。rapnie 还提到，案件中涉及镜片制造商 Luxottica 及雷朋品牌，但该品牌本身受损有限。

**标签**: `#smart glasses`, `#Meta`, `#privacy law`, `#wearable hardware`, `#European regulation`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [华尔街股票回购创纪录达 1.2 万亿美元](https://www.ft.com/content/3a95a04c-bdda-468f-ac54-5a979b1890d5) ⭐️ 7.0/10

据《金融时报》报道，华尔街股票回购在 2026 年达到创纪录的 1.2 万亿美元，芯片制造商和硬件公司抵消了大型科技“超大规模”公司回购的下降。

rss · Financial Times Markets · 12月24日 05:00

**「背景」** 股票回购是指公司动用现金从市场上买回自己的股票。此前，大型科技“超大规模”公司因加大人工智能支出而削减回购，市场曾担心回购总量会下降。

**标签**: `#stock buybacks`, `#Wall Street`, `#capital allocation`, `#AI spending`, `#semiconductor industry`

---

## 时尚与设计

<a id="item-fashion-news-1"></a>
### [EssilorLuxottica 同意收购 New Look Vision Group](https://wwd.com/business-news/mergers-acquisitions/essilorluxottica-acquiring-new-look-vision-group-1239511898/) ⭐️ 7.0/10

EssilorLuxottica 已同意收购 New Look Vision Group，以扩大其在北美的眼镜零售业务。

rss · WWD Fashion · 12月24日 15:06

**「背景」** EssilorLuxottica 是眼镜镜片与零售企业，其核心品牌 Essilor 为法国公司；New Look Vision Group 是加拿大主要的眼科护理与眼镜零售商，在北美运营近 500 家门店。

**「影响」** New Look Vision Group 2025 年合并营收约 3.8 亿欧元，交易完成后预计将计入 EssilorLuxottica 的财务业绩。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Essilor">Essilor - Wikipedia</a></li>
<li><a href="https://www.euronews.com/2026/12/24/essilorluxottica-buys-canadas-new-look-vision-group-adding-nearly-500-north-american-store">EssilorLuxottica buys Canada&#x27;s New Look Vision Group ... | Euronews</a></li>
<li><a href="https://newsnreleases.com/essilorluxottica-acquire-new-look-vision-group">EssilorLuxottica signs agreement to acquire New Look Vision ...</a></li>
<li><a href="https://newsnreleases.com/essilorluxottica-acquire-new-look-vision-group">EssilorLuxottica signs agreement to acquire New Look Vision ...</a></li>
<li><a href="https://www.euronews.com/2026/12/24/essilorluxottica-buys-canadas-new-look-vision-group-adding-nearly-500-north-american-store">EssilorLuxottica buys Canada&#x27;s New Look Vision Group ... | Euronews</a></li>

</ul>
</details>

**标签**: `#eyewear`, `#mergers and acquisitions`, `#retail`, `#EssilorLuxottica`, `#North America`

---

<a id="item-fashion-news-2"></a>
### [意大利消费者协会就古驰包袋定价提起反垄断投诉](https://wwd.com/business-news/business-features/codacons-complaint-gucci-pricing-1239511903/) ⭐️ 7.0/10

意大利消费者协会 Codacons 要求监管机构调查古驰（Gucci）关于 GG Marmont 包袋的定价与产品宣传是否误导消费者。投诉源于首席执行官弗朗西丝卡·贝莱蒂尼就价格与皮革成本发表的公开言论。

rss · WWD Fashion · 12月24日 12:34

**「背景」** Codacons 是意大利消费者权益组织，古驰是意大利奢侈时尚品牌。

**「影响」** 若调查成立，可能促使奢侈品牌在定价透明度上更加谨慎，但目前仅为单一投诉，尚未构成行业性变化。

**标签**: `#antitrust`, `#luxury pricing`, `#Gucci`, `#consumer protection`, `#regulatory`

---

<a id="item-fashion-news-3"></a>
### [阿诺家族将 Christian Dior SE 剩余股份要约价定为每股 426 欧元](https://hypebeast.com/2026/12/arnault-family-christian-dior-426-euro-tender-offer-lvmh) ⭐️ 7.0/10

阿诺家族以每股 426 欧元现金要约收购其未持有的 Christian Dior SE 股份，涉及约 2.44%股权，若全部成交约合 16.3 亿欧元，待股东投票及监管批准后最早可能于 2027 年第一季度启动。

rss · Hypebeast · 12月24日 11:00

**「背景」** Christian Dior SE 是阿诺家族控制 LVMH 的控股公司，与 LVMH 于 2017 年收购的迪奥时装屋本身不同；股东将于 12 月 30 日投票决定是否将该持股公司转换为有限合伙股份公司。

**「影响」** 完成后将进一步集中家族对 LVMH 顶层控股平台的所有权，属股权整合而非品牌收购或创意领导层变动。

**标签**: `#LVMH`, `#Bernard Arnault`, `#Christian Dior SE`, `#tender offer`, `#luxury ownership`

---

<a id="item-fashion-news-4"></a>
### [Dado Castello Branco 在圣保罗设计 KAS 住宅](https://www.dezeen.com/2026/12/24/kas-residence-dado-castello-branco-sao-paulo-home/) ⭐️ 6.0/10

当地工作室 Dado Castello Branco 在圣保罗设计了 600 平方米的 KAS 住宅，使用砖、大理石和木材等天然材料，营造共享日常生活的空间。住宅位于小地块上，周围环绕高大隐私绿篱，并通过平面图和摄影记录。

rss · Dezeen · 12月24日 18:00

**「背景」** Dado Castello Branco 是圣保罗本地建筑工作室。

**标签**: `#residential architecture`, `#São Paulo`, `#Dado Castello Branco`, `#KAS Residence`, `#Brazilian design`

---
{% endraw %}
