---
title: Team
nav:
  order: 3
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Team

The astroparticle physics group at the Institute of Nuclear and Particle Physics (INPP), NCSR "Demokritos", brings together senior researchers, technical staff and BSc, MSc and PhD students. The group combines detector instrumentation, data analysis and machine learning to study cosmic neutrinos with KM3NeT, and neutrino interactions and properties with ANNIE and Hyper-Kamiokande.

{% include section.html %}

## Researchers

{% include list.html data="members" component="portrait" filter="role == 'pi' or role == 'researcher'" %}
{% include section.html background="images/background.jpg" dark=true %}

## PhD Candidates

{% include list.html data="members" component="portrait" filter="role == 'phd'" %}
{% include section.html background="images/background.jpg" dark=true %}
## Students

{% include list.html data="members" component="portrait" filter="role == 'BSc'" %}
{% include list.html data="members" component="portrait" filter="role == 'MSc'" %}
{% include section.html background="images/background.jpg" dark=true %}

## Alumni

{% capture content %}

{% include figure.html image="images/photo.jpg" %}
{% include figure.html image="images/photo.jpg" %}
{% include figure.html image="images/photo.jpg" %}

{% endcapture %}

{% include grid.html style="square" content=content %}

