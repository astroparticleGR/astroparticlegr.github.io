---
---

{% include section.html %}

<div style="text-align: center; margin: 2rem 0;"> <img src="images/icon.png" alt="Astroparticle Physics Group logo" style="max-width: 180px; width: 100%;"> </div>

We are the Astroparticle Physics group at the Institute of Nuclear and Particle Physics (INPP), NCSR "Demokritos", Athens. We search for cosmic neutrinos with the KM3NeT deep-sea telescopes in the Mediterranean, study neutrino interactions with ANNIE at Fermilab and Hyper-Kamiokande in Japan, and develop the machine-learning, statistical and instrumentation methods that turn faint detector signals into physics results.

A founding group of the KM3NeT collaboration since 2005, we run the Digital Optical Modules Laboratory, which has integrated and calibrated hundreds of the telescope sensors. We also work at the Greek deep-sea site off Pylos on optical and acoustic sensing, from instrument to data analysis.

{% include section.html %}

## What we are working on

{% capture text %}

A neutrino of several hundred PeV reached KM3NeT/ARCA in 2023, the most energetic ever recorded. Which cosmic accelerators produce such particles, and what do they tell us about the extreme Universe?

{%
  include button.html
  link="research"
  text="Neutrino astronomy with KM3NeT"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/VHE_neutrino2025.jpg"
  link="research"
  title="Where do the highest-energy neutrinos come from?"
  text=text
%}

{% capture text %}

A graph neural network can reconstruct a particle's property, such as energy or direction, but a physics measurement needs more than a number. We work on per-event uncertainties, explainability and robustness to simulation-data differences, so that ML results can carry a systematic error budget.

{%
  include button.html
  link="research"
  text="ML with quantified uncertainty"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/gnn.jpg"
  link="research"
  title="Can a neural network be trusted with a physics measurement?"
  flip=true
  text=text
%}

{% capture text %}

Hydrophones on the sea floor record 10-20 GB per day each. We build autonomous instruments that reduce and classify that stream on board, from the acoustic signature of ultra-high-energy neutrinos to the soundscape that EU marine policy requires member states to monitor.

{%
  include button.html
  link="projects"
  text="Acoustic and environmental sensing"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% endcapture %}

{%
  include feature.html
  image="images/iseo.jpg"
  link="projects"
  title="What can we hear in the deep sea?"
  text=text
%}

{% capture text %}

Open BSc, MSc and PhD topics in neutrino physics, machine learning and instrumentation, alongside our ongoing and completed theses. Students here work on collaboration data from day one.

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
  title="Open topics for students"
  flip=true
  text=text
%}

{% include section.html %}

## Featured publications

{% include list.html data="citations" component="citation" style="rich" filter="group == 'highlight'" headings=false %}

{% include list.html data="citations" component="citation" style="rich" filter="group == 'featured'" headings=false %}

{%
  include button.html
  link="research"
  text="See all publications"
  icon="fa-solid fa-arrow-right"
  flip=true
  style="bare"
%}

{% include section.html %}

## By the numbers

- **Since 2005** — founding group of the KM3NeT collaboration
- **Hundreds** of Digital Optical Modules integrated and calibrated at DOMLab
- **600 bar** — pressure chamber for deep-sea component testing, well beyond the 3,500 m operating depth of KM3NeT/ARCA
- **3,500 m** operating depth of the sensors we analyse data from

{% include section.html %}

## Areas of expertise

- **Sensors instrumentation and testing** — Digital Optical Modules (DOM) Lab: integration and calibration of deep-sea optical modules, automated photomultiplier characterisation, pressure testing of deep-sea components in a chamber rated to 600 bar, also available for other high-pressure qualification work
- **Machine learning for large-scale data** — graph and deep neural network reconstruction, per-event uncertainty estimation, explainability
- **Acoustic and environmental sensing** — autonomous hydrophone networks, on-board data reduction, real-time source identification
- **Open-source tools** — [ROOT2Data](https://github.com/appINPP/root2data) for ML-ready conversion of detector data and [SpecCluster](https://doi.org/10.5281/zenodo.17579433) for spectral clustering of X-ray fluorescence data, examples of our ML methods transferable beyond neutrino physics

{% include section.html %}

## Work with us

We welcome partnerships on joint funding proposals, including Horizon Europe, as well as collaborations on neutrino physics analyses, machine learning for optical and acoustic sensing, statistical methods and deep-sea instrumentation.

Recent funded work includes ISEO, an environmental observatory in Messinia (Peloponnese Region, NSRF 2014-2020, MIS 5060255), where we coordinated the underwater acoustic component.

{%
  include button.html
  link="contact"
  text="Get in touch"
  icon="fa-regular fa-envelope"
%}
