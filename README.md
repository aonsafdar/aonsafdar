<!-- Cover -->
<p align="center">
  <img src="assets/banner.svg" alt="Aon Safdar · PhD Researcher in Computer Vision · Customising ViT tokenizers for medical imaging · Dublin to Thuwal" width="100%"/>
</p>

<p align="center">
  <a href="https://aonsafdar.com">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=900&color=14B8A6&center=true&vCenter=true&width=780&height=40&lines=Vision+Transformer+tokenization+for+medical+imaging;Axis-decoupled+%26+channel-primary+architectures;From+medical+scans+to+5G+sensing+%26+research+agents;UCD+Ireland+%C2%B7+KAUST+Saudi+Arabia+%C2%B7+CERTH+Greece" alt="Vision Transformer tokenization for medical imaging"/>
  </a>
</p>

<p align="center">
  <a href="https://aonsafdar.com"><img src="https://img.shields.io/badge/Website-0A2540?style=for-the-badge&logo=googlechrome&logoColor=2DD4BF" alt="Personal website"/></a>
  <a href="https://www.linkedin.com/in/aon-safdar-b7103a27b/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://scholar.google.com/citations?user=jQq5jDkAAAAJ"><img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Google Scholar"/></a>
  <a href="mailto:aon.safdar@ucdconnect.ie"><img src="https://img.shields.io/badge/Email-aon.safdar%40ucdconnect.ie-14B8A6?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

## 👋 About me

```json
{
  "name": "Aon Safdar",
  "role": "PhD Researcher in Computer Vision",
  "affiliations": [
    "UCD School of Computer Science, ML-Labs cohort 5, Research Ireland",
    "KAUST, research intern, Integrated Sensing and Communication",
    "CERTH, Thessaloniki, former research intern",
    "NUST Islamabad, former teaching faculty and MS programme coordinator"
  ],
  "supervisors": ["Dr Mohamed Saadeldin", "Dr Shen Wang"],
  "research": "Customising ViT tokenizers for improved performance in medical imaging",
  "keywords": [
    "Vision Transformers", "tokenization", "feature-axis attention",
    "medical image analysis", "foundation-model transfer", "research agents"
  ],
  "phd": "2023 to 2027, grant 18/CRT/6183",
  "currently": [
    "KAUST internship on passive cell-side 5G uplink sensing",
    "PhD work on how a Vision Transformer tokenizes medical images"
  ],
  "service": [
    "Organising Committee Member, METIS Workshop, MICCAI 2026",
    "Demonstrator, UCD School of Computer Science"
  ],
  "background": "Twelve years as an engineer in public service in Pakistan, then NUST Islamabad, then the UCD PhD"
}
```

---

## 🧭 Research map

Most Vision Transformers were built around natural photos, where object layout carries a lot of the signal. Medical images often lean on texture and feature relations instead.
My work lives in the **intersections** of four pillars: each dot below is a project, and the spark follows the PhD from early channel-aware models to axis-decoupled backbones, with neighbouring work on ocean colour and research agents.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/research-map-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="assets/research-map-light.svg"/>
    <img src="assets/research-map-light.svg" alt="Animated map: four overlapping research pillars with projects in their intersections" width="100%"/>
  </picture>
</p>

| | Paper | What it shows | Status |
|:-:|---|---|---|
| 🟢 | **[ADViT](https://aonsafdar.com/papers/advit/)** · axis-decoupled, channel-primary ViT | A full backbone that keeps spatial detail in depthwise convolutions and puts global mixing on the channel axis, without auxiliary modules. | [WACV 2027](https://aonsafdar.com/papers/advit/) · Algorithms track, paper 3483 · [code](https://github.com/aonsafdar/advit) |
| 🔴 | **[FAD-ViT](https://aonsafdar.com/papers/fad-vit/)** · feature-axis attention | Moving global attention onto the feature axis turns the same ImageNet pretraining into stronger transfer to medical imaging, especially on texture-heavy images such as ultrasound. | [ACCV 2026](https://arxiv.org/abs/2610.13012) · Osaka, poster P3-110 · [code](https://github.com/aonsafdar/FAD-ViT) |
| 🟣 | **[HABShield](https://aonsafdar.com/papers/habshield/)** · ocean-colour HAB detection | A benchmark that separates model scale, pretraining domain, and the input-channel interface in foundation-model transfer for harmful algal bloom detection. | [BRACIS 2026](https://doi.org/10.1007/978-3-032-39895-6_42) · [code](https://github.com/aonsafdar/HABShield) |
| 🟠 | **[ICA agent study](https://aonsafdar.com/papers/ica-autonomous-research/)** · language-model research agent | A language-model agent ran an open-ended vision-architecture project on its own for more than a hundred experiments. | [IEEE ICA 2026](https://attend.ieee.org/ica-2026/conference-program/) · oral, 16 Dec 2026 · [code](https://github.com/aonsafdar/ICA-AutonomousResearch) · [extended preprint](https://arxiv.org/abs/2608.01995) |
| 🔵 | **[AutoMLR signatures](https://aonsafdar.com/papers/automlr-behavioural-signatures/)** · agent behaviour | Behavioural signatures of that same kind of language-model agent in autonomous vision-architecture research. | [NeurIPS 2026 AutoMLR](https://automlr.com/papers/) · poster, 11 Dec 2026 · [code](https://github.com/aonsafdar/AutoMLR) |
| 🟢 | **[CoMViT](https://aonsafdar.com/papers/comvit/)** · compact medical backbone | An efficient Vision Transformer backbone for supervised classification in medical imaging. | [MICCAI 2025 MIRASOL](https://doi.org/10.1007/978-3-032-13654-1_16) · [arXiv](https://arxiv.org/abs/2510.27442) · [code](https://github.com/aonsafdar/CoMViT) |
| 🔴 | **[CAViT](https://aonsafdar.com/papers/cavit/)** · channel-aware ViT | Dynamic channel attention for feature fusion, in place of a static MLP inside the Transformer block. | [CVPR 2025 T4V](https://arxiv.org/abs/2602.05598) · extended paper at AICS 2025 · [code](https://github.com/aonsafdar/CAVit) |

Earlier papers on model-driven engineering, autonomous vehicle perception, and thermal infrared detection are on [Google Scholar](https://scholar.google.com/citations?user=jQq5jDkAAAAJ).

---

## 🗞️ Recent news

- **16 Dec 2026** · Oral presentation at **IEEE ICA 2026** in Kumamoto: [*Autonomous Vision-Architecture Research with a Language-Model Agent: A Longitudinal Case Study*](https://aonsafdar.com/papers/ica-autonomous-research/)
- **11 Dec 2026** · Poster at the **NeurIPS 2026** AutoMLR workshop in Sydney: [*Behavioural Signatures of a Language-Model Agent in Autonomous Vision-Architecture Research*](https://aonsafdar.com/papers/automlr-behavioural-signatures/)
- **Nov 2026** · Started a research internship at **KAUST** in Thuwal, on sensing with passive cell-side 5G uplink data
- **2026** · Organising Committee Member, **METIS Workshop** at **MICCAI 2026**, Strasbourg
- **Jul to Sep 2026** · Research intern at **CERTH** in Thessaloniki, on road crack segmentation for pathway condition assessment
- **2026** · **FAD-ViT** presented as poster P3-110 at **ACCV 2026** in Osaka: [*Learning Features, Not Layouts*](https://aonsafdar.com/papers/fad-vit/)
- **2026** · **HABShield** at **BRACIS 2026**: [*Disentangling Scale, Domain, and Channel Interface in Foundation Model Transfer for Ocean-Color HAB Detection*](https://aonsafdar.com/papers/habshield/)
- **2027** · **ADViT** at **WACV 2027**, Algorithms track, paper 3483: [*A Case for Axis-Decoupled, Channel-Primary Vision Transformers without Auxiliary Modules*](https://aonsafdar.com/papers/advit/)
- **2025** · **CAViT** at the Transformers for Vision workshop, **CVPR 2025**, with an extended paper at **AICS 2025**
- **2025** · **CoMViT** at the MIRASOL workshop, **MICCAI 2025**

---

## 💬 Let's talk about

`ViT tokenization` · `medical image analysis` · `efficient vision backbones` · `5G ISAC` · `language-model research agents`

> Papers, interactive pages, and contact details also live on [aonsafdar.com](https://aonsafdar.com). Happy to talk about medical imaging, Vision Transformers, or AI agents doing research.

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aonsafdar/aonsafdar/output/snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aonsafdar/aonsafdar/output/snake-light.svg"/>
    <img alt="Snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/aonsafdar/aonsafdar/output/snake-light.svg"/>
  </picture>
</p>
