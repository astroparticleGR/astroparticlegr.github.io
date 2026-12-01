---
title: Team
nav:
  order: 3
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Team

The astroparticle physics group at the Institute of Nuclear and Particle Physics (INPP), NCSR "Demokritos", brings together senior researchers, technical staff and BSc, MSc and PhD students. The group combines detector instrumentation, data analysis and machine learning to study cosmic neutrinos with KM3NeT, and neutrino interactions and properties with ANNIE and Hyper-Kamiokande.

{% include section.html %}

Researchers

{% include list.html data="members" component="portrait" filter="role == 'pi'" %}
{% include list.html data="members" component="portrait" filter="role != 'pi'" %}

{% include section.html background="images/background.jpg" dark=true %}

----------------
PhD Students
{% capture html %} {% include team-list.html group="current" role="phd" %} {% include team-list.html group="current" role="postdoc" %} {% endcapture %}

{% include centerer.html html=html %}

Students

{% capture html %} {% include team-list.html group="current" role="assist" %} {% include team-list.html group="current" role="intern" %} {% include team-list.html group="current" role="master" %} {% include team-list.html group="current" role="bachelor" %} {% endcapture %}

{% include centerer.html html=html %}

-----------------
Alumni

{% capture html %} {% include team-list.html group="alum" %} {% endcapture %}

{% include centerer.html html=html %}

<!---
{% include section.html %}

{% capture content %}

{% include figure.html image="images/photo.jpg" %}
{% include figure.html image="images/photo.jpg" %}
{% include figure.html image="images/photo.jpg" %}

{% endcapture %}

{% include grid.html style="square" content=content %}
--->
