---
layout: page
title: projects
permalink: /projects/
description: Visual archive of applied research, UK ESG evaluations, public-health operations, and safeguarding work.
nav: true
nav_order: 2
display_categories: [research-esg, operations-governance]
horizontal: false
---

<style>
  .projects h2.category {
    color: var(--global-text-color) !important;
    border-bottom: 1px solid var(--global-divider-color);
    text-align: left !important;
    padding-top: 0.5rem;
    padding-bottom: 0.45rem;
    margin-bottom: 1.4rem;
    font-size: 1.3rem;
    font-weight: 600;
  }
  .projects .card img {
    aspect-ratio: 16 / 9;
    object-fit: cover;
  }
</style>

<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{% if category == "research-esg" %}ESG &amp; Human Rights Research{% else %}Human Development, Safeguarding &amp; EHS{% endif %}</h2>
  </a>
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endfor %}
{% endif %}
</div>
