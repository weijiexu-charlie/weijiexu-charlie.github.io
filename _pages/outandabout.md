---
layout: page
title: 南北东西路
permalink: /outandabout/
description: OUT AND ABOUT
nav: false
nav_order: 5
# display_categories: [work, fun]
horizontal: false
hide_title: true
flush_cover: true # cover image sits directly under the menu bar
essay: true   # use 汇文正楷 for Chinese text
---

<img src="{{ '/assets/img/Covers/outandabout.jpg' | relative_url }}" class="img-fluid rounded-0 cover-img cover-wide" alt="out and about" style="margin-bottom: 1rem;">


<!-- <br/> -->

<p align="justify">
所读诗词不多，却总有几句，时时念着，以下便是其一：
</p>

<p style="text-align: center;">
又是离歌，一阕长亭暮。<br/>
王孙去，萋萋无数，南北东西路。
</p>

<p align="justify" style="margin-bottom: 2.5rem;">
最爱收笔五个字，路通四方，南北东西，远行人已去，惟芳草萋萋，春风吹又生。想为这五个字写点什么，可词中所叙离别之凄凉，知交半零落之惆怅，还体会不出太多，生活也还是向前眺望的多，回首怀旧的少，若硬要写告别，未免矫揉造作。不过，对于每一天的日子，我的确是有些疏于记录了，于是单纯想借这五个字为题眼，为自己开辟一个空间，虽写不出什么鸿篇巨制，却好歹可以随意记录些所见所闻，所思所想。然而，将私密心思展示出来，是很需要勇气的，列位看官届时不要见笑。
</p>

<!-- <br/> -->

<hr class="rule-wide">

<!-- pages/projects.md -->
<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = site.projects | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>
