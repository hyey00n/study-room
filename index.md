---
title: 홈
nav_order: 1
---

# 내 공부방

개발하면서 배운 것을 기록하는 곳입니다.

## 최근 노트

{% assign notes = site.pages | where: "parent", "공부 노트" | sort: "date" | reverse %}
{% for note in notes limit: 5 %}
- {{ note.date | date: "%Y-%m-%d" }} · [{{ note.title }}]({{ note.url | relative_url }})
{% endfor %}
