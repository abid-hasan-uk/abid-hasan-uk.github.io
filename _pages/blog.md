---
layout: default
permalink: /blog/
title: writing
nav: true
nav_order: 4
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 6
  sort_field: date
  sort_reverse: true
  trail:
    before: 1
    after: 3
---

<style>
  :root {
    --global-theme-color: #0f5257;
    --global-hover-color: #0b3c40;
  }
  html[data-theme="dark"] {
    --global-theme-color: #2dd4bf;
    --global-hover-color: #5eead4;
  }
</style>

<div class="post">
  <div class="header-bar">
    <h1>{{ site.blog_name }}</h1>
    <h2>{{ site.blog_description }}</h2>
  </div>

  <ul class="post-list">
    {% assign postlist = paginator.posts | default: site.posts %}
    {% for post in postlist %}
      <li>
        <h3>
          <a class="post-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
        </h3>
        <p>{{ post.description }}</p>
        <p class="post-meta">
          {{ post.date | date: '%B %d, %Y' }}
          {% if post.categories.size > 0 %}
            &nbsp;&middot;&nbsp; {{ post.categories | join: ', ' }}
          {% endif %}
        </p>
      </li>
    {% endfor %}
  </ul>
</div>
