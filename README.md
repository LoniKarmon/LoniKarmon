<p align="center">
  <a href="https://github.com/LoniKarmon"><img src="assets/banner.svg" alt="LoniKarmon — AI inference engines, game recompilations, C/C++ systems. Every PR verified on real hardware, merges welcome." width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/Niko1221/Strata/pull/8120"><img src="https://img.shields.io/badge/Strata_PR_%238120-ready_for_review-238636?style=flat-square&logo=github&logoColor=white" alt="Strata PR #8120 — ready for review"></a>
  <img src="https://img.shields.io/badge/C%2B%2B-inference_engine-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++ inference engine">
  <img src="https://img.shields.io/badge/C-systems-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C systems">
  <img src="https://img.shields.io/badge/reverse_engineering-BOTW_recomp-6E40C9?style=flat-square&logo=gnometerminal&logoColor=white" alt="Reverse engineering — BOTW recomp">
</p>

---

## Ready to merge

**[Strata #8120](https://github.com/Niko1221/Strata/pull/8120)** — *serve: an unlisted Qwen4 GGUF name keeps the MTP sidecar the config names*

A focused engine fix: when a Qwen4 GGUF ships under a name the model list doesn't know, the MTP sidecar resolution follows the config instead of silently mismatching. Small diff, clear failure mode, covered by the existing serve path — **a second pair of eyes on this one is all it needs.**

## What I build in the open

| | |
|---|---|
| **[Strata](https://github.com/Niko1221/Strata)** | Big AI models on any consumer hardware — one-click installs, C++ inference engine across Intel / AMD / Nvidia / Apple. I work the engine side: serve path, install jobs, platform draft layers. |
| **[SavageWindRecomp](https://github.com/LoniKarmon/SavageWindRecomp)** | Static recompilation of *Zelda: Breath of the Wild* (Switch v1.9.0) for Windows & Linux — Ghidra, RE, making a console game run natively. |
| **[C-file-manager](https://github.com/LoniKarmon/C-file-manager)** · **[C-Linked-List](https://github.com/LoniKarmon/C-Linked-List)** · **[Chat-Website-React-Express](https://github.com/LoniKarmon/Chat-Website-React-Express)** | Foundations: a file manager in C, C++ data-structure work, and a real-time React/Express chat app. |

## How I work

- **Small, focused PRs** — one change each, descriptive titles, the "why" spelled out.
- **Verified before submission** — built and exercised on the actual target platform, not just "looks right".
- **Docs and tests travel with the fix.**

## Hand me work

Maintaining a **C/C++ engine, a game-recomp project, or anything that needs reverse engineering**? Open an issue or ping me on [#8120](https://github.com/Niko1221/Strata/pull/8120) — I'll take a scoped task and prove it out.

<p align="center"><sub>Public activity only — most of my day job lives in private repos. This is what I'm proud to point at.</sub></p>