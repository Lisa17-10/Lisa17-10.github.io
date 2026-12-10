---
layout: page
title: Full Index
share-description: "Every Wingmates blog post in one place, newest first, from the Oklahoma Diaries to Birdlam big days and short photo stories."
---



# Links to useful pages:

**[About Us](https://www.wing-mates.com/aboutme/)**

**[What are the Wingmates up to?](https://www.wing-mates.com/updates/)**

**[Want to be Friends of Wingmates?](https://www.wing-mates.com/friends/)**

**[Featured Photos](https://www.wing-mates.com/featured/)**

**[Photos of the Month](https://www.wing-mates.com/potm/)**

**[Interested in photo prints?](https://www.wing-mates.com/prints/)**

<br>
<br>


# Full index of our blog posts (in reverse chronological order):

{% comment %} This list builds itself from the posts. No need to edit it. {% endcomment %}
{% assign years = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
{% for year in years %}
## {{ year.name }}

{% for post in year.items %}
<p><strong><a href="{{ post.url | relative_url }}">{% include post-title.html post=post %}</a></strong></p>
{% endfor %}
<br>
{% endfor %}
