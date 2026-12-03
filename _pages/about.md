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

# 👋 About Me
Welcome to my academic homepage! I am **Laibin Chang (常来宾)**, currently an Associate Professor at the School of Computer and Artificial Intelligence, Zhengzhou University (ZZU), where I work closely with Prof. [Mingliang Xu (徐明亮)](https://www7.zzu.edu.cn/csai/info/1234/2497.htm). I received my Ph.D. degree in Software Engineering from the School of Computer Science, Wuhan University (WHU), where I was affiliated with the [SIGMA Lab](https://sigma.whu.edu.cn/index.htm), supervised by Prof. [Bo Du (杜博)](https://cs.whu.edu.cn/info/1019/2892.htm) and Prof.[Chang Xu (徐畅)](http://changxu.xyz/). Before that, I received my M.Eng. degree in Information and Communication Engineering and my B.Eng. degree in Electronic Information Engineering from China University of Petroleum (East China). During this period, I was advised by Assoc. Prof. [Huajun Song (宋华军)](https://ocean.upc.edu.cn/2019/1110/c15435a225005/page.htm) and Prof. [Peng Ren (任鹏)](https://ocean.upc.edu.cn/2019/1113/c15435a225590/page.htm).

---

### 🔍 Research Interests
My research focuses on **Computer Vision** and **Intelligent Information Processing**, with a particular emphasis on challenging low-quality and complex environments. My work aims to bridge the gap between low-level image restoration and high-level semantic perception through cross-task coupled optimization.

* **Low-level Vision:** Underwater image restoration/enhancement, low-light enhancement, and adverse weather removal.
* **Perception & Segmentation:** Underwater salient object detection (USOD) and camouflaged object detection (COD).
* **Multimodal Learning:** Cross-modal feature fusion and prompt-based segmentation.

### 🤝 Collaboration
I actively collaborate with [Kui Jiang](https://homepage.hit.edu.cn/jiangkui), [Yunke Wang](https://yunke-wang.github.io/), [Xu Zhang](https://house-yuyu.github.io/), [Weidong Zhang](https://xxgcxy.hist.edu.cn/info/1478/8956.htm), and other researchers in the community. 

I am open to collaboration and welcome inquiries from anyone interested in my research. Please feel free to contact me via Email or WeChat.

### 📞 Contact
* **Email:** [changlb666@whu.edu.cn](mailto:changlb666@whu.edu.cn)
* **WeChat（微信）:** `changlb666`

---

<!--
# 🔥 News
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2022.02*: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
-->

# 📝 Publications 
<!--
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2016</div><img src='images/500x300.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[**Deep Residual Learning for Image Recognition**](https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf)

**Kaiming He**, Xiangyu Zhang, Shaoqing Ren, Jian Sun

[**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
</div>
</div>
-->
1. **Laibin Chang**, Shaodong Wang, Yunke Wang, Xu Zhang, Kui Jiang, Yi Xiao, Chang Xu, and Bo Du. UniV2D: Bridging Visual Restoration and Semantic Perception for Underwater Salient Object Detection. AAAI Conference on Artificial Intelligence **(AAAI)**, 2027. **<font color="#888888">(CCF A)</font>**
<!--[[Paper]](https://laibinchang.github.io/) [[Code]](https://laibinchang.github.io/)-->

2. **Laibin Chang**, Yunke Wang, Jiaxing Huang, Longxiang Deng, Bo Du, and Chang Xu. Marine Saliency Segmenter: Object-Focused Conditional Diffusion with Region-Level Semantic Knowledge Distillation. IEEE Transactions on Image Processing **(TIP)**, 2026. **<font color="#888888">(CCF A, Core A*, IF=15.3)</font>**
<!--[[Paper]](https://ieeexplore.ieee.org/abstract/document/11551835) [[Code]](https://github.com/LaibinChang/DiffMSS.git)-->

3. **Laibin Chang**, Yunke Wang, Bo Du, and Chang Xu. Color Correction Meets Cross-Spectral Refinement: A Distribution-Aware Diffusion for Underwater Image Restoration. IEEE Transactions on Multimedia **(TMM)**, 2025. **<font color="#888888">(CCF A, Core A*, IF=9.9)</font>**
<!--[[Paper]](https://ieeexplore.ieee.org/abstract/document/11353942) [[Code]](https://github.com/LaibinChang/DiffColor.git)-->

4. **Laibin Chang**, Yunke Wang, Longxiang Deng, Bo Du, and Chang Xu. WaterDiffusion: Learning a Prior-involved Unrolling Diffusion for Joint Underwater Saliency Detection and Visual Restoration. AAAI Conference on Artificial Intelligence **(AAAI)**, 2025. **<font color="#888888">(CCF A*)</font>**
<!--[[Paper]](https://ojs.aaai.org/index.php/AAAI/article/view/32196) [[Code]](https://github.com/LaibinChang/WaterDiffusion.git)-->

5. **Laibin Chang**, Yunke Wang, Bo Du, and Chang Xu. Rectangling and enhancing underwater stitched image via content-aware warping and perception balancing. Neural Networks **(NN)** 2024. **<font color="#888888">(CCF B, Core A*, IF=7.2)</font>**
<!--[[Paper]](https://www.sciencedirect.com/science/article/pii/S0893608024007330) [[Code]](https://laibinchang.github.io)-->

6. **Laibin Chang**, Huajun Song, Mingjie Li, and Ming Xiang. UIDEF: A real-world underwater image dataset and a color-contrast complementary image enhancement framework. ISPRS Journal of Photogrammetry and Remote Sensing **(ISPRS)**, 2023. **<font color="#888888">(Core A*, IF=12.9)</font>**
<!--[[Paper]](https://www.sciencedirect.com/science/article/pii/S0924271623000138) [[Code]](https://github.com/LaibinChang/UIDEF.git)-->

7. Huajun Song, **Laibin Chang***, Hao Wang, and Peng Ren. Dual-model: Revised imaging network and visual perception correction for underwater image enhancement. Engineering Applications of Artificial Intelligence **(EAAI)**, 2023. **<font color="#888888">(Core A*, IF=9.0)</font>**
<!--[[Paper]](https://www.sciencedirect.com/science/article/pii/S0952197623009156) [[Code]](https://laibinchang.github.io)-->

8. Huajun Song, **Laibin Chang**, Ziwei Chen, and Peng Ren. Enhancement-Registration-Homogenization (ERH): A comprehensive underwater visual reconstruction paradigm. IEEE Transactions on Pattern Analysis and Machine Intelligence **(TPAMI)**, 2022. **<font color="#888888">(CCF A, Core A*, IF=20.4)</font>**
<!--[[Paper]](https://ieeexplore.ieee.org/abstract/document/9490352) [[Code]](https://github.com/LaibinChang/Enhancement-Registration-Homogenization.git)-->

9. Yufan Wang#, **Laibin Chang**#, and Bo Du. Alignment Beyond Language: Risk-Aware Satellite Video Tracking With a Prompt-Conditioned Foundation Model. IEEE Transactions on Dependable and Secure Computing **(TDSC)**, 2026. **<font color="#888888">(CCF A, Core A*, IF=6.8)</font>**
<!--[[Paper]]( ) [[Code]]( )-->

10. Yan Luo, **Laibin Chang**, Zefan Feng, Yi'ang Chen, Kui Jiang, and Zhengguo Li. State-Isolated Vision Mamba via Update-Tendency Routing for Underwater Image Enhancement. AAAI Conference on Artificial Intelligence **(AAAI)**, 2027. **<font color="#888888">(CCF A*)</font>**
<!--[[Paper]]( ) [[Code]]( )-->

11. Xu Zhang, Xuhui Cao, Kangzhe Yuan, **Laibin Chang**, Yichu Xu, Shi Chen, Huan Zhang, and Yong Chen. Degradation-Guided Underwater Image Restoration with Task-Oriented Latent Control. AAAI Conference on Artificial Intelligence **(AAAI)**, 2027. **<font color="#888888">(CCF A*)</font>**
<!--[[Paper]]( ) [[Code]]( )-->

12. Hao Wang, Dexuan Zhao, Yi Xiao, Tingting Zheng, **Laibin Chang**, and Kui Jiang. CFI-MEF: Causal Factor Intervention for Multi-Exposure Image Fusion. AAAI Conference on Artificial Intelligence **(AAAI)**, 2027. **<font color="#888888">(CCF A*)</font>**
<!--[[Paper]]( ) [[Code]]( )-->

13. Yi'ang Chen, Han Li, **Laibin Chang**, Hui Liu, Kui Jiang, and Junjun Jiang. Selective Generative Restoration for Video Deraining via Uncertainty-Aware Diffusion. IEEE Transactions on Multimedia **(TMM)**, 2026. **<font color="#888888">(CCF A, Core A*, IF=9.9)</font>**
<!--[[Paper]]( ) [[Code]]( )-->

14.	Ziqi Wang, Xu Zhang, **Laibin Chang**, Shi Chen, Jiaqi Ma, and Huan Zhang. InterLight: Leveraging Intrinsic Illumination Priors for Low-Light Image Enhancement. International Joint Conferences on Artificial Intelligence, **(IJCAI)**, 2026. **<font color="#888888">(CCF B)</font>**
<!--[[Paper]]( ) [[Code]]( )-->

15.	Hao Wang, Shixin Sun, **Laibin Chang**, Huanyu Li, Wenwen Zhang, Alejandro C Frery, and Peng Ren. INSPIRATION: A reinforcement learning-based human visual perception-driven image enhancement paradigm for underwater scenes. Engineering Applications of Artificial Intelligence **(EAAI)**, 2024. **<font color="#888888">(Core A*, IF=9.0)</font>**<!--[[Paper]]( ) [[Code]]( )-->

16.	Hang Sun, Zhiming Luo, Dong Ren, Bo Du, **Laibin Chang**, and Jun Wan. Unsupervised multi-branch network with high-frequency enhancement for image dehazing. Pattern Recognition, **(PR)**, 2024. **<font color="#888888">(CCF B, Core A*, IF=9.1)</font>**<!--[[Paper]]( ) [[Code]]( )-->

17. **Laibin Chang**, Yunke Wang, Xu Zhang, Kui Jiang, Chang Xu, and Bo Du. SADA-IR: Learning Semantic-Adaptive and Degradation-Aware Priors for Multi-Weather Image Restoration. 2025. (Under Review)

# 🏆 Honors and Awards
- *2026.06* Outstanding Graduate, Wuhan University.（武汉大学优秀毕业生）
- *2025.10* National Scholarship for Doctoral Students, Ministry of Education. （博士研究生国家奖学金）
- *2025.10* Outstanding Graduate Student, Wuhan University.（武汉大学优秀研究生）
- *2024.11* Outstanding Master's Thesis, Shandong Province.（山东省优秀硕士学位论文）
- *2023.06* Outstanding Graduate, Shandong Province.（山东省优秀硕士毕业生）
- *2022.12* Graduate Innovation Achievement Award, Shandong Province.（山东省研究生学术创新奖）
- *2022.03* Outstanding Student, Shandong Province.（山东省优秀学生）
- *2021.10* National Scholarship for Master's Students, Ministry of Education. （硕士研究生国家奖学金）
- *2020.06* Outstanding Undergraduate Graduate, Shandong Province.（山东省优秀本科毕业生）
- *2019.08* First Prize of National Electronic Design Competition.（全国电子设计竞赛一等奖）
- ...

# 📖 Educations
- *2023.09 – 2026.06*, Ph.D. in Computer Science, Wuhan University (WHU), Wuhan, China.
- *2020.09 – 2023.06*, M.S. in Information and Communication Engineering, China University of Petroleum (UPC), Qingdao, China.
- *2016.09 – 2020.06*, B.S. in Electronic Information Engineering, China University of Petroleum (UPC), Qingdao, China.

# 💬 Academic Service
- *Conference Reviewer*: CVPR 2026/2025, ICCV 2025, AAAI 2026/2025, ACM MM 2026/2025, ECCV 2026, NeurIPS 2025.
- *Journal Reviewer*: TPAMI, IJCV, TIP, TMM, TCSVT, TGRS, ISPRS PR, NN, Neurocomputing, etc.

<div style="width: 600px; margin: auto;">
<script type='text/javascript' id='mapmyvisitors' src='https://mapmyvisitors.com/map.js?cl=ffffff&w=a&t=tt&d=bKPD5_Pz0iTFR8Ouc2uEyUusaz4tA1n_39-GpZ2ON2s'></script>
</div>



