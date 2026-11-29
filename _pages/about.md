---
permalink: /
title: "Yunzhong Hou"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a tenure-track professor in the School of Computer Science and Technology at [Beijing Institute of Technology](https://cs.bit.edu.cn/szdw/jsml2/sjkxyzsgcyjs2/db3378b81f2e47568dc4fbeb37ab3e54.htm), where I joined in February 2026. My research focuses on **spatial intelligence** and **embodied intelligence**. I study how AI systems can understand and reason about 3D environments, and use that understanding to choose what to observe or how to move. My recent work spans spatial reasoning, viewpoint recommendation, and drone navigation and videography.

Previously, I was a research fellow at the Australian National University (ANU), where I also completed my PhD in 2023. I received my bachelor's degree in electronic engineering from Tsinghua University in 2018.

[Email](mailto:yunzhong.hou@bit.edu.cn) · [CV]({{ '/files/cv.pdf' | relative_url }}) · [Google Scholar](https://scholar.google.com/citations?user=pFD8DoIAAAAJ)

## PhD opportunities / 招生
{: #opportunities }

我在北京理工大学计算机学院招收对空间智能和具身智能感兴趣的博士生，也欢迎硕士生和有意保研的本科生联系。感兴趣的同学请将个人简历、成绩单和一段简短的研究兴趣说明发至 [yunzhong.hou@bit.edu.cn](mailto:yunzhong.hou@bit.edu.cn)。如有相关论文、项目或代码，欢迎附上链接。
{: lang="zh-CN" }

Prospective PhD students are welcome to email me a CV, transcript, and a short note on the research questions they would like to pursue. Links to relevant papers, projects, or code are welcome.

## Selected research
{: #research }

{% assign featured_papers = site.data.research | where_exp: 'paper', 'paper.featured' | sort: 'featured' %}
{% for paper in featured_papers %}
{% include research-entry.html paper=paper featured=true %}
{% endfor %}

[All publications →]({{ '/publications/' | relative_url }})

## News

- **September 2026.** ViewRec3D and ProtoVis-Nav were accepted as posters to NeurIPS 2026. Congrats Guangyuan and Chengzhi!
- **June 2026.** [Learning Drone Videography Planning by Watching Videos](https://doi.org/10.1145/3767308.3835075) was accepted to ACM Multimedia 2026.
- **June 2026.** Named an [Outstanding Area Chair at CVPR 2026](https://cvpr.thecvf.com/Conferences/2026/ProgramCommittee).
- **March 2026.** [Extreme Amodal Face Detection](https://openaccess.thecvf.com/content/WACV2026/html/Song_Extreme_Amodal_Face_Detection_WACV_2026_paper.html) appeared at WACV 2026 as an oral presentation. Congrats Changlin!
- **February 2026.** Joined the School of Computer Science and Technology at Beijing Institute of Technology.
- **January 2026.** [Pursuing Minimal Sufficiency in Spatial Reasoning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c4ff64d68ba491b9048f00d25690d363-Abstract-Conference.html) was accepted to ICLR 2026. Congrats Yejie!

<details markdown="1">
<summary>Earlier news</summary>

**2025.07** &emsp; Invited talk at Monash University "From Aggregation to Planning: a Study on Camera Views", hosted by [Prof. Mehrtash Harandi](https://sites.google.com/site/mehrtashharandi/).

**2025.06** &emsp; Two papers accepted to ICCV 2025! Big congrats to [@Xingjian Leng](https://scholar.google.com/citations?user=GQzvqS4AAAAJ) and [@Yuwei Yang](https://scholar.google.com/citations?user=UZm4CQUAAAAJ).

**2025.05** &emsp; Named [outstanding reviewer](https://cvpr.thecvf.com/Conferences/2025/ProgramCommittee#all-outstanding-reviewer) for CVPR 2025!

**2025.04** &emsp; Very glad to have chaired the WWW 2025 (the ACM Web Conference) workshop on Multimedia Object Re-ID ([MORE'25 homepage](https://www.zdzheng.xyz/MORE2025/))! Thank you to all the speakers and those of you joined us online or offline! Special thanks to all the collaborators! Recorded talks available online. [youtube](https://youtu.be/BdPPlnyEX4s?feature=shared), [bilibili](https://www.bilibili.com/video/BV1zVG2zVE1e/?share_source=copy_web&vd_source=222300375bbc659e752c8304d20bb6d5).

**2025.02** &emsp; Honored to serve as Area Chair for ACM MM 2025.

<!-- **2025.01** &emsp; Honored to be invited to the Embassy of the People's Republic of China in the Commonwealth of Australia for a talk on _"[Learning Camera Movement Control from Real-World Drone Videos](https://dvgformer.github.io/)"_. -->


**2024.12** &emsp; Happy to announce our WWW 2025 (the ACM Web Conference) workshop on Multimedia Object Re-ID (MORE'25), where I'm serving as the organizing team. Open to submissions for up to four pages. [homepage](https://www.zdzheng.xyz/MORE2025/), [submission site](https://openreview.net/group?id=ACM.org/TheWebConf/2025/Workshop/MORE).



**2024.12** &emsp; Check out our latest work on drone videography, _"[Learning Camera Movement Control from Real-World Drone Videos](https://dvgformer.github.io/)"_, where we take a different approach to AIGC and record the scene as is rather than creating from scratch. [paper](https://arxiv.org/abs/2412.09620), [project page](https://dvgformer.github.io/), [code](https://github.com/hou-yz/dvgformer), [Twitter](https://x.com/YunzhongH/status/1869147797746008222).


**2024.10** &emsp; I am serving as an Area Chair for ACM Multimedia 2024 [[full program]](https://2024.acmmm.org/files/MM24-Full_Program.pdf). An honor to serve as Session Chair and host Oral Session 13 - Machine Learning for Multimedia with [Prof. Chang Xu](http://changxu.xyz/). Excited to present our latest work on AI drone videography at the [ACM MM Area Chair Workshop](https://sites.google.com/view/mm24acworkshop/) for ACM MM 2024.

**2024.09** &emsp; Honored to serve as Area Chair for ICASSP 2025.

**2024.07** &emsp; Glad to present our latest work on AI drone videography at the International Research Workshop Data Science and AI & Robotics (DSAIR24) at University of Canberra following the invitation from [Prof. Shuangzhe Liu](https://researchprofiles.canberra.edu.au/en/persons/shuangzhe-liu).

**2024.05** &emsp; Our paper on color quantization and pixel art creation, _"[Scalable Deep Color Quantization: A Cluster Imitation Approach](https://ieeexplore.ieee.org/abstract/document/10596087)"_, is accepted by *IEEE Trans on Image Processing*. [paper](https://ieeexplore.ieee.org/abstract/document/10596087), [code](https://github.com/hou-yz/color_distillation_clustering).

**2024.02** &emsp; Our paper on camera configuration optimization, _"[Learning to Select Views for Efficient Multi-View Understanding](https://arxiv.org/abs/2303.06145)"_, is accepted by CVPR 2024. See you in Seattle! [paper](https://openaccess.thecvf.com/content/CVPR2024/papers/Hou_Learning_to_Select_Views_for_Efficient_Multi-View_Understanding_CVPR_2024_paper.pdf), [code](https://github.com/hou-yz/MVSelect).

**2023.12** &emsp; Our grant proposal _"Privacy-Preserving Perception for Robotics"_ is awarded by the [HMI seed grant](https://services.anu.edu.au/research-support/funding-opportunities/computing-for-social-good-seed-grants-2023) for 25,000 AUD! Big thank you to [Dylan](https://sites.google.com/view/djcampbell), [Rahul](https://rahulsho.me/), and [Mike](https://michaelrandallbarnes.com/about)!

**2023.12** &emsp; Check out our latest research on camera layout optimization _"[Optimizing Camera Configurations for Multi-View Pedestrian Detection](https://arxiv.org/abs/2312.02144)"_. [arxiv](https://arxiv.org/abs/2312.02144)

**2023.11** &emsp; Our paper _"[View-Coherent Correlation Consistency for Semi-Supervised Semantic Segmentation](https://www.sciencedirect.com/science/article/pii/S0031320323007860)"_ is accepted by *Pattern recognition*. [paper](https://www.sciencedirect.com/science/article/pii/S0031320323007860).

**2023.06** &emsp;   I was named outstanding reviewer for CVPR 2023!

**2023.04** &emsp;   Joined as a research fellow at ANU, working with [Prof. Tom Gedeon](https://staffportal.curtin.edu.au/staff/profile/view/tom-gedeon-5e48a1fd/#top) and [Dr. Liang Zheng](http://zheng-lab.cecs.anu.edu.au/). Excited!

**2023.03** &emsp;   Check out our latest research _"[Learning to Select Camera Views: Efficient Multiview Understanding at Few Glances](https://arxiv.org/abs/2303.06145)"_ on arXiv. [paper](https://arxiv.org/abs/2303.06145), [code](https://github.com/hou-yz/MVSelect)

**2022.07** &emsp;   Internship at Amazon Web Services as a research scientist on vision-language tasks. Hello Bay Area!

**2021.12** &emsp;   Our paper _"“Adaptive Affinity for Associations in Multi-Target Multi-Camera Tracking”"_ is accepted by *IEEE Trans on Image Processing*. [paper](https://ieeexplore.ieee.org/iel7/83/4358840/09646485.pdf), [code](https://github.com/hou-yz/DeepCC-local)

**2021.07** &emsp; Our paper _"“Ranking Models in Unlabeled New Environments”"_ is accepted by *ICCV 2021*. [paper](https://openaccess.thecvf.com/content/ICCV2021/papers/Sun_Ranking_Models_in_Unlabeled_New_Environments_ICCV_2021_paper.pdf), [code](https://github.com/sxzrt/Proxy-Set)

**2021.07** &emsp; Our paper _"“Multiview Detection with Shadow Transformer (and View-Coherent Data Augmentation)”"_ is accepted by *ACM MM 2021*. [paper](https://arxiv.org/abs/2108.05888), [code](https://github.com/hou-yz/MVDeTr)

**2021.03** &emsp; Our paper _"“Visualizing Adapted Knowledge in Domain Transfer”"_ is accepted by *CVPR 2021*.
[paper](https://arxiv.org/abs/2104.10602), [code](https://github.com/hou-yz/DA_visualization), [知乎-UDA可视化](https://zhuanlan.zhihu.com/p/369252839), [知乎-无需风格图像的风格迁移](https://zhuanlan.zhihu.com/p/371101640).

**2020.07** &emsp; Our paper _"“Multiview Detection with Feature Perspective Transformation”"_ is accepted by *ECCV 2020*.
[paper](https://arxiv.org/abs/2007.07247), [code](https://github.com/hou-yz/MVDet), [知乎](https://zhuanlan.zhihu.com/p/196771711), [MultiviewX dataset download](https://1drv.ms/u/s!AtzsQybTubHfgP9BJt2g7R_Ku4X3Pg?e=GFGeVn).


**2020.03** &emsp; Our paper _"“Learning to Structure an Image with Few Colors”"_ is accepted by *CVPR 2020*.
[paper](http://openaccess.thecvf.com/content_CVPR_2020/papers/Hou_Learning_to_Structure_an_Image_With_Few_Colors_CVPR_2020_paper.pdf), [code](https://github.com/hou-yz/color_distillation), [知乎](https://zhuanlan.zhihu.com/p/148160812).

**2019.11**  &emsp; A new paper "“Locality aware appearance metric for multi-target multi-camera tracking”" is released on *arXiv*.
[paper](https://arxiv.org/abs/1911.12037.pdf), [code](https://github.com/hou-yz/DeepCC-local), [知乎](https://zhuanlan.zhihu.com/p/96999382).

**2019.06** &emsp; Won 5th place out of 22 participants in multi-target multi-camera tracking in *CVPR 2019 AI-City Challenge*. [paper](http://openaccess.thecvf.com/content_CVPRW_2019/papers/AI%20City/Hou_A_Locality_Aware_City-Scale_Multi-Camera_Vehicle_Tracking_System_CVPRW_2019_paper.pdf), [code](https://github.com/hou-yz/DeepCC-local).

**2019.06** &emsp; Won 3rd place out of 84 participants in vehicle re-identification in *CVPR 2019 AI-City Challenge*. [paper](http://openaccess.thecvf.com/content_CVPRW_2019/papers/AI%20City/Lv_Vehicle_Re-Identification_with_Location_and_Time_Stamps_CVPRW_2019_paper.pdf), [code](https://github.com/hou-yz/open-reid-tracking).

**2019.03**  &emsp; Our paper "“Improving Device-Edge Cooperative Inference of Deep Learning via 2-Step Pruning”" is accepted by *Infocom workshop on IECOO 2019*. [paper](https://arxiv.org/abs/1903.03472.pdf), [code](https://github.com/hou-yz/pytorch-pruning-2step).

</details>

## Academic service
{: #service }

- **Area chair.** CVPR (2026–2027), ACM Multimedia (2024–2026), ICASSP (2024–2026), NeurIPS (2026), ACCV (2026), ICLR (2027), and ICML (2027).
- **Workshop organization.** [MORE’25 Multimedia Object Re-ID Workshop](https://www.zdzheng.xyz/MORE2025/), The ACM Web Conference 2025.
- **Recognition.** CVPR Outstanding Area Chair (2026) and Outstanding Reviewer (2023 and 2025).
- **Reviewing.** CVPR, ICCV, ECCV, NeurIPS, ICLR, ICML, ACM Multimedia, IEEE TPAMI, IEEE TIP, and Nature Communications.
