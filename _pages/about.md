---
layout: home
title: About
permalink: /
---
### Hello!
I am a Software Engineer at [Google, USA](https://about.google/), developing AI/ML models to optimize user satisfaction in search ads. I hold a Ph.D. in [Computer Science](https://cs.rice.edu/) from Rice University, USA, where I was advised by [Dr. Vaibhav Unhelkar](https://unhelkar.github.io/). Prior to my Ph.D., I worked as a research engineer at [Coreline Soft](https://www.corelinesoft.com/en/) - a medical AI startup - and the [Agency for Defense Development](https://www.add.re.kr/eps) - a national research institute - in South Korea. I received my M.S. and B.S. degrees from [Seoul National University](https://en.snu.ac.kr/), South Korea. 

My research centers on **Human Behavior Modeling**, **Human-Agent Collaboration**, **Theory of Mind** and **AI-Assisted Decision Making**.
During my Ph.D., I developed [*human behavior modeling and intent-inference algorithms*](#human-behavior-modeling) using imitation and reinforcement learning, as well as an [*AI-driven team coaching system*](#ai-driven-team-coaching) that automatically analyzes and improves human teamwork in real time. This work is detailed in my Ph.D. thesis, ["AI-Assisted Coordination of Human Teams"](https://hdl.handle.net/1911/119292).

### Selected Publications

<section id="human-behavior-modeling" class="pub-section" markdown="1">
#### Human Behavior Modeling & Intent Inference

Zhiqin Qian, Ryan Diaz, **Sangwon Seo**, and Vaibhav V. Unhelkar,
["Hierarchical Reward Design from Language: Enhancing Alignment of Agent Behavior with Human Specifications,"](https://arxiv.org/abs/2602.18582)
*AAMAS 2026*

**Sangwon Seo** and Vaibhav V. Unhelkar,
["Hierarchical Imitation Learning of Team Behavior from Heterogeneous Demonstrations,"](https://arxiv.org/abs/2502.17618)
*AAMAS 2025*

**Sangwon Seo** and Vaibhav V. Unhelkar,
["IDIL: Imitation Learning of Intent-Driven Expert Behavior,"](https://arxiv.org/abs/2404.16989)
*AAMAS 2024*

**Sangwon Seo** and Vaibhav V. Unhelkar,
["Semi-Supervised Imitation Learning of Team Policies from Suboptimal Demonstrations,"](https://arxiv.org/abs/2205.02959)
*IJCAI 2022*
</section>

<section id="ai-driven-team-coaching" class="pub-section" markdown="1">
#### AI-Driven Team Coaching

**Sangwon Seo**, Bing Han, Rayan E. Harari, Roger D. Dias, Marco A. Zenati, Eduardo Salas, and Vaibhav V. Unhelkar,
["Socratic: Enhancing Human Teamwork via AI-enabled Coaching,"](https://arxiv.org/abs/2502.17643)
*AAMAS 2025*

**Sangwon Seo**, Bing Han, and Vaibhav V. Unhelkar,
["Automated Task-Time Interventions to Improve Teamwork using Imitation Learning,"](https://arxiv.org/abs/2303.00413)
*AAMAS 2023*

**Sangwon Seo**, Lauren R. Kennedy-Metz, Marco A. Zenati, Julie A. Shah, Roger D. Dias, and Vaibhav V. Unhelkar,
["Towards an AI coach to infer team mental model alignment in healthcare,"](https://ieeexplore.ieee.org/document/9475925)
*CogSIMA 2021*
</section>

<script>
(function () {
  function flashSection(id) {
    if (!id) return;
    var el = document.getElementById(id);
    if (!el || !el.classList.contains("pub-section")) return;
    el.classList.remove("is-flashing");
    void el.offsetWidth;
    el.classList.add("is-flashing");
  }

  document.querySelectorAll('a[href^="#"]').forEach(function (link) {
    link.addEventListener("click", function () {
      flashSection(link.getAttribute("href").slice(1));
    });
  });

  document.querySelectorAll(".pub-section").forEach(function (section) {
    section.addEventListener("animationend", function (e) {
      if (e.target === section) {
        section.classList.remove("is-flashing");
      }
    });
  });

  if (window.location.hash.length > 1) {
    flashSection(window.location.hash.slice(1));
  }
})();
</script>



<!--
Sungjun Kwon, Dongseok Lee, Jeehoon Kim, Youngki Lee, Seungwoo Kang, **Sangwon Seo**, and Kwangsuk Park,
["Sinabro: A smartphone-integrated opportunistic electrocardiogram monitoring system"](https://www.mdpi.com/1424-8220/16/3/361),
*Sensors*, 2016

Su Hwan Hwang, **Sangwon Seo**, Hee Nam Yoon, Hyun Jae Baek, Jaegeol Cho, Jae Won Choi, Yu Jin Lee, Do-Un Jeong, and Kwang Suk Park
["Sleep period time estimation based on electrodermal activity"](https://ieeexplore.ieee.org/abstract/document/7297812),
*J-BHI*, 2015

Jeehoon Kim, Sungjun Kwon, **Sangwon Seo**, and Kwangsuk Park,
["Highly wearable galvanic skin response sensor using flexible and conductive polymer foam"](https://ieeexplore.ieee.org/abstract/document/6945148),
*EMBC 2014*

Seungwoo Kang, Sungjun Kwon, Chungkuk Yoo, **Sangwon Seo**, Kwangsuk Park, Junehwa Song, and Youngki Lee
["Sinabro: Opportunistic and unobtrusive mobile electrocardiogram monitoring system"](https://dl.acm.org/doi/10.1145/2565585.2565605),
*HotMobile 2014*
-->
