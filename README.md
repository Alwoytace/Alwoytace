<h1 align="center">Hi, I'm Shaoyue Wang 👋</h1>

<p align="center"><b>English</b> | <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">
  <b>PhD Researcher in Computer Science @ Aston University</b><br/>
  Brain–Computer Interfaces · Brain Foundation Models · Healthcare Robotics
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-EEG%20%2F%20ECoG%20BCI-6C5CE7?style=flat-square" />
  <img src="https://img.shields.io/badge/Exploring-Brain%20Foundation%20Models-E84393?style=flat-square" />
  <img src="https://img.shields.io/badge/Robotics-ROS%20%7C%20Exoskeletons-22314E?style=flat-square&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/Publications-3-2EA44F?style=flat-square" />
  <img src="https://img.shields.io/badge/Based%20in-UK%20🇬🇧-0984E3?style=flat-square" />
</p>

<p align="center"><i>From brain signals to brain models, with a few robots along the way 🧠🤖</i></p>

---

### 🧠 About Me

- 🔬 **PhD research:** EEG-led, vision-assisted multimodal perception and robot-in-the-loop systems for healthcare. I want sensing and control that are low-latency, interpretable and safe.
- 🔭 **Currently exploring:** a brain foundation model that learns from **structural MRI, functional MRI and non-imaging phenotypes together**. The plan is to build on existing pretrained brain models instead of starting from scratch, and to test it on large population-scale cohorts. Work in progress in **BrainFM** (private for now, open source planned).
- 📄 **Published on:** speech BCIs (first-author review on ECoG decoding), hip exoskeleton control (co-corresponding author) and surgical robot navigation.
- 🤖 **Before the PhD:** I set up ROS mobile robots end to end (SLAM, navigation, mobile pick-and-place, CAN bus reverse-engineering). I also build LLM-powered tools, such as [**Paper-Agent**](https://github.com/Alwoytace/paper-agent) 📰, an LLM supervisor that reviews new arXiv papers for my research every day.
- 🌱 **Learning:** neuroimaging pipelines (MRI / fMRI), self-supervised learning for neural data, and ROS 2.
- 💬 **Ask me about:** EEG / ECoG data analysis, brain foundation models, BCI and healthcare robotics, or Python automation.

### 🎯 Research Interests

| Theme | What I'm interested in |
|---|---|
| 🧠 Neural decoding & BCI | EEG / ECoG decoding, speech BCIs, multimodal perception |
| 🧬 Brain foundation models | Fusing structural MRI, functional MRI and phenotypes; fair benchmarks with confound control |
| 🦿 Healthcare robotics | Exoskeleton control, surgical navigation, robot-in-the-loop systems |

### 📄 Publications

- **[Electronics 2026 · Accepted]** Li, J., **Wang, S.\***, Ye, D., Wang, C., Cui, Q.\* & Wang, Z. *Hip Exoskeleton Trajectory Tracking Using Fuzzy PID with Matched Filtering and Delay Prediction.* (\*co-corresponding author)
- **[EESP 2026 · Conference]** **Wang, S.\***, Xu, W., Huang, J. & Chen, Y. *Electrocorticography-Enabled Speech Brain–Computer Interfaces: Hardware–Algorithm Co-Design and End-to-End Decoding.* 6th Int. Conf. on Electronic Engineering and Signal Processing, Kobe, Japan.
- **[Bioengineering 2026]** Li, J., Zhu, M., Wang, C., Xie, K., **Wang, S.**, Wang, Z. & Ye, D. *Physically Constrained Dual-Branch Front-End Optimization for DDH-Oriented Surgical Robot Navigation.* 13(8), 895. [[DOI]](https://doi.org/10.3390/bioengineering13080895)

### 🛠️ Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" />
  <img src="https://img.shields.io/badge/ROS-22314E?style=for-the-badge&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/Gradio-F97316?style=for-the-badge&logo=gradio&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
</p>

| Area | What I work with |
|---|---|
| 🧠 Neural signals / BCI | EEG & ECoG pipelines, STFT, wavelets, spatial filtering, time-series modelling |
| 🦿 Control & robotics | ROS Noetic, Cartographer SLAM, MoveIt 2 / OMPL, CAN bus, fuzzy PID control |
| 👁️ Vision | Segmentation & tracking (SAM2), licence-plate recognition |
| 💬 LLM tools | Multi-model API aggregation, streaming chat UIs, automation bots |
| 🧬 Neuroimaging *(learning)* | MONAI, nibabel, nilearn, FSL, Connectome Workbench |

### 🚀 Featured Projects

| Project | Description |
|---|---|
| 🔒 **BrainFM** <br/><sub>🚧 In progress · open source planned</sub> | A multimodal brain foundation model that learns from **structural MRI, functional MRI and phenotypes in one model**. It builds on pretrained brain encoders, aligns their tokens in a shared brain space, and learns across modalities through masked pretraining. It comes with a confound-controlled benchmark against strong baselines. Code will be released once the work is published. |
| [**paper-agent**](https://github.com/Alwoytace/paper-agent) <br/><sub>🆕 Open source</sub> | A cyber PhD supervisor 🎓: fetches new arXiv papers daily, has an LLM critique each one against **your own research context** (one-liner, pros & cons, relevance plus a suggested experiment), and pushes the digest to WeChat. Any OpenAI-compatible LLM; runs on GitHub Actions |
| [**llm-chat-aggregator**](https://github.com/Alwoytace/llm-chat-aggregator) | One Gradio chat interface for multiple LLMs (ERNIE, Spark, Qwen), with voice input, multi-turn dialogue and adjustable parameters |
| [**sam2-matting-app**](https://github.com/Alwoytace/sam2-matting-app) | Interactive image matting built on Meta's SAM2 |
| [**license-plate-recognition**](https://github.com/Alwoytace/license-plate-recognition) | HyperLPR3 + Gradio: boxes each plate and reads its number from a photo or webcam snapshot |
| [**audio-classification**](https://github.com/Alwoytace/audio-classification) | Speech classification with SVM & random forests (>80% accuracy) |
| [**baidu-hot-search-crawler**](https://github.com/Alwoytace/baidu-hot-search-crawler) | A lightweight crawler for Baidu trending searches |

### 📫 Get in Touch

<p>
  <a href="mailto:250546121@aston.ac.uk"><img src="https://img.shields.io/badge/Email-Aston-8E44AD?style=flat-square&logo=maildotru&logoColor=white" /></a>
  <a href="https://gitee.com/alwoytace"><img src="https://img.shields.io/badge/Gitee-alwoytace-C71D23?style=flat-square&logo=gitee&logoColor=white" /></a>
</p>

<p align="center"><sub>Open to collaborations on BCI, neuroimaging and brain foundation models 🤝</sub></p>

<!---
Alwoytace/Alwoytace is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
