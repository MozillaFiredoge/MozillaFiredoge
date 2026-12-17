<h1 align="center">Hi, I'm Firedoge 👋</h1>
<p align="center"><strong>Computational Physics · High-Performance Computing</strong></p>
<p align="center"><em>Unboxing the black box, from physical models to GPU kernels.</em></p>

![A six-wheeled rover overlooking a sunlit canyon on Mars.](assets/mars.webp)

I'm an undergraduate building simulations and studying how they run on CPUs and GPUs. One question keeps bringing me back to real-time physics: **How much of the physical world can we simulate in 16.7 milliseconds?**

I like to start with a phenomenon I can observe, work out which parts of the model explain it, and measure what happens when I simplify the computation.

## Selected projects

### [Hard-Sphere Bridge](https://github.com/MozillaFiredoge/hard-sphere-bridge) ![GitHub stars](https://img.shields.io/github/stars/MozillaFiredoge/hard-sphere-bridge?style=flat-square&label=Stars)

**When do individual collisions start to look like fluid flow?** In this CUDA shock-tube experiment, I simulated 1,048,576 hard spheres using only free flight and elastic collisions. I then reconstructed the flow from the particles and compared it with an independent Euler solution.

[![Three views of a shock tube at the same instant. A sample of particles on the left, the position–velocity distribution in the center, and fluid fields compared with an Euler solution on the right.](https://raw.githubusercontent.com/MozillaFiredoge/hard-sphere-bridge/main/docs/assets/micro-meso-macro-overview.png)](https://github.com/MozillaFiredoge/hard-sphere-bridge#from-particles-to-fields)

*The left panel shows 2,048 particles. The other two use all 1,048,576. The Euler solution serves only as a reference.*

### [Aerodynamics4MC](https://github.com/MozillaFiredoge/Aerodynamics4MC-Core) ![GitHub stars](https://img.shields.io/github/stars/MozillaFiredoge/Aerodynamics4MC-Core?style=flat-square&label=Stars)

I built a wind and weather system for Minecraft. The server maintains a shared, large-scale weather simulation. Clients can run a finer fluid simulation locally to visualize airflow around structures. Other mods can sample the wind through a [Java API](https://github.com/MozillaFiredoge/Aerodynamics4MC-Core#wind-sampling-api-for-mod-developers).

![Aerodynamics4MC flight test in Minecraft showing the wing profile, angle of attack, lift, and drag in real time.](https://raw.githubusercontent.com/MozillaFiredoge/Aerodynamics4MC-Core/95ac77881f2dcaa77372b1061d19ce2dcb2f1938/docs/flight_test_UI.gif)

### [Qwen3.5 · Gated DeltaNet State Precision](https://github.com/MozillaFiredoge/qwen35-gdn-fp16-lab) ![GitHub stars](https://img.shields.io/github/stars/MozillaFiredoge/qwen35-gdn-fp16-lab?style=flat-square&label=Stars)

In [experiments with llama.cpp](https://github.com/MozillaFiredoge/qwen35-gdn-fp16-lab/blob/main/README_EN.md), I stored the recurrent state in FP16 while keeping kernel arithmetic in FP32. On an RTX 3050 Ti Laptop GPU, this **halved the per-slot S cache from 48 to 24 MiB** for Qwen3.5-4B. Single-stream generation speed rose by just 0.79%, within run-to-run variation.

### [SmartVillager](https://github.com/MozillaFiredoge/SmartVillager) ![GitHub stars](https://img.shields.io/github/stars/MozillaFiredoge/SmartVillager?style=flat-square&label=Stars)

I built a reinforcement learning environment where you can join a Minecraft server and watch agents act as they train in real time. [Two experiments](https://github.com/MozillaFiredoge/SmartVillager/blob/main/docs/results.md) explore survival against a zombie with PPO and cooperative village defense with MAPPO. The server supports up to 256 solo arenas or 64 team arenas.

## How I work

**Physics → Numerical methods → Algorithms → Systems → Hardware**

When a simulation slows down or drifts away from a reference solution, I like tracing the problem across those layers. That can take me from the assumptions behind an equation to the way a CUDA kernel reads memory.

| Area | Tools and methods |
| --- | --- |
| Numerical simulation | Kinetic theory, lattice Boltzmann methods, particle dynamics |
| Performance engineering | C++, CUDA, OpenCL, SIMD / AVX2, profiling |
| Interactive systems | Java, Minecraft modding, Vulkan |
| Machine learning | Python, PyTorch, reinforcement learning, inference optimization |

[Watch my simulations and experiments on Bilibili](https://space.bilibili.com/11824929)

<details>
<summary>GitHub stats</summary>

<div align="center">

<img height="180em" src="https://github-stats-extended.vercel.app/api?username=MozillaFiredoge&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" alt="GitHub Stats" />
<img height="180em" src="https://github-stats-extended.vercel.app/api/top-langs/?username=MozillaFiredoge&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top Languages" />

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=MozillaFiredoge&theme=tokyonight&hide_border=true" alt="GitHub Streak" />

<br/>

</div>

</details>
