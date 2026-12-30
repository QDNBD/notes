---
layout: default
title: 首页
---
<p>一些想法，和一些和 AI 聊出来的小片段。想多写就多写，想少写就少写。</p>

<ul class="note-list">
{% assign notes = site.notes | sort: "date" | reverse %}
{% for note in notes %}
  <li>
    <time>{{ note.date | date: "%Y-%m-%d" }}</time>
    <a href="{{ note.url | relative_url }}">{{ note.title | escape }}</a>
    {% for tag in note.tags %}<span class="tag">#{{ tag | escape }}</span>{% endfor %}
  </li>
{% endfor %}
</ul>

<p><a href="{{ '/tags.html' | relative_url }}">按标签浏览</a></p>
