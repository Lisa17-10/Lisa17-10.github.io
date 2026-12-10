---
layout: page
title: Best of Wingmates
permalink: /bestof/
share-description: "New to Wingmates? Start here: a few of our favorite stories and photos from birding in Oklahoma and beyond."
---

New here? These are a few of our favorite stories, a good place to start. For our favorite single photos, see the [Photo of the month](/potm) and [Featured](/featured) pages.

{% comment %}
  This list builds itself. To add a post, put this line in the post's header (front matter):
      best-of: true
  Delete the line to take the post off the list. Newest posts are shown first.
{% endcomment %}
{%- assign best_posts = site.posts | where: "best-of", true -%}
<div class="wm-best">
{%- for post in best_posts -%}
  {%- assign thumb = post.thumbnail-img | default: post.share-img | default: post.cover-img -%}
  <a class="wm-best-item" href="{{ post.url | relative_url }}">
    <img src="{{ thumb | relative_url }}" alt="" loading="lazy" width="400" height="400">
    <span class="wm-best-text">
      <b>{% include post-title.html post=post %}</b>
      <span class="wm-best-excerpt">{{ post.excerpt | strip_html | normalize_whitespace | truncatewords: 35 }}</span>
    </span>
  </a>
{%- endfor -%}
</div>
