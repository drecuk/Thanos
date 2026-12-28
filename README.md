![Thanos project logo](assets/thanos-logo.png)

# Thanos: AI-Assisted Transient Object Removal for Digital Heritage

**Research software in development · Future release**

Thanos is a research project by [Professor Eugene Ch’ng](https://drecuk.github.io/) that tackles a persistent bottleneck in large-scale cultural heritage digitisation: visitors and other transient occlusions in photos captured at busy heritage sites. When thousands of images are contributed by non-specialists or extracted from unframed 360° footage, manually identifying and masking these distractions is impractical.

The aim is to make community-led 3D digitisation more scalable by preparing imperfect photographic collections for structure-from-motion, photogrammetry, Gaussian splatting and immersive visualisation, while protecting the heritage subject itself.

## Research foundation

The project builds on the following published work:

**Ch’ng, E. (2026). [Analysis of Multi-Modal Semantic Masking, Inpainting for 3D Reconstruction and Visualisation of Heritage Sites](https://doi.org/10.2312/gch.20261065).** *Eurographics Workshop on Graphics and Cultural Heritage (GCH 2026).* The Eurographics Association.

This exploratory study investigates how vision-language reasoning and spatial constraints can isolate temporary occlusions with less manual effort. It compares multimodal captioning, keyword extraction and inpainting approaches in uncontrolled heritage imagery.

### Mass photogrammetry and crowdsourcing

- Ch’ng, E., Cai, S., Zhang, T. E., & Leow, F.-T. (2019). [Crowdsourcing 3D cultural heritage: best practice for mass photogrammetry](https://doi.org/10.1108/JCHMSD-03-2018-0018). *Journal of Cultural Heritage Management and Sustainable Development*, 9(1), 24–42.
- Cheng, D., & Ch’ng, E. (2023). [Harnessing Collective Differences in Crowdsourcing Behaviour for Mass Photogrammetry of 3D Cultural Heritage](https://doi.org/10.1145/3569090). *ACM Journal on Computing and Cultural Heritage*, 16(1).
- Ch’ng, E. (2023). [Engaging institutions in crowdsourcing close-range photogrammetry models of urban cultural heritage](https://doi.org/10.1108/JCHMSD-07-2022-0107). *Journal of Cultural Heritage Management and Sustainable Development*.

Together, these studies develop the foundations for participatory image capture, collaborative digitisation and the scalable creation of digital heritage resources.

## The Thanos workflow

1. **Image collection:** photographs or extracted views from large, uncontrolled capture sequences.
2. **Detection and verification:** the current research prototype combines an object detector (RT-DETRv2) and vision-language verification (Qwen2.5-VL) to distinguish people from enduring heritage features.
3. **Segmentation:** SAM2.1 constructs candidate masks; a human reviews them before approving removal.
4. **Inpainting:** SimpleLaMa fills approved regions; original photographs remain unchanged.
5. **Reconstruction:** the processed images can be evaluated as input to photogrammetry or other 3D reconstruction workflows.

A locally running Streamlit interface on NVIDIA DGX Spark supports batch mask generation, review and provenance tracking. The current prototype is designed for supervised use. Unattended removal, preservation of material surfaces and reconstruction quality remain subjects of validation.

## Scope and responsible use

Thanos supports public engagement, education, interactive visualisation, preliminary documentation and community-led digitisation. It is not a substitute for conservation-grade metric recording. Inpainted areas are model-generated estimates, not observations of the original surface. Source images should be retained and generated edits documented.

## Future release

This repository is a project information and publication page. Software, model configurations, datasets and installation instructions are not yet publicly released. Release details will be announced here following further validation and preparation.

For updates, see [the research portfolio](https://drecuk.github.io/).
