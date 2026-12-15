---
title: 홈
nav_order: 1
---

# SyntaxError

개발하면서 배운 것과 만든 것을 기록하는 곳입니다. (오타와 신택스 에러는 덤)

## 최근 글

{% assign posts = site.pages | where_exp: "p", "p.date" | sort: "date" | reverse %}
{% for post in posts limit: 10 %}
<a class="post-card" href="{{ post.url | relative_url }}">
<span class="post-chip">{{ post.parent }}</span>
<span class="post-card-title">{{ post.title }}</span>
<span class="post-meta"><img class="mini-avatar" src="https://github.com/{{ site.author }}.png?size=40" alt="">{{ post.author | default: site.author }} · {{ post.date | date: "%Y.%m.%d" }}</span>
</a>
{% endfor %}
