---
permalink: /research/
title: "Research"
author_profile: true
---

My research develops algorithmic foundations for decision-making and computation across modern computing and communication ecosystems. I work across system and application layers, connecting rigorous analysis with deployable architectures and real-world data.

<div class="research-overview" role="figure" aria-labelledby="research-overview-caption">
  {% include research-overview.svg %}
  <p id="research-overview-caption" class="research-overview__caption">Research overview. Citation tags link directly to the corresponding publication pages. On smaller screens, scroll horizontally to explore the full figure.</p>
</div>

## Architecture and optimal control for next-generation networks

Classical optimal network control algorithms were often tailored to traditional architectures and relied on simplified assumptions about network requirements and conditions. However, the emergence of large-scale NextG networks with new architectures and stringent performance demands has rendered many conventional approaches to network management ineffective for real-world deployment. My first research direction focuses on developing algorithms that align with modern network architectures, are capable of handling complex and dynamic environments, and remain robust even in the presence of strategic behaviors.

Current themes include:

- **Distributed wireless software-defined networking:** Control architectures and throughput-optimal algorithms for distributed wireless SDN, including efficient scheduling and controller coordination.
- **Quality of service for infrastructure-sharing networks:** Tunable probabilistic guarantees for throughput, delay, delivery ratio, and deadline-constrained traffic.
- **Strategic queueing systems:** Game-theoretic extensions of stochastic network utility maximization for systems in which agents compete over shared infrastructure.
- **Learning-augmented network control:** Prediction-aware scheduling and robust control under imperfect or distribution-shifting channel and interference forecasts.

Representative venues include *IEEE/ACM Transactions on Networking*, *Proceedings of the ACM on Measurement and Analysis of Computing Systems*, ACM MobiHoc, IFIP Networking, IEEE Allerton, and IEEE MILCOM.

## AI for science and sustainable computing

Massive data processing from data centers and large AI models has led to a surge in energy consumption and global CO2 emissions, thereby raising concerns about the environmental impact and contribution to climate change. Efficient CO2 prediction helps addressing issues of climate change by providing data for policy decisions and allowing for better tracking of trends. Moreover, alternative computing methodologies that reduce energy consumption and carbon footprint are central to sustainable computing. My second research direction focuses on efficient modeling of CO2 dynamics and mitigation of computing wastage.

Current themes include:

- **Data-driven modeling of carbon dynamics:** End-to-end pipelines and deep-learning models for detecting and predicting rain-induced carbon dioxide pulses from global sensor data.
- **Correlated attention for scientific time series:** Attention mechanisms designed to capture cross-feature dependencies among variables such as temperature, precipitation, and humidity.
- **Fault-tolerant scientific computing:** Coded-computing methods for resilient QR factorization and linear-system solving in high-performance computing systems.

This work has appeared in *Nature Geoscience*, IEEE ICASSP, IEEE ISIT, and work accepted to the *SIAM Journal on Scientific Computing*.

## Optimization for machine learning

ML applications are deployed either independently or mutually at different layers in the application level of modern computing ecosystems. My third research direction focuses on optimizing various aspects of these ML applications, ranging from theoretical algorithms for metric computation to secure and efficient learning in distributed systems.

Current themes include:

- **Computational optimal transport:** Algorithms for robust, unbalanced, and partial optimal transport, with applications to transfer learning, computer vision, and point-cloud registration.
- **Efficient and secure distributed learning:** Scalable training methods for federated learning and foundation-model adaptation, including secure federated XGBoost and few-shot action recognition.

This work has appeared in the *Journal of Machine Learning Research*, NeurIPS, AAAI, and IEEE ICASSP.

## Future directions

I am interested in combining stochastic network control, optimization, and machine learning to build adaptive systems that remain reliable under prediction errors and changing deployment conditions. Near-term directions include channel and interference prediction, prediction-aware scheduling, and distributionally robust control informed by optimal transport.
