---
layout: page
permalink: /repositories/
title: repositories
description: Official open-source implementations of my research.
nav: true
nav_order: 4
---

## Open-source Implementations

{% if site.data.repositories.github_repos %}

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo.liquid repository=repo %}
  {% endfor %}
</div>
{% endif %}
