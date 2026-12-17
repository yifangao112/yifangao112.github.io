---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# 🧑‍🎓 About me
I'm a Ph.D student at School of Biomedical Engineering, University of Science and Technology of China. I'm also pursuing my doctoral studies at the Shanghai Innovation Institute (上海创智学院) through a joint program, advised by Prof. [Xiaosong Wang](https://scholar.google.com/citations?user=c66GnOEAAAAJ&hl=en), Prof. [Xin Gao](http://sibet.cas.cn/sourcedb/zw/yjdw/yjy/201306/t20130621_3879548.html), and Prof. [Weiran Huang](https://mifa.sjtu.edu.cn/~weiranhuang/). Prior to this, I obtained my bachelor's degree in biomedical engineering from Northeastern University in 2022. My research focuses on large language models (LLMs) and AI agents for scientific discovery.

In addition to my academic pursuits, I have a keen interest in sports and game data analysis. I maintain [PAGE](https://ieeexplore.ieee.org/abstract/document/10123061), a large-scale annotated database of professional Go games. I am also the developer of DeepKylin, an AlphaZero-like AI agent for Gomoku. It won the [National Computer Game Tournament](http://computergames.caai.cn/) in both 2020 and 2021.

# 🔥 News
- *2026.12*: &nbsp;🎉🎉 Two papers are accepted at **ICLR 2027**.
- *2026.12*: &nbsp;🎉🎉 Two papers are accepted at **AAAI 2027**.
- *2026.08*: &nbsp;🎉🎉 One paper is accepted to **EMNLP 2026**.
- *2026.06*: &nbsp;🎉🎉 Three papers are accepted at **MICCAI 2026**.
- *2026.04*: &nbsp;🎉🎉 Released **Camyla**, an autonomous research pipeline for medical image segmentation.
- *2026.01*: &nbsp;🎉🎉 Our work is accepted at **Medical Image Analysis** (IF=14.0).
- *2025.06*: &nbsp;🎉🎉 Three papers are accepted at **MICCAI 2025**.
- *2025.01*: &nbsp;🎉🎉 Our work is accepted at **International Journal of Surgery** (IF=12.5).
- *2024.11*: &nbsp;🎉🎉 Received the **Shenyang Natural Science Academic Achievement** (First Prize, First Student Contributor), 2024.
- *2024.06*: &nbsp;🎉🎉 Two papers are accepted at **MICCAI 2024**! 
- *2023.12*: &nbsp;🎉🎉 Our work is accepted at **IEEE Transactions on Games** (IF=2.3).

# 📖 Education
- 2024 - present, Ph.D. in Artificial Intelligence, Shanghai Innovation Institute, Shanghai, China 
- 2024 - present, Ph.D. in Biomedical Engineering, University of Science and Technology of China, Hefei, China 
- 2022 - 2024, M.Sc. in Biomedical Engineering, University of Science and Technology of China, Hefei, China 
- 2018 - 2022, B.E. in Biomedical Engineering, Northeastern University, Shenyang, China. 

# 💼 Internships
- 2026.08 - 2026.11, Applied Scientist Intern, Ant Group. Worked on LLM agents and autoresearch.

# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='images/caes.png' alt="CAES experiment selection and budget feedback" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

CAES: Cost-Aware Experiment Selection via Online Shadow Prices for Autonomous Research

**Yifan Gao**<sup title="Equal contribution">#</sup>, Haoyue Li<sup title="Equal contribution">#</sup>, Feng Yuan, Xiuqi Li, Xu Xu<sup title="Corresponding author">✉</sup>, Weiran Huang<sup title="Corresponding author">✉</sup>

**ICLR 2027** [OpenReview](https://openreview.net/forum?id=QIfIKZ1qGX)

- Research agents can spend their compute budget before the most promising experiments arrive. CAES adjusts the price of compute as the budget changes, helping agents decide which experiments to skip, test briefly, or run in full. Across three benchmarks, CAES came closer to the result of running every experiment in 419 of 520 comparisons against ten baselines.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='images/alphaclick.png' alt="AlphaClick training and Monte Carlo tree search for corrective clicks" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

AlphaClick: Scaling Interactive Medical Image Segmentation at Test-time via Monte Carlo Tree Search

**Yifan Gao**<sup title="Equal contribution">#</sup>, Xu Xu<sup title="Equal contribution">#</sup>, Feng Yuan<sup title="Equal contribution">#</sup>, Haoyue Li, Xu Zhang, Chong Fu, Xin Gao

**ICLR 2027** [OpenReview](https://openreview.net/forum?id=jsXr3lFB0R)

- A click that improves a segmentation mask immediately may leave errors that are hard to fix later. AlphaClick uses Monte Carlo tree search to simulate several sequences of corrective clicks before choosing the next one. Across 80 medical imaging datasets, it reached a Dice score of 0.69 after ten clicks, compared with 0.43 for the strongest automatic prompting baseline.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027</div><img src='images/token-learnability.png' alt="Token learnability and teacher uncertainty in on-policy distillation" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

On the Coupling of Token Learnability and Calibration in On-Policy Distillation

**Yifan Gao**, Xu Xu

**AAAI 2027**

- On-policy distillation can improve reasoning while leaving models overconfident. We show that tokens with greater learning value tend to have more uncertain teacher predictions, and use this relationship to select supervision. This preserves reasoning accuracy while improving confidence calibration on mathematical reasoning datasets.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027</div><img src='images/fisat3.png' alt="FiSAT3 medical segmentation framework with paired test-time learners" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

FiSAT³: Fitted-State Agreement in Test-Time Training for Medical Image Segmentation

**Yifan Gao**, Haoyue Li, Leyi Yu, Xu Xu

**AAAI 2027**

- A single test-time learner can miss small structures and thin boundaries in medical images. FiSAT³ splits feature channels between two learners and brings their outputs into agreement, using their disagreement to identify uncertain regions. Across nine 2D and 3D benchmarks, it achieves the best average segmentation and boundary scores on both benchmark suites and flags likely errors in a single forward pass.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2026</div><img src='images/reig.png' alt="REIG validation-aware discovery workflow" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

When Surprise Is Not Enough: Validation-Aware Rewards for LLM-Guided Scientific Discovery

**Yifan Gao**, Haoyue Li, Yuan Feng, Xin Gao

**EMNLP 2026**

- LLM-based scientific discovery agents often reward surprising results, even when they arise from noise or data leakage. To prioritize reliable findings, we introduce REIG, which uses resampling and statistical validation to guide further experiments. Under the same experimental budget, REIG finds more valid discoveries and fewer false findings than surprise-based rewards.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MICCAI 2026</div><img src='images/dinounet.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Dino U-Net: Exploiting High-Fidelity Dense Features from Foundation Models for Medical Image Segmentation](https://arxiv.org/abs/2508.20909)

**Yifan Gao**, Haoyue Li, Feng Yuan, Xiaosong Wang, Xin Gao

**MICCAI 2026** [**Project**](https://github.com/yifangao112/DinoUNet)

- Dino U-Net exploits high-fidelity dense features from the DINOv3 foundation model for medical image segmentation. It features a fidelity-aware projection module to preserve feature quality, achieving state-of-the-art performance and scalability across diverse medical imaging datasets.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/camyla.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Camyla: Scaling Autonomous Research in Medical Image Segmentation](https://arxiv.org/abs/2604.10696)

**Yifan Gao**, Haoyue Li, Feng Yuan, Xin Gao, Weiran Huang, Xiaosong Wang

**arXiv 2026** [**Project**](https://github.com/yifangao112/Camyla) [**arXiv**](https://arxiv.org/abs/2604.10696)

- Camyla is an autonomous research pipeline for medical image segmentation that takes a dataset in and produces complete research manuscripts end-to-end. It combines literature-grounded idea generation, QWBE-based experiment search, OpenHands-driven code execution, and automated paper writing, outperforming strong per-dataset baselines on 24 of 31 CamylaBench datasets.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MedIA 2025</div><img src='images/cianet.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[CIA-Net: Cross-modality Interaction and Aggregation Network for Ovarian Tumor Segmentation from Multi-modal MRI](https://www.sciencedirect.com/science/article/abs/pii/S1361841525004530)

**Yifan Gao**, Yong’ai Li, Xin Gao

**Medical Image Analysis** [**Project**](https://www.sciencedirect.com/science/article/abs/pii/S1361841525004530)

- This paper proposes CIA-Net, a novel hybrid architecture for ovarian tumor segmentation that treats T2-weighted MRI as the primary modality while selectively integrating complementary features from minor modalities to reduce noise and redundancy.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MICCAI 2025</div><img src='images/safeclick.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[SafeClick: Error-Tolerant Interactive Segmentation of Any Medical Volumes via Hierarchical Expert Consensus](https://link.springer.com/chapter/10.1007/978-3-032-04965-0_46)

**Yifan Gao#**, Jiaxi Sheng#, Wenbin Wu, Haoyue Li, Yaoxian Dong, Chaoyang Ge, Feng Yuan, Xin Gao

**MICCAI 2025** [**Project**](https://github.com/yifangao112/SafeClick)

- SafeClick is an error-tolerant interactive segmentation approach that uses hierarchical expert consensus to handle imperfect user prompts. As a plug-and-play module compatible with foundation models like SAM 2, it significantly improves segmentation accuracy and robustness across 15 public datasets.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MICCAI 2025</div><img src='images/caaseg.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A Composite Alignment-Aware Framework for Myocardial Lesion Segmentation in Multi-sequence CMR Images](https://link.springer.com/chapter/10.1007/978-3-032-04927-8_1)

**Yifan Gao**, Shaohao Rui, Haoyang Su, Jinyi Xiang, Lianming Wu, Xiaosong Wang

**MICCAI 2025** [**Project**](https://github.com/yifangao112/CAA-Seg)

- CAA-Seg addresses spatial misalignment and intensity variations in multi-sequence CMR images through selective slice alignment and hierarchical feature alignment. It achieves superior performance in myocardial lesion segmentation, particularly for myocardial infarction, on a large-scale dataset.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IJS 2024</div><img src='images/larynxllm.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Multimodal Large Language Models Address Clinical Queries in Laryngeal Cancer Surgery: A Comparative Evaluation of Image Interpretation Across Different Models](https://pubmed.ncbi.nlm.nih.gov/39869389/)

Bingyu Liang#, **Yifan Gao#**, Taibao Wang, Lei Zhang, Qin Wang

**International Journal of Surgery** [**Project**](https://pubmed.ncbi.nlm.nih.gov/39869389/)

- Six multimodal large language models (MLLMs) were evaluated across 6 image types, 169 images, and 1084 open-ended clinical questions in laryngeal cancer surgery. Advanced MLLMs demonstrate high accuracy (up to 79.43%) in interpreting diverse image modalities, with commercial models outperforming open-source alternatives.
 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MICCAI 2024</div><img src='images/desam.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DeSAM: Decoupled Segment Anything Model for Generalizable Medical Image Segmentation](https://link.springer.com/chapter/10.1007/978-3-031-72390-2_48)

**Yifan Gao**, Wei Xia, Dingdu Hu, Wenkui Wang, Xin Gao

**MICCAI 2024** [**Project**](https://github.com/yifangao112/DeSAM)

- DeSAM addresses the performance degradation of SAM in automatic segmentation scenarios. By decoupling the mask generation process from prompts and introducing prompt-relevant IoU and prompt-decoupled mask modules, DeSAM achieves state-of-the-art performance in two public datasets. 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">MICCAI 2024</div><img src='images/mbanet.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MBA-Net: SAM-driven Bidirectional Aggregation Network for Ovarian Tumor Segmentation](https://link.springer.com/chapter/10.1007/978-3-031-72120-5_41)

**Yifan Gao**, Wei Xia, Wenkui Wang, Xin Gao

**MICCAI 2024** [**Project**](https://link.springer.com/chapter/10.1007/978-3-031-72120-5_41)

- We developed MBA-Net, a novel architecture for ovarian tumor segmentation that integrates the Segment Anything Model (SAM) with domain-specific knowledge through bidirectional feature aggregation. MBA-Net demonstrates superior accuracy, robustness to tumor heterogeneity, and strong generalization capability across different clinical sites. 
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE ToG 2023</div><img src='images/page.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[The Professional Go Annotation Dataset](https://ieeexplore.ieee.org/document/10123061)

**Yifan Gao**, Danni Zhang, Haoyue Li

**IEEE Transactions on Games** [**Project**](https://github.com/yifangao112/PAGE)

- We present PAGE, the first large-scale dataset of professional Go games with extensive annotations. Spanning over 70 years, it contains 98,525 games played by 2,007 professional players. The dataset includes comprehensive game-level metadata and detailed in-game statistics generated by the KataGo engine, enabling advanced research in game analysis and AI. 
</div>
</div>

- [Predicting major adverse cardiovascular events from incomplete clinical data through interpretable multimodal AI system](https://www.nature.com/articles/s41746-026-03008-3), Shaohao Rui, Jinyi Xiang, Haoyang Su, **Yifan Gao**, Xingyu Chen, Tingxuan Yin, Lei Zhao, Xiaosong Wang, Lian-Ming Wu, **npj Digital Medicine**, 2026

- [FermatSyn: SAM2-Enhanced Bidirectional Mamba with Isotropic Spiral Scanning for Multi-Modal Medical Image Synthesis](https://link.springer.com/chapter/10.1007/978-3-032-38062-3_22), Feng Yuan, **Yifan Gao**, Haoyue Li, Xin Gao, **MICCAI 2026**

- [MedRAG-SCA: A Retrieval-Augmented Self-Correcting Agent for Clinically Compliant Cross-Modality MRI Synthesis](https://link.springer.com/chapter/10.1007/978-3-032-38189-7_26), Feng Yuan, **Yifan Gao**, Haoyue Li, Xin Gao, **MICCAI 2026**

- [ACDA: Anatomically constrained distribution alignment for robust medical image segmentation](https://doi.org/10.1016/j.knosys.2026.115749), **Yifan Gao**, Xiaosong Wang, Xin Gao, **Knowledge-Based Systems**, 2026

- [Prior-driven refinement network for small organ-at-risk segmentation in head and neck cancer](https://www.sciencedirect.com/science/article/abs/pii/S0952197625016070), Taibao Wang#, **Yifan Gao#**, Bingyu Liang, Qin Wang, **Engineering Applications of Artificial Intelligence**, 2025

- [An unsupervised anatomy-aware dual-constraint cascade network for lung computed tomography deformable image registration](https://www.sciencedirect.com/science/article/pii/S0952197625015507), Wenbin Wu, **Yifan Gao**, Xin Jin, Rui Zhang, Yuemei Pan, Xin Gao, **Engineering Applications of Artificial Intelligence**, 2025

- [EG-Net: An Edge-Guided Network for Rigid Registration of Laparoscopic Low-Overlap Point Clouds](https://ieeexplore.ieee.org/abstract/document/9619111), Wenbin Wu, **Yifan Gao**, Yixiu Wang, Jiayi Zhang, Yiming Zhao, Xin Gao, **MICCAI 2025**

- [An Anatomy-aware Framework for Automatic Segmentation of Parotid Tumor from Multimodal MRI](https://www.sciencedirect.com/science/article/abs/pii/S0010482523004651), **Yifan Gao#**, Yin Dai#, Fayu Liu, Weibing Chen, Lifu Shi, **Computers in Biology and Medicine**, 2023. [**Project**](https://github.com/yifangao112/PTNet)

- [PGD: A Large-scale Professional Go Dataset for Data-driven Analytics](https://ieeexplore.ieee.org/abstract/document/9893704), **Yifan Gao**, **IEEE Conference on Games**, 2022

- [Efficiently Mastering the Game of NoGo with Deep Reinforcement Learning Supported by Domain Knowledge](https://www.mdpi.com/2079-9292/10/13/1533), **Yifan Gao#**, Lezhou Wu#, **Electronics**, 2021

- [GomokuNet: A Novel UNet-style Network for Gomoku Zero Learning via Exploiting Positional Information and Multiscale Features](https://ieeexplore.ieee.org/abstract/document/9619111), **Yifan Gao**, Lezhou Wu, Haoyue Li, **IEEE Conference on Games**, 2021

- [TransMed: Transformers Advance Multi-modal Medical Image Classification](https://www.mdpi.com/2075-4418/11/8/1384), Yin Dai, **Yifan Gao**, Fayu Liu, **Diagnostics**, 2021 (This paper was the most cited article among 3,223 papers published in this journal in 2021, according to Web of Science)

# 🏆 Honors and Awards
- Shenyang Natural Science Academic Achievement Award (First Prize, First Student Contributor), 2024
- Academic Scholarship, University of Science and Technology of China, 2022-2024
- Excellence Scholarship, Northeastern University, 2022
- National Computer Game Tournament Champion, 2020-2021
- Academic Scholarship, Northeastern University, 2018-2021

# 💻 Services
Reviewer of:
- IEEE Transactions on Medical Imaging (TMI)
- International Journal of Surgery
- IEEE Journal of Biomedical and Health Informatics (JBHI)
- Medical Image Computing and Computer Assisted Intervention (MICCAI)
- International Journal of Imaging Systems and Technology (IMA)
- PeerJ Computer Science
- IEEE Access
- Applied Sciences
- IEEE Transactions on Radiation and Plasma Medical Sciences
- Advanced Engineering Informatics
- Frontiers in Medicine
- Cell Reports Medicine
- Journal of Clinical Medicine
- Biomedical Signal Processing and Control
- Computer Methods in Biomechanics and Biomedical Engineering: Imaging & Visualization
- Frontiers in Oncology
- Expert Systems With Applications

# 🏸 Hobbies
- Go (Weiqi): Certified as amateur 5 dan by Chinese Weiqi Association.
- In my spare time, I like playing badminton, tennis, and video games!
