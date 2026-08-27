---
permalink: /research/
title: "Research"
author_profile: true
---

My research develops algorithmic foundations for decision-making and computation across modern computing and communication ecosystems. I work across system and application layers, connecting rigorous analysis with deployable architectures and real-world data.

<div class="research-overview" role="figure" aria-labelledby="research-overview-caption">
  {% include research-overview.svg %}
  <p id="research-overview-caption" class="research-overview__caption">Research overview. Citation tags link directly to the corresponding publication pages.</p>
</div>

## Architecture and optimal control for next-generation networks

Modern networks must support heterogeneous applications while operating under dynamic conditions, partial information, and increasingly distributed control architectures. I develop network-control methods that align with these practical constraints while retaining analytical guarantees.

Current themes include:

- **Distributed wireless software-defined networking:** Control architectures and throughput-optimal algorithms for distributed wireless SDN, including efficient scheduling and controller coordination.
- **Quality of service for infrastructure-sharing networks:** Tunable probabilistic guarantees for throughput, delay, delivery ratio, and deadline-constrained traffic.
- **Strategic queueing systems:** Game-theoretic extensions of stochastic network utility maximization for systems in which agents compete over shared infrastructure.
- **Learning-augmented network control:** Prediction-aware scheduling and robust control under imperfect or distribution-shifting channel and interference forecasts.

Representative venues include *IEEE/ACM Transactions on Networking*, *Proceedings of the ACM on Measurement and Analysis of Computing Systems*, ACM MobiHoc, IFIP Networking, IEEE Allerton, and IEEE MILCOM.

## AI for science and sustainable computing

Large-scale data processing and scientific computing create both new opportunities for discovery and growing demands for reliable, resource-efficient computation. I develop learning models and algorithms that support scientific applications while reducing waste from inaccurate models and system failures.

My work includes:

- **Data-driven modeling of carbon dynamics:** End-to-end pipelines and deep-learning models for detecting and predicting rain-induced carbon dioxide pulses from global sensor data.
- **Correlated attention for scientific time series:** Attention mechanisms designed to capture cross-feature dependencies among variables such as temperature, precipitation, and humidity.
- **Fault-tolerant scientific computing:** Coded-computing methods for resilient QR factorization and linear-system solving in high-performance computing systems.

This work has appeared in *Nature Geoscience*, IEEE ICASSP, IEEE ISIT, and work accepted to the *SIAM Journal on Scientific Computing*.

## Optimization for machine learning

My third research direction develops efficient optimization methods for machine-learning applications deployed across modern computing systems.

Key topics include:

- **Computational optimal transport:** Algorithms for robust, unbalanced, and partial optimal transport, with applications to transfer learning, computer vision, and point-cloud registration.
- **Efficient and secure distributed learning:** Scalable training methods for federated learning and foundation-model adaptation, including secure federated XGBoost and few-shot action recognition.

This work has appeared in the *Journal of Machine Learning Research*, NeurIPS, AAAI, and IEEE ICASSP.

## Future directions

I am interested in combining stochastic network control, optimization, and machine learning to build adaptive systems that remain reliable under prediction errors and changing deployment conditions. Near-term directions include channel and interference prediction, prediction-aware scheduling, and distributionally robust control informed by optimal transport.
