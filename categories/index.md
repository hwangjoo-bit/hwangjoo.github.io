---
layout: page
title: Categories
eyebrow: Topics
description: "Browse notes by subject area."
permalink: /categories/
---

<div class="category-grid page-grid">
  {% for category in site.data.categories %}
    <a class="category-card accent-{{ category.accent }}" href="{{ '/categories/' | append: category.slug | append: '/' | relative_url }}">
      <span>{{ category.title }}</span>
      <p>{{ category.description }}</p>
    </a>
  {% endfor %}
</div>
