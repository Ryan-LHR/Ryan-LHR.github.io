---
permalink: /
title: "Haoran Li"
excerpt: "PhD Candidate, AI & Software Engineering"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<span class='anchor' id='about-me'></span>

I am a Ph.D. candidate in Systems Engineering at Beihang University, advised by Prof. Shihai Wang. My research lies at the intersection of software engineering and trustworthy artificial intelligence, with a particular focus on software engineering for AI (SE4AI). Specifically, I am interested in the reliability, testing, and repair of deep neural networks. My goal is to improve the robustness and deployment reliability of AI systems through principled testing prioritization and model repair techniques.


# 🔥 News
- *2026.12*: &nbsp;🎉 Our preprint *From Self-Assessment to Reference Guidance: Test Input Prioritization for DNNs with Foundation Models (ReMaP)* is now available on **arXiv**!
- *2026.06*: &nbsp;🎉 Our paper on *When Ambiguity Meets Atypicality: Dual-Perspective Test Input Prioritization for DNNs (DuFP)* has been **directly accepted** by **ASE 2026** (115/1,236 reviewed submissions, top 9.3%)!
- *2025.09*: &nbsp;🎉 Our paper on *SMiR: Minimizing Side-Effects in Repairing Specific Misclassifications for Deep Neural Networks* has been accepted by **TOSEM**! This is the first TOSEM paper in our group!

# 📝 Publications 

## Representative Works

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TOSEM</div><img src='images/smir_workflow.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
[SMiR: Minimizing Side-Effects in Repairing Specific Misclassifications for Deep Neural Networks](https://dl.acm.org/doi/10.1145/3771545)


**Haoran Li**, Shihai Wang, Bin Liu, Tengfei Shi, Wentao Wu, Yu Liu

**TOSEM** (<span style="color:#d62728;"><strong>CCF-A</strong></span>, JCR-Q1)

<span class="paper-resources">
<span class="paper-link">
<a href="https://dl.acm.org/doi/pdf/10.1145/3771545"><strong>Paper</strong></a>
<a class="show_paper_citations" data-paper-title="SMiR: Minimizing Side-Effects in Repairing Specific Misclassifications for Deep Neural Networks" hidden><img class="citation-badge" alt="" height="20" decoding="async"></a>
</span> |
<span class="paper-code">
<a href="https://github.com/AnonymousSE4AI/SMiR"><strong>Code</strong></a>
<a class="repo-stars" href="https://github.com/AnonymousSE4AI/SMiR" aria-label="SMiR GitHub stars"><img src="https://img.shields.io/github/stars/AnonymousSE4AI/SMiR?style=social" alt="SMiR GitHub stars" height="20" loading="lazy" decoding="async"></a>
</span>
</span>


-  We propose **SMiR**, an effective repair framework for addressing specific misclassifications with marginal accuracy loss. Rather than patching the original model, our method localizes and recovers the distorted feature dimensions to mitigate their negative impact on the distinction between specific classes. Moreover, SMiR narrows the scope of repair to the filtered suspect set, protecting other well-trained decision boundaries from disturbance. On average, our approach repairs 27%-36.2% more specific misclassifications than the baselines, while introducing only 7.8%-70.9% as many new errors. Besides, SMiR maintains state-of-the-art performance on safety-critical datasets.


</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ASE-2026</div><img src='images/dufp_workflow.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
[When Ambiguity Meets Atypicality: Dual-Perspective Test Input Prioritization for DNNs](https://doi.org/10.1145/3832783.3834351)


**Haoran Li**, Shihai Wang, Bin Liu, Jialuo Chen, Wenjing Zhu, Yu Liu, Tengfei Shi, Shudi Guo;

**ASE-2026** (<span style="color:#d62728;"><strong>CCF-A</strong></span>)

<span class="paper-resources">
<span class="paper-link">
<a href="https://doi.org/10.1145/3832783.3834351"><strong>Paper</strong></a>
<a class="show_paper_citations" data-paper-title="When Ambiguity Meets Atypicality: Dual-Perspective Test Input Prioritization for DNNs" hidden><img class="citation-badge" alt="" height="20" decoding="async"></a>
</span> |
<span class="paper-code">
<a href="https://github.com/Ryan-LHR/DuFP"><strong>Code</strong></a>
<a class="repo-stars" href="https://github.com/Ryan-LHR/DuFP" aria-label="DuFP GitHub stars"><img src="https://img.shields.io/github/stars/Ryan-LHR/DuFP?style=social" alt="DuFP GitHub stars" height="20" loading="lazy" decoding="async"></a>
</span> |
<span class="paper-website">
<a href="https://ryan-lhr.github.io/DuFP/"><strong>Website</strong></a>
<a class="website-badge" href="https://ryan-lhr.github.io/DuFP/"><img src="{{ '/images/website-open.svg' | relative_url }}" alt="Open the DuFP website" width="57" height="20" decoding="async"></a>
</span>
</span>


-  We propose **DuFP** (Dual perspective Feature space Prioritization), a KNN density-based test input prioritization approach for DNNs that jointly incorporates inter-class and intra-class perspectives. Built upon class-conditional density estimation, DuFP characterizes prediction correctness through an ambiguity score and an atypicality score, then integrates them into a hybrid uncertainty score to guide prioritization. Extensive evaluations on image and text datasets under clean, corrupted, and adversarial scenarios show that DuFP effectively and efficiently prioritizes failure-inducing inputs and outperforms state-of-the-art approaches.


</div>
</div>



<span class='anchor' id='remap'></span>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv</div><a href="{{ '/images/remap_workflow.png' | relative_url }}" aria-label="View the ReMaP method overview"><img src="{{ '/images/remap_workflow.png' | relative_url }}" alt="Overview of ReMaP: reference geometry adaptation, uncertainty estimation, and reliability-guided fusion" width="100%" loading="lazy" decoding="async"></a></div></div>
<div class='paper-box-text' markdown="1">
[From Self-Assessment to Reference Guidance: Test Input Prioritization for DNNs with Foundation Models](https://arxiv.org/abs/2612.41989)

**Haoran Li**, Entong Liu, Shihai Wang, Jialuo Chen, Guiren Zhan, Wenjing Zhu, Jiahou Li, Lunjie Gao

**arXiv preprint, 2026**

<span class="paper-resources">
<span class="paper-link">
<a href="https://arxiv.org/abs/2612.41989"><strong>Paper</strong></a>
<a class="show_paper_citations" data-paper-title="From Self-Assessment to Reference Guidance: Test Input Prioritization for DNNs with Foundation Models" hidden><img class="citation-badge" alt="" height="20" decoding="async"></a>
</span> |
<span class="paper-code">
<a href="https://github.com/Ryan-LHR/ReMaP"><strong>Code</strong></a>
<a class="repo-stars" href="https://github.com/Ryan-LHR/ReMaP" aria-label="ReMaP GitHub stars"><img src="https://img.shields.io/github/stars/Ryan-LHR/ReMaP?style=social" alt="ReMaP GitHub stars" height="20" loading="lazy" decoding="async"></a>
</span> |
<span class="paper-website">
<a href="https://ryan-lhr.github.io/ReMaP/"><strong>Website</strong></a>
<a class="website-badge" href="https://ryan-lhr.github.io/ReMaP/"><img src="{{ '/images/website-open.svg' | relative_url }}" alt="Open the ReMaP website" width="57" height="20" decoding="async"></a>
</span>
</span>

- We propose **ReMaP**, a test input prioritization approach that uses a pretrained foundation model to complement the self-assessment of the model under test (DUT). ReMaP adapts the reference feature geometry to task-specific class distinctions at global and within-class levels, then combines uncertainty estimates from the DUT and reference spaces according to reference classification reliability. Across seven datasets spanning three modalities and nominal, corrupted, and adversarial scenarios, ReMaP achieves the highest APFD in 16 of 17 settings, with relative APFD improvements of 7.0%–54.8% over the strongest baselines. It also improves test input selection under fixed labeling budgets.

</div>
</div>

## All Publications

- [CRICO: A Certified Robustness Framework via Input-Dependent Covariance Optimization](https://openreview.net/forum?id=96YE0mCm3P). Shudi Guo, Bin Liu, Shihai Wang, Tengfei Shi, Yu Liu, **Haoran Li**. The 2026 Conference on Empirical Methods in Natural Language Processing (**EMNLP**, CCF-B), 2026. Accepted.

- [AARN3: A software defect prediction model using atomic association rule networks based on three distinct minimum support thresholds](https://doi.org/10.1109/OJCS.2026.3691543). Wentao Wu, Xinan Liu, Hong Du, Yiding Liu, Xingxin Li, **Haoran Li**, Suxin Mo, Huaibo Shen, Runzi Guo. IEEE Open Journal of the Computer Society (**IEEE OJCS**, ESCI), 2026.

- [A slice-level software vulnerability detection method based on hyperbolic gated graph neural network](https://journal.hep.com.cn/fcs/EN/10.1007/s11704-026-50989-1). Yu Liu, Bin Liu, Shihai Wang, Tengfei Shi, **Haoran Li**, Shudi Guo. Frontiers of Computer Science (**FCS**, CCF-B, JCR-Q1), 2026.

- [An intelligent design system for tailored metamaterial properties](https://www.sciencedirect.com/science/article/abs/pii/S0020740324006362). Jipeng Cui, Yaoyu Wang, Liangchi Zhang, **Haoran Li**. International Journal of Mechanical Sciences (**IJMS**, JCR-Q1), 2024

- [TSDTest: An Efficient Coverage Guided Two-Stage Testing for Deep Learning Systems](https://ieeexplore.ieee.org/document/10077070). **Haoran Li**, Shihai Wang, Tengfei Shi, Xinyue Fang, Jian Chen. 2022 IEEE 22nd International Conference on Software Quality, Reliability, and Security Companion (QRS-C 2022), 2022.

- [Generating Adversarial Samples Based on the Attack Robust Training Model](https://ieeexplore.ieee.org/abstract/document/10727083). Tengfei Shi, Shihai Wang, **Haoran Li**, Shudi Guo, Yu Liu. 2024 IEEE 24th International Conference on Software Quality, Reliability, and Security Companion (QRS-C 2024), 2024.

# 🎖 Honors and Awards
- *2020.12* National Scholarship (Top 1%)
- *2020.05* Zhangjiagang Municipal Government Scholarship (Top 2%)

# 📖 Educations
- *2022.09 – now*, Ph.D. Student, Beihang University, School of Reliability and Systems Engineering (BUAA: China, Beijing)
- *2021.09 – 2022.08*, Master, Beihang University, School of Reliability and Systems Engineering (BUAA: China, Beijing)
- *2017.09 – 2021.07*, Undergraduate (**1/58**), Nanjing Tech University (NJTech: China, Nanjing)

# 💬 Talks & Presentations
{: #talks-presentations}

<ul class="talks-list">
  <li>
    <time class="talk-date" datetime="2026-10">2026.10</time>
    <div class="talk-body">
      <p class="talk-heading"><strong>ASE 2026</strong></p>
      <p class="talk-description">Presented "When Ambiguity Meets Atypicality: Dual-Perspective Test Input Prioritization for DNNs" at ASE 2026 in Munich, Germany, and participated in the poster presentation.</p>
    </div>
    <a class="talk-poster" href="images/dufp-ase2026-poster.png" aria-label="View the DuFP poster presented at ASE 2026">
      <img src="images/dufp-ase2026-poster-preview.webp" alt="DuFP poster presented at ASE 2026" width="80" height="113" loading="lazy" decoding="async">
    </a>
  </li>
  <li class="talk-no-poster">
    <time class="talk-date" datetime="2022-12">2022.12</time>
    <div class="talk-body">
      <p class="talk-heading"><strong>QRS 2022</strong></p>
      <p class="talk-description">Presented "TSDTest: An Efficient Coverage Guided Two-Stage Testing for Deep Learning Systems" at QRS 2022 online.</p>
    </div>
  </li>
</ul>

# 💻 Internships
- *2026.07–2026.08*, [Huawei](https://www.huawei.com/en/) - AI Application Algorithm Engineer, 2012 Laboratories, China.

# <i class="fas fa-code" aria-hidden="true"></i> Open-Source Projects
{: #open-source-projects}

{% assign dnn_paper_browser = 'https://ryan-lhr.github.io/Awesome-DNN-Testing-And-Repair/' %}

<ul class="open-source-list">
  <li>
    <div class="project-heading">
      <div class="project-name">
        <a href="https://github.com/Ryan-LHR/Awesome-DNN-Testing-And-Repair"><strong>Awesome DNN Testing and Repair</strong></a>
        <span class="project-links">
          <a class="repo-stars" href="https://github.com/Ryan-LHR/Awesome-DNN-Testing-And-Repair" aria-label="Awesome DNN Testing and Repair GitHub stars"><img src="https://img.shields.io/github/stars/Ryan-LHR/Awesome-DNN-Testing-And-Repair?style=social" alt="Awesome DNN Testing and Repair GitHub stars" height="20" loading="lazy" decoding="async"></a>
          <a class="project-browse" href="{{ dnn_paper_browser }}"><i class="fas fa-globe" aria-hidden="true"></i> Browse Papers</a>
        </span>
      </div>
      <span class="project-kind">Research Resource</span>
    </div>
    <div class="project-body">
      <p>A curated reading list for deep neural network testing and repair, covering coverage metrics, test generation, test selection and prioritization, and model repair. Includes surveys and empirical studies, with publication details and links to available papers and code.</p>
      <a class="project-preview" href="{{ dnn_paper_browser }}">
        <img src="{{ '/images/dnn-paper-browser-preview.png' | relative_url }}" alt="Browse the DNN paper collection: website preview in light and dark themes" width="1000" height="748" loading="lazy" decoding="async">
      </a>
    </div>
  </li>
</ul>

<div class="github-activity" data-username="Ryan-LHR" data-fallback-url="{{ '/assets/data/github-activity.json' | relative_url }}" hidden>
  <div class="github-activity-summary">
    <strong>GitHub activity</strong>
    <span class="github-activity-total"></span>
    <span>contributions in the last year</span>
    <span class="github-activity-range"></span>
    <a href="https://github.com/Ryan-LHR">@Ryan-LHR <i class="fas fa-external-link-alt" aria-hidden="true"></i></a>
    <span class="github-activity-status" role="status"></span>
  </div>
  <div class="github-activity-chart">
    <div class="github-activity-calendar"></div>
    <div class="github-activity-legend" aria-hidden="true"><span>Less</span><i data-level="0"></i><i data-level="1"></i><i data-level="2"></i><i data-level="3"></i><i data-level="4"></i><span>More</span></div>
  </div>
</div>
