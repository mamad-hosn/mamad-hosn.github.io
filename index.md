---
layout: profile
title: Home
---

## About

Write a short introduction describing your current work
and research interests.

## CV

[View or download my CV]({{ '/assets/CV.pdf' | relative_url }})

## Contact

{% if site.email and site.email != '' %}
<p>Email: <a href="mailto:{{ site.email | escape }}">{{ site.email | escape }}</a></p>
{% endif %}

{% if site.phone and site.phone != '' %}
{% assign phone_number = site.phone | remove: ' ' | remove: '-' | remove: '(' | remove: ')' %}
<p>Phone: <a href="tel:{{ phone_number | escape }}">{{ site.phone | escape }}</a></p>
{% endif %}

[GitHub](https://github.com/mamad-hosn)
