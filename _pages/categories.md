---
layout: page
title: Categories
---

{%- comment -%} Categories in order of their most recent post. {%- endcomment -%}
{%- assign cat_names = "" -%}
{%- for post in site.posts -%}
  {%- assign c = post.categories.first -%}
  {%- assign needle = "|" | append: c | append: "|" -%}
  {%- unless cat_names contains needle -%}{%- assign cat_names = cat_names | append: needle -%}{%- endunless -%}
{%- endfor -%}
{%- assign cat_names = cat_names | remove_first: "|" | split: "||" -%}
<ul class="c-category-list">
{%- for name in cat_names -%}
  {%- assign cname = name | remove: "|" -%}
  {%- assign cat = site.categories[cname] -%}
  {%- assign cat_page = site.category_pages | where: "category", cname | first -%}
  {%- assign latest = cat | first %}
  <li class="c-category-list__item" id="{{ cname }}">
    {%- if cat_page %}
    <h3 class="c-category-list__title"><a href="{{ cat_page.url | prepend: site.baseurl }}">{{ cat_page.title }}</a></h3>
    {%- if cat_page.description %}<p class="c-category-list__description">{{ cat_page.description }}</p>{% endif %}
    {%- else %}
    <h3 class="c-category-list__title">{{ cname | replace: "-", " " }}</h3>
    {%- endif %}
    <p class="c-category-list__meta">{{ cat.size }} {% if cat.size == 1 %}post{% else %}posts{% endif %} · latest: <a href="{{ latest.url | prepend: site.baseurl }}">{{ latest.title }}</a></p>
  </li>
{%- endfor %}
</ul>
