---
layout: default
title: 每日简报
---

# 🌅 Horizon 每日简报

AI、银行金融与时尚资讯，每天早上 7 点自动更新，从当天抓取的内容中筛选重要资讯并生成中文摘要。

## 最新简报

<ul>
  {% assign zh_posts = site.posts | where: "lang", "zh" %}
  {% for post in zh_posts limit:30 %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.date | date: "%Y-%m-%d" }} 每日简报</a>
    </li>
  {% else %}
    <li><em>暂无内容</em></li>
  {% endfor %}
</ul>

---

基于开源项目 [Horizon](https://github.com/thysrael/Horizon)，模型为 NVIDIA NIM 免费档。配置与评分说明见 [配置指南](configuration) 与 [评分系统](scoring)。
