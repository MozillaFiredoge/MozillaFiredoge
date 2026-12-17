![A six-wheeled rover overlooking a sunlit canyon on Mars.](assets/mars.webp)

# How much physics fits in 16.7 ms?

I'm **Firedoge**, an undergraduate working on computational physics and high-performance computing. I build CPU and GPU simulations and study which physical effects I can capture at 60 frames per second.

## Selected projects

<table>
<tr>
<td width="47%" valign="top">
  <p><a href="https://raw.githubusercontent.com/MozillaFiredoge/hard-sphere-bridge/main/docs/assets/micro-meso-macro-overview.png"><img width="100%" src="https://raw.githubusercontent.com/MozillaFiredoge/hard-sphere-bridge/main/docs/assets/micro-meso-macro-overview.png" alt="Shock tube showing particle positions, the phase-space distribution and fluid profiles compared with an Euler solution"></a></p>
  <p><strong><a href="https://github.com/MozillaFiredoge/hard-sphere-bridge">Hard-Sphere Bridge</a></strong><br>
  I simulated <strong>1,048,576 hard spheres</strong> in CUDA to see how a shock wave emerges from particle collisions.</p>
</td>
<td width="53%" valign="top">
  <p><a href="https://raw.githubusercontent.com/MozillaFiredoge/Aerodynamics4MC-Core/95ac77881f2dcaa77372b1061d19ce2dcb2f1938/docs/flight_test_UI.gif"><img width="100%" src="https://raw.githubusercontent.com/MozillaFiredoge/Aerodynamics4MC-Core/95ac77881f2dcaa77372b1061d19ce2dcb2f1938/docs/flight_test_UI.gif" alt="Minecraft flight test with live readings of angle of attack, lift and drag"></a></p>
  <p><strong><a href="https://github.com/MozillaFiredoge/Aerodynamics4MC-Core">Aero&shy;dynamics4MC</a></strong><br>
  I built a wind simulation for <strong>Minecraft</strong>. The flight test tracks lift, drag and angle of attack in real time.</p>
</td>
</tr>
<tr>
<td width="47%" valign="top">
  <p><strong><a href="https://github.com/MozillaFiredoge/qwen35-gdn-fp16-lab">Qwen3.5 GDN</a></strong><br>
  FP16 cut the S cache from <strong>48 to 24&nbsp;MiB</strong> per slot. The 0.79% speed gain was within measurement noise.</p>
</td>
<td width="53%" valign="top">
  <p><strong><a href="https://github.com/MozillaFiredoge/SmartVillager">SmartVillager</a></strong><br>
  Watch agents learn to survive on one Minecraft server with up to <strong>256 solo arenas</strong> or <strong>64 team arenas</strong>.</p>
</td>
</tr>
</table>

## Unboxing the black box

**Physics → Numerical methods → Algorithms → Systems → Hardware**

When a simulation drifts from a reference solution or misses its frame budget, I trace the problem from the equations down to the way a GPU kernel reads memory.

<details>
<summary>Tools and methods</summary>

| Area | Tools and methods |
| --- | --- |
| Numerical simulation | Kinetic theory, lattice Boltzmann methods, particle dynamics |
| Performance engineering | C++, CUDA, OpenCL, SIMD / AVX2, profiling |
| Interactive systems | Java, Minecraft modding, Vulkan |
| Machine learning | Python, PyTorch, reinforcement learning, inference optimization |

</details>

<details>
<summary>Project notes and results</summary>

- [Hard-Sphere Bridge · From particles to fields](https://github.com/MozillaFiredoge/hard-sphere-bridge#from-particles-to-fields) shows 2,048 sample particles alongside distributions and fields computed from all 1,048,576. The Euler solution is an independent reference.
- [Aerodynamics4MC · Wind sampling API](https://github.com/MozillaFiredoge/Aerodynamics4MC-Core#wind-sampling-api-for-mod-developers) connects other mods to a shared weather model. Clients can simulate local airflow at higher resolution.
- [Qwen3.5 · Gated DeltaNet benchmarks in llama.cpp](https://github.com/MozillaFiredoge/qwen35-gdn-fp16-lab/blob/main/README_EN.md) compare FP16 and FP32 state storage on an RTX 3050 Ti Laptop GPU. Kernel arithmetic stays in FP32.
- [SmartVillager · PPO and MAPPO experiments](https://github.com/MozillaFiredoge/SmartVillager/blob/main/docs/results.md) cover solo survival against a zombie and cooperative village defense.

</details>

<details>
<summary>GitHub stats</summary>

[![Hard-Sphere Bridge stars](https://img.shields.io/github/stars/MozillaFiredoge/hard-sphere-bridge?style=flat-square&label=Hard-Sphere%20Bridge)](https://github.com/MozillaFiredoge/hard-sphere-bridge/stargazers)
[![Aerodynamics4MC stars](https://img.shields.io/github/stars/MozillaFiredoge/Aerodynamics4MC-Core?style=flat-square&label=A4MC)](https://github.com/MozillaFiredoge/Aerodynamics4MC-Core/stargazers)
[![Qwen3.5 stars](https://img.shields.io/github/stars/MozillaFiredoge/qwen35-gdn-fp16-lab?style=flat-square&label=Qwen3.5)](https://github.com/MozillaFiredoge/qwen35-gdn-fp16-lab/stargazers)
[![SmartVillager stars](https://img.shields.io/github/stars/MozillaFiredoge/SmartVillager?style=flat-square&label=SmartVillager)](https://github.com/MozillaFiredoge/SmartVillager/stargazers)

<div align="center">

<img height="180" src="https://github-stats-extended.vercel.app/api?username=MozillaFiredoge&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" alt="GitHub Stats" />
<img height="180" src="https://github-stats-extended.vercel.app/api/top-langs/?username=MozillaFiredoge&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top Languages" />

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=MozillaFiredoge&theme=tokyonight&hide_border=true" alt="GitHub Streak" />

<br/>

</div>

</details>

[Watch my simulations on Bilibili](https://space.bilibili.com/11824929)
