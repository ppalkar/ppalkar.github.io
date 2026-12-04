---
layout: page
permalink: /teaching/
title: Teaching
description: Courses taught so far. 
nav: true
nav_order: 6
horizontal: false
---

{% comment %}
  This page is generated from the "teaching" list in assets/json/resume.json,
  the same list shown in the Teaching section of the CV, so add or edit
  courses and workshops there.
  - category "courses": one entry per academic year; its highlights are the
    course lines (HTML allowed, e.g. <em> and co-instructor links).
  - category "workshop": one entry per workshop or special module.
{% endcomment %}

{% assign teaching = site.data.resume.teaching %}
{% assign courses = teaching | where: "category", "courses" %}
{% assign workshops = teaching | where: "category", "workshop" %}

{% for year in courses %}
<h5 class="mt-4">{{ year.name | remove: "Courses, " }}</h5>
<ul>
  {% for item in year.highlights %}
  <li class="mb-2">{{ item }}</li>
  {% endfor %}
</ul>
{% endfor %}

{% if workshops.size > 0 %}
<h2 class="mt-5">Workshops/Special Modules</h2>
<ul>
  {% for w in workshops %}
    {% assign s = w.startDate | date: "%B %-d, %Y" %}
    {% if w.endDate and w.endDate != w.startDate %}
      {% assign sy = w.startDate | date: "%Y" %}{% assign ey = w.endDate | date: "%Y" %}
      {% assign sm = w.startDate | date: "%B" %}{% assign em = w.endDate | date: "%B" %}
      {% if sy == ey and sm == em %}
        {% capture when %}{{ w.startDate | date: "%B %-d" }}–{{ w.endDate | date: "%-d, %Y" }}{% endcapture %}
      {% else %}
        {% capture when %}{{ s }} – {{ w.endDate | date: "%B %-d, %Y" }}{% endcapture %}
      {% endif %}
    {% else %}
      {% assign when = s %}
    {% endif %}
  <li class="mb-3">
    <em>{{ w.name }}</em>, {{ w.summary }}, <strong>{{ when }}</strong>.
    {% for item in w.highlights %}<br>{{ item }}.{% endfor %}
  </li>
  {% endfor %}
</ul>
{% endif %}
