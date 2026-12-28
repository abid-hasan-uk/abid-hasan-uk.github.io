---
layout: page
title: projects
permalink: /projects/
description: Applied research, ESG consulting briefs, and operational work from Bihar and Bristol.
nav: true
nav_order: 2
display_categories: [research-esg, operations-governance]
horizontal: false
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
  .projects h2.category {
    color: var(--global-text-color) !important;
    border-bottom: 1px solid var(--global-divider-color);
    text-align: left !important;
    padding-top: 0.5rem;
    padding-bottom: 0.4rem;
    margin-bottom: 1.25rem;
    font-size: 1.25rem;
    font-weight: 600;
  }
</style>

<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{% if category == "research-esg" %}ESG &amp; Human Rights Research{% else %}Operations, Safeguarding &amp; EHS{% endif %}</h2>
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
