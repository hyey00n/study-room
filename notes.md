---
title: 공부 노트
nav_order: 2
has_children: true
has_toc: false
---

# 공부 노트

{% assign notes = site.pages | where: "parent", "공부 노트" | sort: "date" | reverse %}

| 날짜 | 제목 | 분류 |
|:--|:--|:--|
{% for note in notes %}| {{ note.date | date: "%Y-%m-%d" }} | [{{ note.title }}]({{ note.url | relative_url }}) | {{ note.category }} |
{% endfor %}
