---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 78 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [NIST 后量子密码过渡计划：拟弃用 RSA 与 ECC](#item-tech-news-1) ⭐️ 7.0/10
2. [Ladybird 浏览器引擎发布 Windows Alpha 版](#item-tech-news-2) ⭐️ 7.0/10

**财经新闻**
1. [五大科技巨头 2027 年资本支出预计达 1.2 万亿美元](#item-finance-news-1) ⭐️ 8.0/10
2. [日本 SMFG 拟 57 亿美元控股印度 Yes Bank](#item-finance-news-2) ⭐️ 8.0/10
3. [科技投资者推动体育球队收购额创纪录](#item-finance-news-3) ⭐️ 7.0/10
4. [日本股市 2026 年上市数量创下 2013 年以来最低](#item-finance-news-4) ⭐️ 7.0/10

**时尚与设计**
1. [LVMH 与爱马仕继承人普肖就失踪巨额股份纠纷达成和解](#item-fashion-news-1) ⭐️ 6.0/10
2. [青少年印刷杂志复兴：W、Cuqui、Teen Vogue 与 Seventeen 的新动向](#item-fashion-news-2) ⭐️ 6.0/10
3. [Dezeen 盘点 2026 年美国十大重要建筑](#item-fashion-news-3) ⭐️ 6.0/10
4. [西班牙洛格罗尼奥建筑策展人哈维尔·佩尼亚·伊巴涅斯与 Concéntrico 节](#item-fashion-news-4) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 后量子密码过渡计划：拟弃用 RSA 与 ECC](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST 的密码算法过渡项目发布了从 RSA 和椭圆曲线密码（ECC）向后量子算法迁移的时间表与路线图，主要面向需要规划密码系统升级的软件工程和安全从业者。该页面属于机构指导文件，而非新研究或独立验证的突破。具体弃用与禁用时间点以 NIST 官方文件为准。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 的后量子密码学（PQC）项目长期负责制定能够抵御量子计算攻击的密码标准，为当前的算法过渡提供标准基础。本条目所述的过渡计划建立在该项目已发布的后量子标准之上。

**「影响」** 软件工程和安全团队需要根据 NIST 的过渡路线图，尽早评估现有系统中 RSA 和 ECC 的使用情况，并为向后量子算法的迁移分配资源。由于本页为指导性文件而非强制标准，具体合规时间表仍需以后续官方发布为准。

**「社区讨论」** 评论者对过渡节点存在分歧：有人认为 2028 年弃用 P-384 及更大曲线的时间过于宽松，难以适应快速变化的威胁环境；也有人推测 NIST 可能会在 1 月中旬发布更具体的公告，当前仍处于“解读茶叶”的阶段。上述观点为社区推测，并非 NIST 官方确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptographic transitions`, `#cybersecurity`

---

<a id="item-tech-news-2"></a>
### [Ladybird 浏览器引擎发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 独立浏览器引擎现已发布面向 Windows 的 Alpha 版本，此前该项目主要在 Linux 和 macOS 上提供。这是一个非 Chromium、从零开始编写的浏览器引擎，目前仍处于 Alpha 阶段，部分网站可能无法正常工作且偶尔会崩溃。Windows 版本的推出扩大了该引擎的平台支持，但具体系统要求和获取方式未在提供的来源中说明。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个由非营利组织支持的独立浏览器，其浏览器引擎完全从零开始编写，并非 Chromium、Gecko 或 WebKit 的分支。项目此前已在 Linux 和 macOS 上发布 Alpha 版本，官方提醒该软件仍处于早期阶段，部分网站可能无法正常工作且偶尔会崩溃。

**「社区讨论」** 社区讨论中，Rezo 认为 Ladybird 因运行时小、API 良好且许可证合适，非常适合嵌入，未来可能催生类似 Electron 或 Tauri 的框架；gregsadetsky 则指出在 macOS 上，部分密集 Canvas 绘制和 WebAssembly 应用仍比 Chrome 慢，但称赞从零开始构建独立浏览器的成就令人印象深刻。以上均为评论者观点，并非独立验证的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ ladybird : Truly independent web browser</a></li>

</ul>
</details>

**标签**: `#Ladybird`, `#browser engines`, `#Windows`, `#open source`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [五大科技巨头 2027 年资本支出预计达 1.2 万亿美元](https://www.ft.com/content/ff4d3c82-e08a-4ffb-958d-26a6047f9a55?syn-25a6b1a6=1) ⭐️ 8.0/10

金融时报报道，亚马逊、Alphabet、Meta、微软和 Oracle 预计 2027 年合计资本支出将达 1.2 万亿美元，可能超过标普 500 指数其余成分股的合计支出；该 1.2 万亿美元为分析师预测数字，而非实际公司公布的结果。

rss · Financial Times Markets · 12月30日 05:00

**「背景」** 资本支出是指企业用于购置或升级数据中心、服务器等长期实物资产的资金，此次预测主要反映人工智能基础设施建设带来的支出集中。

**标签**: `#AI investment`, `#capital expenditure`, `#Big Tech`, `#S&amp;P 500`, `#market concentration`

---

<a id="item-finance-news-2"></a>
### [日本 SMFG 拟 57 亿美元控股印度 Yes Bank](https://www.ft.com/content/6cd08a58-e98e-4795-9ab3-cc37560d3ef0?syn-25a6b1a6=1) ⭐️ 8.0/10

据《金融时报》报道，日本住友金融集团（SMFG）将以 57 亿美元收购印度 Yes Bank 62% 的股权并取得控制权，创下外资收购印度贷款机构的历史最大纪录。

rss · Financial Times Banks · 12月30日 12:21

**「背景」** SMFG 已是 Yes Bank 股东，此次交易将把其持股比例提升至 62%。

**标签**: `#banking`, `#mergers and acquisitions`, `#India`, `#Japan`, `#foreign investment`

---

<a id="item-finance-news-3"></a>
### [科技投资者推动体育球队收购额创纪录](https://www.ft.com/content/236a090e-fb4d-497c-8bac-1222342a4b0e?syn-25a6b1a6=1) ⭐️ 7.0/10

金融时报报道，科技投资者推动体育球队收购交易额创下年度纪录，达到 620 亿美元，以洛杉矶湖人队和西雅图海鹰队交易为主，买家将这类资产视为不受人工智能冲击的资产。

rss · Financial Times Markets · 12月30日 11:00

**「背景」** 此前体育球队收购规模较低，富裕买家转向被视为对人工智能颠覆具有免疫力的替代性资产。

**「影响」** 交易活跃主要涉及体育球队买卖双方，对更广泛经济的直接影响有限。

**标签**: `#sports M&amp;A`, `#tech investors`, `#sports team acquisitions`, `#alternative assets`, `#financial markets`

---

<a id="item-finance-news-4"></a>
### [日本股市 2026 年上市数量创下 2013 年以来最低](https://www.ft.com/content/0cda034c-f23b-4298-8b4f-45b21b93f6de?syn-25a6b1a6=1) ⭐️ 7.0/10

金融时报报道，2026 年东京证券交易所最高层级市场没有任何公司进行首次公开募股（IPO），全年上市总数创下 2013 年以来的最低水平。

rss · Financial Times Markets · 12月30日 01:36

**「背景」** 东京证券交易所是日本主要的股票交易场所，其最高层级市场通常挂牌规模较大、更成熟的公司。

**标签**: `#Japan equities`, `#IPOs`, `#Tokyo Stock Exchange`, `#stock listings`, `#primary market`

---

## 时尚与设计

<a id="item-fashion-news-1"></a>
### [LVMH 与爱马仕继承人普肖就失踪巨额股份纠纷达成和解](https://wwd.com/business-news/legal/lvmh-hermes-heir-nicolas-puech-end-legal-battle-missing-billions-1239516365/) ⭐️ 6.0/10

LVMH 与爱马仕第五代继承人尼古拉·普肖在调解后达成和解，双方同意以“相互可接受、公平合理”的条款解决所有争议。LVMH 确认了和解，但未披露具体金额或条款细节。

rss · WWD Fashion · 12月30日 19:27

**「背景」** 普肖是爱马仕创始人蒂埃里·爱马仕的第五代后裔，2014 年退出监事会但仍持有超 5%股份，此前有报道称约 140 亿欧元（160 亿美元）的爱马仕股份失踪，下落不明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Nicolas_Puech">Nicolas Puech - Wikipedia</a></li>
<li><a href="https://e.vnexpress.net/news/business/billionaires/billionaire-hermes-heir-s-ex-adviser-dies-as-16b-share-dispute-remains-unsolved-4918849.html">Billionaire Hermès heir’s ex-adviser dies as $16B share dispute ...</a></li>

</ul>
</details>

**标签**: `#LVMH`, `#Hermès`, `#luxury ownership`, `#legal settlement`, `#billion-dollar dispute`

---

<a id="item-fashion-news-2"></a>
### [青少年印刷杂志复兴：W、Cuqui、Teen Vogue 与 Seventeen 的新动向](https://fashionista.com/2026/12/teen-magazine-revival-2) ⭐️ 6.0/10

W 杂志于 9 月 15 日推出印刷刊物 WYouth，由主编 Sara Moonves 与创意总监 Ava Nirui 主导；Paula James-Martinez 于 8 月推出印刷杂志 Cuqui，Teen Vogue 并入 Vogue 后由 Alyssa Hardy 与 Mi-Anne Chan 领导，Seventeen 由 Willa Bennett 负责。Fashionista 称，这些新刊与新任命旨在证明青少年印刷杂志在算法时代仍有市场。

rss · Fashionista · 12月30日 12:30

**「背景」** 青少年杂志在 1990 年代末销量达峰，2004 至 2010 年间因数字内容兴起大幅衰退，Rookie 杂志于 2018 年停刊。

**「影响」** 该复兴目前局限于青少年出版细分领域，文中未披露发行量或广告收入，对更广泛零售与供应链的直接影响尚不明确。

**标签**: `#teen magazines`, `#print media revival`, `#fashion media leadership`, `#brand strategy`, `#WYouth`

---

<a id="item-fashion-news-3"></a>
### [Dezeen 盘点 2026 年美国十大重要建筑](https://www.dezeen.com/2026/12/30/most-significant-us-buildings-2026-review/) ⭐️ 6.0/10

Dezeen 年度回顾列出 2026 年美国十大备受关注建筑，包括 Snøhetta 的西奥多·罗斯福总统图书馆、OMA 的纽约新博物馆扩建、Tod Williams Billie Tsien 建筑事务所的芝加哥奥巴马总统中心，以及 MAD 的洛杉矶卢卡斯叙事艺术博物馆。项目分别位于北达科他州、纽约、芝加哥和洛杉矶，使用了夯土、大规模木材、花岗岩和光伏板等材料。

rss · Dezeen · 12月30日 10:15

**「背景」** Dezeen 是英国建筑与设计媒体，此文属其 2026 年度回顾，聚焦已竣工的美国文化建筑项目。

**「影响」** 该名单为追踪美国文化建筑投资与设计方向提供参考，但文中未披露建筑成本、访客量或市场表现等商业数据。

**标签**: `#architecture`, `#United States`, `#cultural architecture`, `#design review`, `#2026`

---

<a id="item-fashion-news-4"></a>
### [西班牙洛格罗尼奥建筑策展人哈维尔·佩尼亚·伊巴涅斯与 Concéntrico 节](https://www.wallpaper.com/architecture/curator-javier-pena-ibanez-spain) ⭐️ 6.0/10

哈维尔·佩尼亚·伊巴涅斯（Javier Peña Ibáñez）出生于拉里奥哈首府洛格罗尼奥，已主持当地建筑节 Concéntrico 12 年。该节每年邀请全球建筑师在城市公共空间设计临时装置，过去参与者包括 2026 年普利兹克奖得主斯米尔扬·拉迪奇（Smiljan Radić）和 2026 年蛇形画廊建筑展建筑师兰萨工作室（Lanza Atelier），下一届定于 2028 年春季，并将改为两年一届。

rss · Wallpaper\* · 12月30日 05:00

**「背景」** Concéntrico 为期一周、免费开放，由佩尼亚·伊巴涅斯在家乡洛格罗尼奥发起，旨在让建筑与公共空间进入公共讨论；他目前居住在马德里。

**「影响」** 节庆改为两年一届并增设研究、教育、公开征集与全球合作，或为中小型欧洲城市的临时公共装置与策展编程提供新参考。

**标签**: `#architecture`, `#curatorial`, `#design festival`, `#Spain`, `#public space`

---
{% endraw %}
