---
layout: page
title: Full Index
share-description: "Every Wingmates blog post in one place, newest first, from the Oklahoma Diaries to Birdlam big days and short photo stories."
---



# Links to useful pages:

{% comment %} The pages and photos in this grid are listed in _data/useful_links.yml. {% endcomment %}
{%- assign wm_potm = site.data.photos | where_exp: "p", "p.month" | sort: "month" | last -%}
<div class="wm-links">
{%- for l in site.data.useful_links -%}
{%- if l.image == "latest-potm" -%}{%- assign img = wm_potm.image -%}{%- else -%}{%- assign img = l.image -%}{%- endif %}
<a href="{{ l.url | relative_url }}"><img src="{% include thumb-path.html image=img %}" alt="" loading="lazy" width="96" height="96"{% if l.position %} style="object-position: {{ l.position }}"{% endif %}><span>{{ l.title }}</span></a>
{%- endfor %}
</div>

<br>


# Full index of our blog posts (in reverse chronological order):

{% comment %} This list builds itself from the posts. No need to edit it.
   The photo in front of each post is its thumbnail-img. {% endcomment %}
{% assign years = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
{% for year in years %}
## {{ year.name }}

{% for post in year.items %}
{%- assign thumb = post.thumbnail-img | default: post.share-img | default: post.cover-img %}
<p class="wm-fi-post"><a href="{{ post.url | relative_url }}"><img src="{% include thumb-path.html image=thumb %}" alt="" loading="lazy" width="56" height="56"><strong>{% include post-title.html post=post %}</strong></a></p>
{% endfor %}
<br>
{% endfor %}
