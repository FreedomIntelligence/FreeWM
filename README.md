<div align="center">

<img src="assets/header_banner.png" alt="FreeWM: Towards Open-World Object-Interactive Video World Models" width="90%">

<br>

<p>
  <a href="#demos"><img src="https://img.shields.io/badge/Streaming-57.5%20FPS%20%C2%B7%204--Step-1F3A5F?style=for-the-badge" alt="57.5 FPS"></a>
  <img src="https://img.shields.io/badge/Technical%20Report-Coming%20Soon-B8533E?style=for-the-badge&logo=arxiv&logoColor=white" alt="Paper">
  <img src="https://img.shields.io/badge/Project%20Page-Coming%20Soon-3F3F46?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Project Page">
  <img src="https://img.shields.io/badge/Checkpoints-Coming%20Soon-3F3F46?style=for-the-badge&logo=huggingface&logoColor=white" alt="Checkpoints">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-3F3F46?style=for-the-badge" alt="License"></a>
</p>

<p align="center" width="84%">
  <strong>Moving video world models beyond passive camera roaming.</strong><br>
  FreeWM enables <em>real-time, semantically grounded, open-world object interaction</em> — click, drag, push, or steer
  objects directly in arbitrary scenes with coherent physical response and zero background hallucination.
</p>

<br>

<img src="assets/hero_teaser.gif" alt="FreeWM Flagship Teaser" width="100%">
<p>
  <sub>
    <strong>FreeWM Preview.</strong> Clicking actionable targets (ceiling lamp, TV screen, closet door) triggers coherent
    lighting and physical state transitions, while clicking non-affordant background stays pixel-accurate and static.
    &nbsp;·&nbsp; <a href="assets/hero_teaser.mp4">Watch full-resolution MP4 ↗</a>
  </sub>
</p>

</div>

---

## 📊 At a Glance

All numbers below are measured from a **single 4-step causal streaming model** on heterogeneous 2×H20Z inference:

<table>
  <tr>
    <td align="center" width="25%">
      <h3>⚡ 57.5 FPS</h3>
      <sub>Steady 4-step causal streaming<br>(14.0 GiB peak VRAM)</sub>
    </td>
    <td align="center" width="25%">
      <h3>⏱️ 565 ms</h3>
      <sub>Event → First-Correct-RGB P50<br>(0 stale drops, strict causal)</sub>
    </td>
    <td align="center" width="25%">
      <h3>🛡️ 0 / 16 (0%)</h3>
      <sub>Held-out open-world<br>background false triggers</sub>
    </td>
    <td align="center" width="25%">
      <h3>🧠 −99.0%</h3>
      <sub>Same-coordinate counterfactual<br>intent shutoff (TV · Lamp −95.3%)</sub>
    </td>
  </tr>
</table>

---

## ✨ Why FreeWM?

Existing video world models excel at ego-centric navigation (*camera / WASD*), but treat the world as a passive backdrop you can only walk through. Moving to **object-centric interaction** introduces a fundamental challenge: *a raw pixel coordinate $(x, y)$ is semantically under-determined* — clicking a lamp, a door, a cup, or an empty wall should never mean the same thing.

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h4>🎯 Object-Centric Interaction</h4>
      Unifies discrete clicks, continuous drags, localized physical impulses, and semantic user intent in one open-world video model.
    </td>
    <td width="33.3%" valign="top">
      <h4>🧠 Semantically Actionable</h4>
      Grounds spatial cues in visual-language affordance and intent — breaking naive spatial shortcuts so background clicks (<code>0/16</code> false triggers) and suppressed intents stay silent.
    </td>
    <td width="33.3%" valign="top">
      <h4>⚡ Real-Time Causal Streaming</h4>
      Strictly causal 4-step autoregressive generation running at <strong>57.5 FPS</strong> with sub-second end-to-end interactive response and crisp long-horizon consistency.
    </td>
  </tr>
</table>

---

## 🧩 Core Design Principles

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🔗 Geometry–Semantics Decoupling</h4>
      Naively concatenating VLM features into cross-attention is easily overridden by strong local spatial control heads, while forcing spatial heads to absorb static negatives degrades foreground responsiveness. FreeWM decouples <em>where</em> to act (pixel-aligned geometry) from <em>whether and how</em> the scene should respond (visual-language affordance gating &amp; native semantic projection), cutting background false triggers to <strong>0/16</strong> and reaching up to <strong>−99.0%</strong> same-coordinate intent suppression without sacrificing object responsiveness.
    </td>
    <td width="50%" valign="top">
      <h4>🌊 Counterfactual Grounding &amp; Causal Streaming</h4>
      Ordinary video datasets exhibit strong selection bias—every tracked cue correlates with motion. FreeWM pairs counterfactual spatial and intent interventions with decoupled 4-step causal streaming distillation and asynchronous VLM/VAE serving, keeping pre-interaction frames strictly untouched while delivering <strong>57.5 FPS</strong> steady throughput and <strong>565 ms</strong> interactive RGB latency.
    </td>
  </tr>
</table>

---

## 🎬 Demos

### 01 · Semantically Grounded Counterfactual Control

The exact same spatial click coordinate produces fundamentally different physical outcomes depending on object affordance and semantic intent: clicking the ceiling lamp activates realistic warm lighting, issuing a negative intent (*"do not activate"*) on the **exact same coordinate** cleanly suppresses motion (**−99.0%** on TV, **−95.3%** median on Lamp), and clicking non-affordant glass stays completely static.

<div align="center">
  <img src="assets/demo_semantic_control.png" alt="Semantically Grounded Counterfactual Control" width="100%">
</div>

<br>

### 02 · Physical Impulse &amp; Multi-Object Dynamics

Within the same unified spatial conditioning space, FreeWM captures continuous physical dynamics—from chain-reaction rigid-body collapse to localized multi-object force impulses.

<div align="center">
  <img src="assets/demo_physics.gif" alt="Physical Impulse and Multi-Object Dynamics" width="100%">
  <p>
    <sub>
      Chain-reaction domino collapse (left) and localized multi-object force dynamics (right).
      &nbsp;·&nbsp; <a href="assets/demo_physics.mp4">Watch full-resolution MP4 ↗</a>
    </sub>
  </p>
</div>

<br>

### 03 · Zero-Shot Open-World Generalization

Evaluated on strictly held-out unseen open-world scenes, FreeWM's 4-step streaming model triggers localized foreground motion upon clicking interactive subjects while maintaining **0/16 (0.0%)** background false triggers and crisp textures across the rollout.

<div align="center">
  <img src="assets/demo_unseen_openworld.png" alt="Zero-Shot Open-World Generalization" width="100%">
</div>

---

## 📈 Quantitative Analysis

### Controlled Architectural Ablation

Evaluated under the exact same Wan2.2-5B backbone and causal protocol, FreeWM's factorized affordance gating eliminates background false triggers (**0/16**) while preserving crisp foreground response and **−96.2% / −99.0%** same-coordinate intent shutoff—without the foreground collapse seen in text-only counterfactual training.

<div align="center">
  <img src="assets/chart_ablation.png" alt="Controlled Architectural Ablation" width="100%">
</div>

<br>

### Real-Time Causal Streaming Latency

Combining 4-step causal distillation with heterogeneous 2×H20Z execution (`TAEW2.2` streaming decode + asynchronous `SinglePass Qwen3-VL` structured RoI prefill overlapped behind chunk boundary wait) compresses end-to-end *Event → First-Correct-RGB* latency by **3.7×** down to **565 ms** at **57.5 FPS** steady throughput (`0 ms` VLM stall, `14.0 GiB` peak VRAM).

<div align="center">
  <img src="assets/chart_latency_breakdown.png" alt="Real-Time Streaming Latency Breakdown" width="100%">
</div>

---

## 🌐 FreeWM Family

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h4>🎯 FreeWM</h4>
      <sub><code>Core · Preview</code></sub><br><br>
      Open-world object-interactive neural video world model — click, drag, push, and semantically steer objects in real time (<strong>57.5 FPS</strong>, 4-step causal streaming).
    </td>
    <td width="33.3%" valign="top">
      <h4>⚡ FreeWM-Stream</h4>
      <sub><code>Infra · In Progress</code></sub><br><br>
      Low-latency causal streaming serving engine, heterogeneous async VLM/VAE execution pipeline, and live interactive web playground.
    </td>
    <td width="33.3%" valign="top">
      <h4>🧊 FreeWM-3D</h4>
      <sub><code>Future Exploration</code></sub><br><br>
      Agentic video-to-3D reconstruction — leveraging VLM agents and 3D toolchains to build explicit, programmable, and physically persistent interactive 3D worlds.
    </td>
  </tr>
</table>

---

## 📋 Todo

- [x] **Project Preview** — Interactive visual showcase & core design overview
- [ ] **Technical Report & Scaling** — Full method, counterfactual ablations & open-world data/compute scaling
- [ ] **Real-Time Streaming Infra** — Low-latency causal serving engine, async VLM/VAE pipeline & interactive web playground
- [ ] **Pretrained Checkpoints** — Scaled open-world object-interactive world model weights
- [ ] **Multi-Turn & Multi-Intent Control** — Same-object multi-outcome intent steering & long-horizon multi-turn state persistence
- [ ] **Open-World Evaluation Benchmark** — Held-out object-interaction, counterfactual affordance & live latency benchmark
- [ ] **Future Work · Agentic 3D Worlds** — Reconstructing explicit, programmable & physically interactive 3D scenes from video via VLM agents

---

## 📝 Citation

If you find FreeWM inspiring or useful for your research, please consider citing:

```bibtex
@misc{freewm2026,
  title  = {FreeWM: Towards Open-World Object-Interactive Video World Models},
  author = {FreeWM Team},
  year   = {2026}
}
```

## 🙏 Acknowledgements

FreeWM builds upon the open-source video generation and multimodal ecosystem, including [Wan2.2](https://github.com/Wan-Video/Wan2.2), [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL), and streaming latent video codecs.
