---
layout: profile
title: Home
---

## About

I’m Mohammad Hosseini, a master’s student in Communication and Multimedia Engineering at FAU Erlangen–Nürnberg and a student research assistant at Fraunhofer IIS. My work focuses on wireless communications, non-terrestrial networks, and machine learning for communication systems. With a background in electrical engineering and statistics, I combine mathematical modeling, simulation, and practical experiments to understand and improve communication networks.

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
