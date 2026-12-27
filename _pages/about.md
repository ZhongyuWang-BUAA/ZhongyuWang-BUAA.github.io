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

> Pressure is a privilege.

Hi! I'm Zhongyu Wang, a final-year Ph.D. student of ***Laboratory of Intelligent Recognition and Image Processing*** at ***Beihang University***. I am supervised by Prof. [Di Huang](https://irip.buaa.edu.cn/dihuang/index.html). Previously, I obtained my B.Eng. degree from Beijing Forestry University, under the guidance of Prof. [Pengle Cheng](https://scholar.google.com/citations?hl=zh-CN&user=MN9OL4gAAAAJ).

<!-- My research interest includes Multi-modal Large Language Models, Multi-modal Agents, and Reinforcement Learning. -->
My research interests include multimodal agents and reinforcement learning, with a particular focus on their applications in RAG and advertising recommendation systems.

<!-- 
# 🔥 News
- **2026.4**: One paper got accepted to ACL 2026
- **2026.2**: Two papers got accepted to CVPR 2026
-->

# 📖 Education
- *2022.09 - present*, Ph.D. at Beihang University <img src="./images/buaa_1em.png" style="height: 1em; vertical-align: text-bottom; object-fit: contain;">, ***Laboratory of Intelligent Recognition and Image Processing*** <img src="./images/irip_1em.png" style="height: 1em; vertical-align: text-bottom; object-fit: contain;">.
- *2018.09 - 2022.07*, B.Eng. at Beijing Forestry University <img src="./images/bfu_1em.png" style="height: 1em; vertical-align: text-bottom; object-fit: contain;">, ***Laboratory of Intelligent Monitoring and Identification***. GPA: 96.36/100, Rank: 5/126.

# 💻 Internships
- *2026.04 - present*, Summer Intern, LLM Application Algorithm Engineer, Kuaishou <img src="../images/kuaishou.png" style="height: 1em; vertical-align: text-bottom; object-fit: contain;">, Beijing, China.
- *2025.03 - 2025.09*, LLM Research Intern, LLM Algorithm Engineer, TeleAI <img src="../images/teleai.png" style="height: 1em; vertical-align: text-bottom; object-fit: contain;">, Shanghai, China. Mentors: [Yabo Chen](https://scholar.google.com/citations?user=6aHx1rgAAAAJ&hl=zh-CN), [Haibin Huang](https://brotherhuang.github.io/)

# 📑 Technical Reports

<!-- MAPS -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Technical Report 2026</div><img src='../images/MAPS.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**MAPS: A Multi-Agent Personalized Script-Driven Video Advertising System Enhanced by Reinforcement Learning**

**Zhongyu Wang**, Chen Zuo, Qingxuan Sun, Jiayang Qiao, Qiuhao Qian, Songyan Cui, Guocheng Chen

**Kuaishou <img src="../images/kuaishou.png" style="height: 1em; vertical-align: text-bottom; object-fit: contain;"> Technical Report**

MAPS transforms video advertising from retrieval-based recommendation into personalized creative production, using script-driven video generation and a user feedback loop to produce and refine video ads that align with user preferences and faithfully convey product information.

[[**Paper**]](https://arxiv.org/abs/2610.25748)&nbsp;

</div>
</div>
<!-- MAPS -->

# 📝 Publications

## Main contributions
*Equal contribution

<!-- MDocRAG-RL -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL 2026</div><img src='../images/MDocRAG-RL.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**MDocRAG-RL: Empowering Multi-Modal Document RAG via Complex Visual Reasoning with Reinforcement Learning**

**Zhongyu Wang**

*The 64th Annual Meeting of the Association for Computational Linguistics (**ACL**), 2026*

[[**Paper**]](https://aclanthology.org/2026.findings-acl.420/)&nbsp;

</div>
</div>
<!-- MDocRAG-RL -->

<!-- MARS-RL -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src='../images/MARS-RL.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**MARS-RL: Enhancing Multi-Agent RAG Systems for Multi-Modal Documents via Strategic Reasoning with Reinforcement Learning**

**Zhongyu Wang**, Pengbo Liu

*The IEEE/CVF Conference on Computer Vision and Pattern Recognition (**CVPR**), 2026*

[[**Paper**]](https://openaccess.thecvf.com/content/CVPR2026F/html/Wang_MARS-RL_Enhancing_Multi-Agent_RAG_Systems_for_Multi-Modal_Documents_via_Strategic_CVPRF_2026_paper.html)&nbsp;

</div>
</div>
<!-- MARS-RL -->

<!-- GraMRAG -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='../images/GraMRAG.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**GraMRAG: Orchestrating Multi-Agent Multi-Step Reasoning via Graph Memory with Reinforcement Learning**

**Zhongyu Wang**

GraMRAG is a graph memory-guided multi-agent RAG framework that leverages **multimodal graph memory** and **Topology-Aware Policy Optimization (TAPO)** to coordinate agents for long-horizon retrieval and reasoning in complex multimodal scenarios.

[[**Paper**]](https://arxiv.org/abs/2609.14066)&nbsp;

</div>
</div>
<!-- GraMRAG -->

<!-- OneGoal -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='../images/OneGoal.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**OneGoal: Personalized Short Video Ad Creation Aligned with Business Goals**

Qingxuan Sun<sup>&#42;</sup>, Chen Zuo<sup>&#42;</sup>, **Zhongyu Wang**<sup>&#42;</sup>, Jiayang Qiao, Qiuhao Qian, Songyan Cui

OneGoal tailors short video ads to evolving audience preferences, combining business performance with fine-grained feedback on creative expressions to optimize personalized advertising strategies through reinforcement learning.

[[**Paper**]](https://arxiv.org/abs/2612.19085)&nbsp;

</div>
</div>
<!-- OneGoal -->

<!-- MagSwinDiff -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TIM 2026</div><img src='../images/MagSwinDiff.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**MagSwinDiff: A Denoising Network Based on Diffusion Model for Dynamic Triaxial Magnetic Moment Vector Measurement**

**Zhongyu Wang**, Min Zhang, Xiaoyu Li, Jianwei Sheng, Shushan Gao, Jianli Li, Huafeng Qin, Jixi Lu

*IEEE Transactions on Instrumentation and Measurement, 2026*

[[**Paper**]](https://ieeexplore.ieee.org/document/11726015)&nbsp;


</div>
</div>
<!-- MagSwinDiff -->

<!-- Dueling DTQN -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TIM 2025</div><img src='../images/Dueling_DTQN.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**Deep Reinforcement Learning-Assisted Triaxial Magnetic Moment Vector Measurement Using an Atomic Magnetometer**

**Zhongyu Wang**, Min Zhang, Xiaoyu Li, Jianwei Sheng, Shushan Gao, Huafeng Qin, Jixi Lu

*IEEE Transactions on Instrumentation and Measurement, 2025*

[[**Paper**]](https://ieeexplore.ieee.org/document/11131291)&nbsp;


</div>
</div>
<!-- Dueling DTQN -->

<!-- BO-LSTNet -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TIM 2025</div><img src='../images/BO-LSTNet.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**Neural Network-Assisted Magnetic Moment Measurement Using an Atomic Magnetometer**

**Zhongyu Wang**, Jixi Lu, Ziao Liu, Xiaoyu Li, Jianwei Sheng, Jianli Li

*IEEE Transactions on Instrumentation and Measurement, 2025*

[[**Paper**]](https://ieeexplore.ieee.org/document/10898051)&nbsp;


</div>
</div>
<!-- BO-LSTNet -->

## Participating contributions

<!-- SymphoMotion -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src='../images/SymphoMotion.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**SymphoMotion: Joint Control of Camera Motion and Object Dynamics for Coherent Video Generation**

Guiyu Zhang, Yabo Chen, Xunzhi Xiang, Junchao Huang, **Zhongyu Wang**, Li Jiang

*The IEEE/CVF Conference on Computer Vision and Pattern Recognition (**CVPR**), 2026*

[[**Paper**]](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_SymphoMotion_Joint_Control_of_Camera_Motion_and_Object_Dynamics_for_CVPR_2026_paper.html)&nbsp;
[[**Project**]](https://grenoble-zhang.github.io/SymphoMotion/)&nbsp;
[[**Code**]](https://github.com/grenoble-zhang/SymphoMotion/tree/main?tab=readme-ov-file)

</div>
</div>
<!-- SymphoMotion -->

<!-- MMPL -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2025</div><img src='../images/MMPL.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
**Macro-from-Micro Planning for High-Quality and Parallelized Autoregressive Long Video Generation**

Xunzhi Xiang, Yabo Chen, Guiyu Zhang, **Zhongyu Wang**, Zhe Gao, Quanming Xiang, Gonghu Shang, Junqi Liu, Haibin Huang, Yang Gao, Chi Zhang, Qi Fan, Xuelong Li

[[**Paper**]](https://arxiv.org/abs/2508.03334)&nbsp;
[[**Project**]](https://nju-xunzhixiang.github.io/Anchor-Forcing-Page/)&nbsp;
[[**Code**]](https://github.com/Tele-AI/MMPL)

</div>
</div>
<!-- MMPL -->

# 🎖 Honors and Awards
- First-Class Academic Scholarship for Ph.D. Students, Beihang University, 2025
- Second-Class Academic Scholarship for Ph.D. Students, Beihang University, 2023, 2024
- The First Prize of the 1st Undergraduate Physics Academic Competition of Beijing, 2020

# ✨ Hobbies
Consumer electronics; Running (5km PB: 20:45, 10km PB: 46:05, Half Marathon PB: 1:47:06).
