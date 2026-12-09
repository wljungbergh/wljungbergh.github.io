---
title: Publications
permalink: /publications/
layout: page
excerpt: Papers and PhD thesis.
---

{% assign sorted = site.publications | sort: 'date' | reverse %}
{%- for pub in sorted -%}
{%- capture current_year -%}{{ pub.date | date: "%Y" }}{%- endcapture -%}
{%- unless current_year == previous_year -%}
<h2 class="pub-year">{{ current_year }}</h2>
{%- assign previous_year = current_year -%}
{%- endunless -%}
{% include publication_summary.html pub=pub %}
{%- endfor -%}
