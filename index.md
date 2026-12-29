---
---

{% include section.html %}

<div style="text-align: center; margin: 2rem 0;"> <img src="images/icon.png" alt="Astroparticle Physics Group logo" style="max-width: 180px; width: 100%;"> </div>

We are the Astroparticle Physics group at the Institute of Nuclear and Particle Physics (INPP), NCSR "Demokritos", Athens. We search for cosmic neutrinos with the KM3NeT deep-sea telescopes in the Mediterranean, study neutrino interactions with ANNIE at Fermilab and Hyper-Kamiokande in Japan, and develop the machine-learning, statistical and instrumentation methods that turn faint detector signals into physics results.

{% include section.html %}

## Highlights

{% capture text %}

Neutrino astronomy in the deep sea, faint-signal detection with optical and acoustic sensors, and machine-learning and statistical methods with quantified uncertainties.

{%
  include button.html
  link="research"
  text="Explore our research"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/research.jpg"
  link="research"
  title="Our Research"
  text=text
%}

{% capture text %}

Open-source software, ML-based reconstruction tools and the DOMLab, where we integrate and test deep-sea optical modules, with applications beyond neutrino physics.

{%
  include button.html
  link="projects"
  text="Browse our projects"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/root2data.jpg"
  link="projects"
  title="Our Projects"
  flip=true
  text=text
%}

{% capture text %}

Open BSc, MSc and PhD topics in neutrino physics, machine learning and instrumentation, alongside our ongoing and completed theses.

{%
  include button.html
  link="theses"
  text="Find a thesis topic"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/theses.jpg"
  link="theses"
  title="Theses"
  text=text
%}

{% capture text %}

Senior researchers, technical staff and students working across KM3NeT, ANNIE and Hyper-Kamiokande.

{%
  include button.html
  link="team"
  text="Meet our team"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/team.jpg"
  link="team"
  title="Our Team"
  flip=true
  text=text
%}

{% include section.html %}

## Recent results

{% include list.html data="citations" component="citation" style="rich" filter="group == 'featured'" %}

{% include section.html %}

## Areas of expertise

- **Detector instrumentation and testing** — DOMLab integration and calibration of deep-sea optical modules, pressure testing to 600 bar (for deep-sea and other high-pressure applications), automated photomultiplier characterisation
- **Machine learning for large-scale data** — graph and deep neural network reconstruction, per-event uncertainty estimation, explainability
- **Acoustic and environmental sensing** — autonomous hydrophone networks,  data reduction, real-time source identification
- **Open-source tools** — [ROOT2Data](https://github.com/appINPP/root2data) for ML-ready conversion of detector data and [SpecCluster](https://doi.org/10.5281/zenodo.17579433) for spectral clustering, examples of our ML methods transferable beyond neutrino physics

{% include section.html %}

## Track record

| Project | Funder | Our role | Period |
|---|---|---|---|
| ISEO, Messinia environmental observatory (MIS 5060255) | Peloponnese Region, NSRF 2014-2020 (EU co-financed) | Coordinator | 2021-2023 |
| KM3NeT | European research infrastructure (ESFRI) | Founding member | 2011 - Today |

{% include section.html %}

## Work with us

We welcome partnerships on joint funding proposals, including Horizon Europe, as well as collaborations on neutrino physics analyses, machine learning for optical and acoustic sensing, statistical methods and deep-sea instrumentation.

{%
  include button.html
  link="contact"
  text="Get in touch"
  icon="fa-regular fa-envelope"
%}
