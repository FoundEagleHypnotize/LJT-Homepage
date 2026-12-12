---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

## Pages

* [About]({{ base_path }}/)
* [Publications]({{ base_path }}/publications/)
* [CV]({{ base_path }}/cv/)

## Publications

{% for post in site.publications reversed %}
* [{{ post.title }}]({{ base_path }}{{ post.url }})
{% endfor %}
