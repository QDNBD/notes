---
layout: default
title: 标签
---
{% assign sorted_notes = site.notes | sort: "date" | reverse %}
{% assign all = "" | split: " " %}
{% for note in sorted_notes %}
  {% for tag in note.tags %}
    {% assign all = all | push: tag %}
  {% endfor %}
{% endfor %}
{% assign tags = all | uniq | sort %}

{% for tag in tags %}
<h2>#{{ tag | escape }}</h2>
<ul>
{% for note in sorted_notes %}
{% if note.tags contains tag %}
  <li><time>{{ note.date | date: "%Y-%m-%d" }}</time> <a href="{{ note.url | relative_url }}">{{ note.title | escape }}</a></li>
{% endif %}
{% endfor %}
</ul>
{% endfor %}
