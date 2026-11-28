---
layout: about
title: about
permalink: /
hide_publication_date: true

profile:
  align: right
  image: prof_pic.jpg
  image_circular: true # crops the image to a circle

selected_papers: false # the publication list below is rendered inline, so it can sit between the sections
social: false # contact links are shown beside the introduction instead

announcements:
  enabled: false # enable once there is real news to report (see _news/)

latest_posts:
  enabled: false # no blog on this site
---

{% include site-extras.html %}

I am a Ph.D. student at the College of Computer Science and Artificial Intelligence, Fudan University. I received my undergraduate degree in Physics from ECUST. Inspired by the emergent intelligence of large language models, I transitioned to computer science for my Ph.D. My research interests lie in Brain-Inspired Computing and Intelligence.

I am still exploring the research questions I wish to pursue in the long term, and I would be
delighted to connect with researchers who share these interests and can offer guidance,
mentorship, or opportunities for collaboration.

Please feel free to contact me via email: hub24@m.fudan.edu.cn.

<div class="intro-contact" aria-label="Contact and profile links">
  <a class="intro-contact-link intro-contact-primary" href="mailto:hub24@m.fudan.edu.cn">
    <i class="fa-solid fa-envelope" aria-hidden="true"></i>
    Email
  </a>
  <a class="intro-contact-link" href="https://github.com/Blackhole-H" target="_blank" rel="noopener">
    <i class="fa-brands fa-github" aria-hidden="true"></i>
    GitHub
  </a>
  <a class="intro-contact-link" href="https://orcid.org/0009-0005-4274-7588" target="_blank" rel="noopener">
    <i class="ai ai-orcid" aria-hidden="true"></i>
    ORCID
  </a>
</div>

## Research Interests

<div class="research-card">
  <p>
    My research interests lie in <strong>Brain-Inspired Computing and Intelligence</strong>.
    Inspired by the remarkable efficiency and intelligence of biological brains, I aspire to
    develop AI systems that are not only computationally efficient but also capable of more
    flexible and adaptive intelligence.
  </p>
  <p>
    My previous research has focused on <strong>Spiking Neural Networks (SNNs)</strong>, where
    I explore novel neuron models and neural architectures to enhance their computational and
    representational capabilities.
  </p>
  <p>
    More recently, I have been extending my interests toward <strong>Embodied Intelligence</strong>,
    exploring how principles of biological intelligence can inspire new approaches to artificial
    intelligence.
  </p>
</div>

## Current Research

<div class="current-research-feature">
  <div class="current-research-copy">
    <h3>Cognitive Strategies for Long-Horizon Embodied Tasks</h3>
    <p>One direction of my brain-inspired research draws on cognitive strategies for solving
    long tasks. We developed <a href="https://blackhole-h.github.io/TEEM/" target="_blank" rel="noopener">TEEM</a>, a task-guided, goal-directed visual evidence memory module
    for temporal VLA models. A VLM first decomposes each task into subtasks and targets. During
    execution, motion and interaction events propose candidate observations, which TEEM filters
    by target quality and sparsity. Integrated through an existing temporal VLA memory interface,
    TEEM improves task success without model fine-tuning.</p>
  </div>
  <div class="current-research-media">
    {% include figure.liquid path="/assets/img/teem_method.png" class="current-research-image rounded z-depth-1" zoomable=true alt="TEEM overview showing task-guided evidence planning, event-driven candidate sampling, and integration with temporal VLA memory" %}
    <p class="figure-caption">TEEM combines task-guided evidence planning with event-driven visual evidence sampling.</p>
  </div>
</div>

<div class="current-research-feature">
  <div class="current-research-copy">
    <h3>Neural Circuit Principles for Agile Embodied Control</h3>
    <p>A second direction looks for more direct, circuit-level inspiration. I am exploring how
    neural circuits mapped in
    <a href="https://www.janelia.org/project-team/flyem/male-cns-connectome" target="_blank" rel="noopener">MaleCNS</a>
    support agile flight, and whether their sensorimotor computations can help quadruped
    robots learn rapid turning, obstacle avoidance, and recovery.</p>
  </div>
  <div class="current-research-media">
    {% include figure.liquid path="/assets/img/malecns_quadruped.png" class="current-research-image rounded z-depth-1" zoomable=true alt="Conceptual research pipeline from MaleCNS flight-related circuits through fly-body simulation to quadruped learning for turning, obstacle avoidance, and recovery" %}
    <p class="figure-caption">Exploring sensorimotor computation from fly neural circuits to quadruped learning.</p>
  </div>
</div>

## Selected Publications

{% include publication-groups.liquid selected_only=true %}
