---
layout: default
title: Arşiv
---
{% assign archive_pages = site.pages | where_exp: "item", "item.name contains '-UTC3.md'" | sort: "name" | reverse %}
{% for post in archive_pages %}
* [{{ post.name | remove: '.md' }}]({{ post.url | relative_url }})
{% endfor %}
