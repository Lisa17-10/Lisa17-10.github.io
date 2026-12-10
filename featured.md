---
layout: page
title: Featured Photos
---

We don't submit to too many photography competitions, but we have been quite successful whenever we did. Below are some photos of us that won awards, received special commendation from the judges or got featured somewhere else (magazines, calendars etc)... 

{% comment %}
  The photos on this page come from _data/photos.yml: every entry with a "featured:" line,
  in the order of its "featured_order". See the instructions at the top of that file.
{% endcomment %}
{%- assign wm_featured = site.data.photos | where_exp: "p", "p.featured" | sort: "featured_order" -%}

# Top Award winners in international photography competitions

{% for p in wm_featured %}{% if p.featured == "top" %}{% include featured-photo.html photo=p %}{% endif %}{% endfor %}

# Other awards and features

{% for p in wm_featured %}{% if p.featured != "top" %}{% include featured-photo.html photo=p %}{% endif %}{% endfor %}

<br>
<br>
<br>
<br>
