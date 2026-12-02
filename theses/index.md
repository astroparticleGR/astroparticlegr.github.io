---
title: Theses
nav:
  order: 4
  tooltip: Open topics, ongoing and completed theses
---

# {% include icon.html icon="fa-solid fa-graduation-cap" %}Theses

We supervise BSc, MSc and PhD theses in neutrino physics, machine learning, statistical methods and detector instrumentation. Students from physics, engineering and computer science are welcome. If a topic interests you, or you would like to propose your own, [get in touch]({{ "contact" | relative_url }}).

{% include section.html %}

## Open topics

{% include list.html data="theses" component="card" filter="status == 'open'" style="small" %}

{% include section.html %}

## Ongoing

{% assign levels = "PhD,MSc,BSc" | split: "," %}

{% for level in levels %}
{% assign items = site.data.theses | where: "status", "ongoing" | where: "level", level %}
{% if items.size > 0 %}
### {{ level }}

{% for t in items %}
- **{{ t.student }}** ({{ t.years }}): {% if t.link %}[*{{ t.title }}*]({{ t.link }}){% else %}*{{ t.title }}*{% endif %}
{% endfor %}
{% endif %}
{% endfor %}

{% include section.html %}

## Completed

{% for level in levels %}
{% assign items = site.data.theses | where: "status", "completed" | where: "level", level %}
{% if items.size > 0 %}
### {{ level }}

{% for t in items %}
- **{{ t.student }}** ({% if t.institution %}{{ t.institution }}, {% endif %}{{ t.years }}): {% if t.link %}[*{{ t.title }}*]({{ t.link }}){% else %}*{{ t.title }}*{% endif %}
{% endfor %}
{% endif %}
{% endfor %}
