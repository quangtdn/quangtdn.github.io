---
permalink: /research/
title: "Research"
author_profile: true
---

<div class="research-page" markdown="1">

Large-scale heterogeneous systems form the backbone of modern society—from wireless infrastructure and data centers to edge devices and scientific sensors. The rapid advancement of underlying technologies, coupled with the stringent requirements of data-intensive applications, calls for new algorithmic developments to support emerging Next-Generation (NextG) systems.

My research develops *algorithmic foundations for decision-making and computation across all layers of modern computing and communication ecosystems*, comprising three main directions:

<ol class="research-pillars">
  <li><strong class="research-pillar research-pillar--nextg">Architectural Design and Optimal Control for NextG Networks</strong>, including 5G/6G systems, software-defined networks (SDN), and multi-infrastructure sharing;</li>
  <li><strong class="research-pillar research-pillar--ai">Artificial Intelligence (AI) for Science and Sustainable Computing</strong>, with a focus on data-driven modeling of CO<sub>2</sub> dynamics and reduction of carbon footprints in large-scale computing systems;</li>
  <li><strong class="research-pillar research-pillar--ml">Optimization for Machine Learning (ML) Applications</strong> deployed in modern computing and networking systems.</li>
</ol>

These interdisciplinary research endeavors advance the core pillars of large-scale modern systems. In particular, such exemplary systems increasingly rely on distributed SDN management operating over 5G/6G-integrated communication networks that interconnect diverse components—including edge devices, sensors, and computing systems—to enable intelligent, sustainable, and adaptive operation at scale.

<div class="research-overview" role="figure" aria-labelledby="research-overview-caption">
  {% include research-overview.svg %}
  <p id="research-overview-caption" class="research-overview__caption">Research overview. Citation tags link directly to the corresponding publication pages. On smaller screens, scroll horizontally to explore the full figure.</p>
</div>

## Architecture and Optimal Control for Next-Generation Networks
{: .research-heading .research-heading--nextg }

Classical optimal network control algorithms were often tailored to traditional architectures and relied on simplified assumptions about network requirements and conditions. However, the emergence of large-scale NextG networks with new architectures and stringent performance demands has rendered many conventional approaches to network management ineffective for real-world deployment. My first research direction focuses on developing algorithms that align with modern network architectures, are capable of handling complex and dynamic environments, and remain robust even in the presence of strategic behaviors.

Current themes include:

- <strong class="research-theme research-theme--nextg">Distributed wireless software-defined networking:</strong> Control architectures and throughput-optimal algorithms for efficient routing, scheduling, and controller coordination across distributed wireless SDN domains. [[TON '25]](https://doi.org/10.1109/TON.2025.3560605), [[Allerton '24]](https://doi.org/10.1109/Allerton63246.2024.10735302), [[IFIP '24]](https://dl.ifip.org/db/conf/networking/networking2024/1570991802.pdf), [[MILCOM '22]](https://doi.org/10.1109/MILCOM55135.2022.10017713).
- <strong class="research-theme research-theme--nextg">QoS-aware network control:</strong> A unified QoS framework supporting heterogeneous application requirements—including throughput, delay, delivery ratio, and deadline constraints—alongside adaptive, throughput-optimal control algorithms for wireless networks operating under nonstationarity and partial observability. [[TON '25]](https://arxiv.org/abs/2509.01694), [[MobiHoc '25]](https://doi.org/10.1145/3704413.3764414), [[TON '24]](https://doi.org/10.1109/TNET.2023.3307684), [[MobiHoc '23]](https://doi.org/10.1145/3565287.3610258).
- <strong class="research-theme research-theme--nextg">Strategic queueing systems:</strong> Incentive-aware control and resource allocation for queueing networks with self-interested users. [[POMACS '26]](https://dl.acm.org/doi/abs/10.1145/3788103).

## AI for Science and Sustainable Computing
{: .research-heading .research-heading--ai }

Massive data processing from data centers and large AI models has led to a surge in energy consumption and global CO2 emissions, thereby raising concerns about the environmental impact and contribution to climate change. Efficient CO2 prediction helps addressing issues of climate change by providing data for policy decisions and allowing for better tracking of trends. Moreover, alternative computing methodologies that reduce energy consumption and carbon footprint are central to sustainable computing. My second research direction focuses on efficient modeling of CO2 dynamics and mitigation of computing wastage.

Current themes include:

- <strong class="research-theme research-theme--ai">Machine learning for scientific time series:</strong> End-to-end data pipelines and deep-learning models for detecting and predicting rain-induced carbon dioxide pulses from global sensor data, together with Transformer models using correlated attention to capture instantaneous and lagged dependencies across environmental variables. [[Nature Geoscience '25]](https://doi.org/10.1038/s41561-025-01754-9), [[ICASSP '25]](https://doi.org/10.1109/ICASSP49660.2025.10889540).
- <strong class="research-theme research-theme--ai">Fault-tolerant scientific computing:</strong> Coded-computing methods for resilient QR factorization and linear-system solving in high-performance computing systems. [[SISC '26]](https://arxiv.org/abs/2311.11943), [[ISIT '20]](https://doi.org/10.1109/ISIT44484.2020.9173985), [[RIVF '20]](https://doi.org/10.1109/RIVF48685.2020.9140785).

## Optimization for Machine Learning
{: .research-heading .research-heading--ml }

ML applications are deployed either independently or mutually at different layers in the application level of modern computing ecosystems. My third research direction focuses on optimizing various aspects of these ML applications, ranging from theoretical algorithms for metric computation to secure and efficient learning in distributed systems.

Current themes include:

- <strong class="research-theme research-theme--ml">Computational optimal transport:</strong> Fast, scalable algorithms for robust, unbalanced, and partial transport that handle noisy, incomplete, and imbalanced data, with applications ranging from transfer learning and computer vision to point-cloud registration. [[AAAI '24]](https://ojs.aaai.org/index.php/AAAI/article/view/28648), [[JMLR '23]](https://www.jmlr.org/papers/v24/22-1158.html), [[NeurIPS '21]](https://proceedings.neurips.cc/paper_files/paper/2021/hash/b80ba73857eed2a36dc7640e2310055a-Abstract.html).
- <strong class="research-theme research-theme--ml">Efficient and secure distributed learning:</strong> Scalable training methods for federated learning and foundation-model adaptation, including secure federated XGBoost and few-shot action recognition. [[ICASSP '25]](https://research.ibm.com/publications/foundation-model-and-temporal-priors-guided-transductive-few-shot-action-recognition), [[ICASSP '23]](https://research.ibm.com/publications/scalable-and-secure-federated-xgboost).

</div>
