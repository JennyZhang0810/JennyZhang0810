![Jiening Zhang (Jenny) · UESTC and Novaxis · Data-Centric AI, Multimodal Perception and Embodied AI](assets/jenny.svg)

<div align="center">

**PhD Student at UESTC** · **Product Manager & Head of Product Operations at Novaxis**

[Google Scholar](https://scholar.google.com.hk/citations?user=ONaB5qUAAAAJ) · [Email](mailto:jennyzhang@std.uestc.edu.cn) · [GitHub](https://github.com/JennyZhang0810)

[About](#about-me) · [News](#news) · [Publications](#publications) · [Projects](#projects) · [Industry](#industry-and-entrepreneurship) · [Background](#background) · [Contact](#contact)

</div>

## About me

I’m Jenny, a PhD student in the [School of Computer Science and Engineering](https://www.scse.uestc.edu.cn/) at the [University of Electronic Science and Technology of China](https://www.uestc.edu.cn/) (UESTC). I’m a member of the [Center for Future Media](https://cfm.uestc.edu.cn/index).

I study how vision-language models find evidence in high-resolution drone images. My work spans **data-centric AI** and **multimodal perception**, from building [UAIV](#uaiv) and its annotation tools to evaluating visual reasoning in [UrbanEagle-4K](#publications).

At [Novaxis](#novaxis), I work on **embodied AI** and lead product operations. One question I keep coming back to is what a robot should do when it reaches an inspection point but still can’t read the gauge.

## News

- `Dec 2026` **UrbanEagle-4K** was accepted at **AAAI 2027**. I’m a co-first author.
- `Oct 2026` Joined **Novaxis** as Product Manager and Head of Product Operations.
- `Jun 2026` Gave an invited talk and served as session secretary at a joint UAV and intelligent systems conference.
- `Jun 2026` Published the [UAIV-Foundry project page](https://jennyzhang0810.github.io/UAIV-Foundry/).
- `May 2026` Open-sourced [UAIV-Labeler](https://github.com/JennyZhang0810/UAIV-Labeler).
- `May 2026` Released a subset of [UAIV on ScienceDB](https://www.scidb.cn/detail?dataSetId=203705443be44f7882bb9ddfd7d401da).
- `Apr 2026` Our work on camouflage perception was accepted by **IEEE TIP**.

<details>
<summary><b>Earlier news</b></summary>

- **March 2026** · Spoke at the “Innovation Leadership · Smart Liangxi” conference in Wuxi.
- **November 2025** · Spoke at the World Internet Conference WAYS+ Youth Salon.
- **2025** · Received the National Scholarship and won National Best Debater at the FLTRP Cup.
- **April 2024** · Published my work on underwater image restoration in *Applied Optics*.

</details>

## Publications

### Published and accepted

![UrbanEagle-4K · AAAI 2027 · 6,510 4K images · 13,261 QA pairs · 6 tasks · 20 models](assets/evidence.svg)

**UrbanEagle-4K: Towards Active Visual Evidence Seeking for Low-Altitude Urban Governance Vision-Language Tasks**  
Yangming Zhang\*, **Jiening Zhang**\*, Yuchen Wu, Zhihao Qiu, Tianyu Li, Guoqing Wang, Peng Wang  
**AAAI 2027** · Accepted · \* Equal contribution

A single drone image can show a city block, yet the evidence of excavation may occupy only a few pixels around a machine. We evaluate 20 models on six tasks and introduce the **Guided Token Router (GTR)**, which gives the model a focused view alongside the original image.

**Hierarchical Consistency Learning for Test-time Adaptation in Camouflage Perception**  
**IEEE Transactions on Image Processing** · Accepted April 2026

We study how consistency across levels of a visual representation can guide adaptation at test time when objects blend into their surroundings.

**[Underwater image restoration via adaptive color correction and dehazing](https://doi.org/10.1364/AO.514749)**  
**Jiening Zhang**, Qing Yu, Guojia Hou  
**Applied Optics** · 63(10), 2728–2736 · 2024

We combine adaptive color correction with dehazing to address color casts and contrast loss caused by underwater light absorption and scattering.

### Under review

**S²-Det: Structure-Aware Synthesis for Few-Shot Detection**  
We study how spatial layout and the match between synthetic and real images affect remote-sensing object detection when few labeled examples are available.

**A Multi-Level Task-Oriented UAV Dataset for Urban Visual Understanding**  
*Scientific Data* · Under review

We organize UAV imagery by task, linking scene descriptions and object annotations to the local evidence used to interpret urban events.

## Projects

### UAIV

![Featured project · UAIV · Public dataset subset, open-source Labeler and Foundry in development](assets/uaiv.svg)

**[UAIV: A Large-Scale Low-Altitude Multimodal Dataset for Urban Intelligence](https://jennyzhang0810.github.io/LowAltitude-Multimodal-Dataset/)**

How much does a scene change when a drone returns at night, flies lower, or switches from RGB to infrared? UAIV brings together images and flight metadata across viewpoints, lighting conditions, and weather for scene understanding, spatiotemporal reasoning, and image restoration.

[Download the public subset](https://www.scidb.cn/detail?dataSetId=203705443be44f7882bb9ddfd7d401da) · [Explore the dataset](https://github.com/JennyZhang0810/LowAltitude-Multimodal-Dataset) · [Try the annotation demo](http://8.137.184.86/)

| Component | What it does | Resources |
|:--|:--|:--|
| **UAIV-Real** | Pairs UAV imagery with flight metadata for research and evaluation. | [Overview](https://jennyzhang0810.github.io/LowAltitude-Multimodal-Dataset/) · [Data](https://www.scidb.cn/detail?dataSetId=203705443be44f7882bb9ddfd7d401da) |
| **UAIV-Labeler** | Lets annotators review model suggestions, correct labels, and export annotations. | [Demo](http://8.137.184.86/) · [Code](https://github.com/JennyZhang0810/UAIV-Labeler) |
| **UAIV-Foundry** | Organizes quality checks, dataset versions, and benchmark protocols. In development. | [Overview](https://jennyzhang0810.github.io/UAIV-Foundry/) · [Project files](https://github.com/JennyZhang0810/UAIV-Foundry) |

<details>
<summary><b>From flight data to a benchmark release</b></summary>

> Data is not just fuel. It defines what a model can see, learn, and generalize.

1. **Collect and index.** Organize RGB and infrared observations by flight, time, and viewpoint.
2. **Annotate and review.** In [UAIV-Labeler](https://jennyzhang0810.github.io/UAIV-Labeler/), reviewers check model suggestions for scenes, objects, text, events, and observation conditions.
3. **Check and release.** Foundry is designed to manage reference samples, annotation quality checks, dataset manifests, and release documentation.
4. **Evaluate and revisit.** Benchmark errors help identify which examples to collect or review next.

</details>

### Other research projects

- **UrbanEagle-4K** · A benchmark of 6,510 high-resolution images and 13,261 question–answer pairs. Its six tasks range from recognizing text and locating objects to interpreting urban events.
- **S²-Det** · A synthetic data pipeline for few-shot detection. It controls the arrangement of objects in remote-sensing scenes so we can study which layouts help a detector learn.

## Industry and Entrepreneurship

### Novaxis

**Product Manager & Head of Product Operations** · October 2026 – Present

![Novaxis · Embodied AI for industrial inspection · A gauge seen from two viewpoints](assets/inspection.svg)

I work with engineering teams to define robotic inspection products, from the capabilities of the embodied AI models to the hardware a customer receives.

- **Embodied AI products.** Translate field procedures into requirements for perception, task planning, and verification.
- **Robotics.** Define how the robot platform, onboard computing, and task-specific payloads work together for each application.
- **Product management.** Research competing products, set roadmap priorities, coordinate delivery, and define acceptance criteria.
- **Product operations.** Lead the team responsible for product launches, technical communications, exhibitions, and commercialization support.

<details>
<summary><b>Current technical interests in robotic inspection</b></summary>

When a gauge is unreadable, arriving at the correct waypoint is only part of the job.

- **Active perception** · Which change in viewpoint would make the reading clearer?
- **Memory and continual learning** · Can a robot reuse successful viewpoints from earlier visits?
- **Embodied agents and tool use** · How should an agent coordinate navigation, camera control, and recognition?
- **Self-evaluation** · Did a second look resolve the uncertainty, or should a human review the evidence?

</details>

### Low-Altitude Intelligent Sensing Platform & Agent Store

**Student team lead**  
I led development of a low-altitude sensing model and an agent store. Our platform was deployed across **all districts and counties of Xuzhou, Jiangsu**.

<details>
<summary><b>Deployment, commercialization and government partnerships</b></summary>

- Our commercial offerings included hardware sales and leasing, software subscriptions, data services, and consulting.
- CCTV and Xinhua News covered the team’s technical work.
- I represented the team at the HICOOL International Innovation and Entrepreneurship Competition in Hong Kong (June 2025) and at local government innovation competitions in Yixing and Wuxi (July–August 2025).
- The team won the Yixing Government Direct Pass, associated with **RMB 8 million in policy support**. I also participated in negotiations with Wuxi officials over local incentives.
- I led the application for Yixing’s “Taodu Elite” Science and Technology Innovation Talent (Team) Project.

</details>

### Industrial Computer Vision for Smart Manufacturing

**Project contributor**  
I developed core computer vision algorithms deployed in **Haier factories**.

<details>
<summary><b>Project collaboration</b></summary>

The project secured **RMB 820,000** in collaboration bonuses.

</details>

## Background

![2023–2026 · Academic milestones](assets/timeline.svg)

### Academic activities and honors

**National Scholarship** · Three invited talks · Reviewer for *CAAI Transactions on Intelligence Technology*

<details>
<summary><b>Education, honors and invited talks</b></summary>

#### Education, scholarships and honors

- **UESTC** · Ranked 3rd out of 550 during my master’s studies with a perfect GPA.
- **2025** · National Scholarship, First-Class Academic Scholarship, Outstanding Graduate Student, and Outstanding Graduate Student Cadre at UESTC.
- **2024** · Shandong provincial honors for Outstanding Graduate, Outstanding Student Cadre, and Outstanding Undergraduate Thesis.
- **2023** · Ranked first in my undergraduate cohort and received a recommendation for postgraduate admission to UESTC.

#### Invited talks and academic service

- **Academic Speaker & Session Secretary**, 2026 International Conference on UAV Applications and Countermeasures / 2026 Conference on Intelligent Unmanned Systems and Applications, 2026. The conference chair invited me as the **only student speaker**.
- **Invited Speaker**, "Innovation Leadership · Smart Liangxi" 4th Development Conference session, Wuxi, Jiangsu, March 2026. Delivered a keynote-style talk as the **only student speaker**.
- **Invited Speaker**, World Internet Conference WAYS+ Youth Salon, November 2025. Delivered a keynote-style talk as the **only student speaker**.
- **Reviewer**, *CAAI Transactions on Intelligence Technology*, 2026.

</details>

### Competitions and inventions

**National Best Debater** at the 27th FLTRP Cup · One patent · Four software copyrights

<details>
<summary><b>Competition results and intellectual property</b></summary>

#### Competition awards

| Competition | Award / Rank |
|:--|:--|
| China International College Students' "Internet+" Innovation and Entrepreneurship Competition | National Bronze Award, ranked 1st |
| Shandong University Student Innovation and Entrepreneurship Competition | Provincial Gold Award, highest award, ranked 1st |
| 2025 China International College Students' Innovation Competition, Higher Education Track | Provincial Silver Award, ranked 1st |
| 2nd Sichuan Provincial College Student Career Planning Competition, Graduate Employment Track | Provincial Bronze Award |
| 27th FLTRP Cup National English Debate Competition | National Gold Award & National Best Debater |
| Chinese Collegiate Computing Competition | National Third Prize |
| National University Student Intelligent Car Race | National Second Prize |

#### Intellectual property

**Patent**

- A semantic-guided intelligent generation method for visible-light remote-sensing images.

**Software Copyrights**

- Semantic-guided multi-degradation image restoration system V1.0.
- Information-controllable remote-sensing object image simulation software V1.0.
- Intelligent air-combat advantage calculation and multi-aircraft cooperative combat situation analysis software V1.0.
- Worker operation standardization visual detection algorithm software V1.0.

</details>

### Beyond research

I write for **30K+ followers** and have organized **30+ reading sessions**. I also play piano and practice Chinese calligraphy.

<details>
<summary><b>Writing, leadership, arts and media coverage</b></summary>

**Writing**  
I share learning methods, technical notes, competition experiences, and stories from my PhD on Xiaohongshu, Zhihu, and CSDN. My posts have received **10 million+ reads** across the three platforms, where I have **30K+ followers**. I’ve also worked with a multi-channel network (MCN) on my personal brand.

**Student leadership**  
I served as vice president of the university’s Speech and Debate Association, led a reading club where I organized over 30 sessions, headed a university lecture team, and served as class monitor.

**Music and calligraphy**  
I hold a Grade 10 piano certificate from the Chinese Musicians Association and have accompanied performers at university events. I also trained in six styles of Chinese calligraphy over six years.

#### Selected media coverage

- UESTC "Holistic Education" youth representative feature ([WeChat](https://mp.weixin.qq.com/s/u7JlelEkxGUc0SlxUXVZPQ))
- School of Computer Science and Engineering, UESTC news ([SCSE](https://www.scse.uestc.edu.cn/info/1009/18228.htm))
- UESTC / team story ([WeChat](https://mp.weixin.qq.com/s/IMV4qFgPZWVSXwCr3tRiOQ)).

</details>

## Contact

I welcome collaborations on **visual evidence seeking**, **UAV data systems**, and **embodied agent evaluation**.

<details>
<summary><b>More collaboration interests</b></summary>

- Remote-sensing image generation and synthetic data evaluation.
- Low-altitude UAV dataset construction and annotation systems.
- Data production infrastructure for annotation QA, dataset release, and benchmark iteration.
- Data-centric AI for object detection, segmentation, restoration, and benchmark design.
- Customized annotation workflows for UAV/remote-sensing tasks.
- Technology commercialization and industrial deployment of computer vision systems.

</details>

[University email](mailto:jennyzhang@std.uestc.edu.cn) · [Personal email](mailto:870076398@qq.com) · [Google Scholar](https://scholar.google.com.hk/citations?user=ONaB5qUAAAAJ)

<details>
<summary><b>GitHub Stats</b></summary>

<div align="center">
  <img width="495" src="https://github-readme-streak-stats.herokuapp.com/?user=JennyZhang0810&theme=default" alt="GitHub contribution streak" />
</div>

[View contribution activity on GitHub](https://github.com/JennyZhang0810#year-list-container)

</details>
