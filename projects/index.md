---
title: Projects
nav:
  order: 2
  tooltip: Software, instrumentation and training
---

# {% include icon.html icon="fa-solid fa-wrench" %}Projects

From graph neural networks that reconstruct neutrino events, to open-source tools that make raw detector data ML-ready, to the integration and testing of deep-sea optical modules, our projects turn detector data into physics results, with applications beyond neutrino physics in imaging and sensing.

{% include tags.html tags="software, machine learning, instrumentation, environmental sensing, training" %}

{% include search-info.html %}

{% include section.html %}

## Featured

{% include list.html component="card" data="projects" filter="group == 'featured'" %}

{% include section.html %}

## More

{% include list.html component="card" data="projects" filter="!group" style="small" %}
