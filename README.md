<div align="center">

<h1>FreeWM</h1>

<h3><em>Towards Open-World Object-Interactive Video World Models</em></h3>

<p>
  <img src="https://img.shields.io/badge/Status-Work%20in%20Progress-B8533E?style=for-the-badge" alt="Work in Progress">
  <img src="https://img.shields.io/badge/Technical%20Report-Coming%20Soon-1F3A5F?style=for-the-badge&logo=arxiv&logoColor=white" alt="Technical Report">
  <img src="https://img.shields.io/badge/Project%20Page-Coming%20Soon-3F3F46?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Project Page">
  <img src="https://img.shields.io/badge/Code%20%26%20Weights-Coming%20Soon-3F3F46?style=for-the-badge&logo=huggingface&logoColor=white" alt="Code and Weights">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-3F3F46?style=for-the-badge" alt="License"></a>
</p>

<p align="center" width="84%">
  <strong>Moving video world models beyond passive camera roaming.</strong><br>
  FreeWM aims to enable <em>real-time, semantically grounded, open-world object interaction</em> — click, drag, push, or steer
  objects directly in arbitrary scenes with coherent physical response and faithful background preservation.
</p>

<br>

<img src="assets/hero_teaser.gif" alt="FreeWM Early Research Preview" width="100%">
<p>
  <sub>
    <strong>Early Research Preview (WIP).</strong> Clicking actionable targets (ceiling lamp, TV screen, closet door) triggers coherent
    lighting and physical state transitions, while clicking non-affordant background remains static.
    &nbsp;·&nbsp; <a href="assets/hero_teaser.mp4">Watch full-resolution MP4 ↗</a>
  </sub>
</p>

</div>

> [!NOTE]
> **Work in Progress:** FreeWM is currently under active research and development at [FreedomIntelligence](https://github.com/FreedomIntelligence). This repository serves as an early project preview — the technical report, training and streaming inference codebase, interactive demo, and model weights will be released here as development progresses.

---

## ✨ Why FreeWM?

Existing video world models excel at ego-centric navigation (*camera / WASD*), but treat the world as a passive backdrop you can only walk through. Moving to **object-centric interaction** introduces a fundamental challenge: *a raw pixel coordinate* `(x, y)` *is semantically under-determined* — clicking a lamp, a door, a cup, or an empty wall should never mean the same thing.

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h4>🎯 Object-Centric Interaction</h4>
      Unifies discrete clicks, continuous drags, localized physical impulses, and semantic user intent in one open-world video model.
    </td>
    <td width="33.3%" valign="top">
      <h4>🧠 Semantically Actionable</h4>
      Grounds spatial cues in visual-language affordance and user intent — distinguishing actionable objects from passive backgrounds and respecting counterfactual intent.
    </td>
    <td width="33.3%" valign="top">
      <h4>⚡ Real-Time Causal Streaming</h4>
      Designed for strictly causal autoregressive video generation with low-latency interactive responsiveness and crisp long-horizon consistency.
    </td>
  </tr>
</table>

---

## 🧩 Core Design Principles

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🔗 Geometry–Semantics Decoupling</h4>
      Naively mixing semantic conditioning with local spatial control often leads to spatial shortcuts or degraded responsiveness. FreeWM decouples <em>where</em> to act (pixel-aligned spatial geometry) from <em>whether and how</em> the scene should respond (visual-language affordance and semantic intent), suppressing spurious background motion while preserving vivid object dynamics.
    </td>
    <td width="50%" valign="top">
      <h4>🌊 Counterfactual Grounding &amp; Causal Streaming</h4>
      Standard video datasets exhibit strong selection bias—every tracked cue correlates with motion. FreeWM pairs counterfactual spatial and intent supervision with strictly causal streaming generation so pre-interaction frames remain untouched and live user actions propagate with low latency.
    </td>
  </tr>
</table>

---

## 🎬 Early Visual Previews

> *The previews below are captured from ongoing research prototypes and are subject to active scaling and refinement.*

### 01 · Semantically Grounded Counterfactual Control

The exact same spatial click coordinate produces fundamentally different physical outcomes depending on object affordance and user intent: clicking the ceiling lamp activates realistic warm lighting, issuing a negative intent (*"do not activate"*) on the **exact same coordinate** cleanly suppresses the response, and clicking non-affordant background glass stays static.

<div align="center">
  <img src="assets/demo_semantic_control.png" alt="Semantically Grounded Counterfactual Control" width="100%">
</div>

<br>

### 02 · 4-Step Directional Physical Impulse (Deformable &amp; Rigid)

Generated directly by our **4-step real-time distilled model**, the same spatial conditioning space resolves both continuous elastic deformation and 180° directional impulse reversals: pushing the potted carnation induces elastic bending and rebound while zero force keeps it upright; reversing the impulse on the rigid sphere launches it in the opposite direction and triggers a secondary collision.

<div align="center">
  <img src="assets/demo_directional_force.gif" alt="4-Step Directional Physical Impulse on Deformable Plant and Rigid Spheres" width="100%">
  <p>
    <sub>
      <strong>4-Step Real-Time Counterfactual Physics.</strong> Top: deformable plant under applied impulse (+F) vs. zero force (No-Op). Bottom: rigid-body sphere under forward impulse (+F) vs. 180° reversed impulse (−F).
      &nbsp;·&nbsp; <a href="assets/demo_directional_force.mp4">Watch full-resolution MP4 ↗</a>
    </sub>
  </p>
</div>

<br>

### 03 · 4-Step Same-Frame Multi-Object Selectivity

Starting from the exact same initial frame in a multi-object indoor scene, clicking distinct targets selectively activates each localized region (overhead kitchen illumination vs. centered hearth glow) while No-Op leaves the entire scene unchanged — all synthesized in **4 denoising steps**.

<div align="center">
  <img src="assets/demo_multi_object.gif" alt="4-Step Same-Frame Multi-Object Selectivity" width="100%">
  <p>
    <sub>
      <strong>4-Step Same-Frame Multi-Object Isolation.</strong> Left: click target A (overhead lighting). Center: click target B (localized hearth glow). Right: no interaction (scene unchanged).
      &nbsp;·&nbsp; <a href="assets/demo_multi_object.mp4">Watch full-resolution MP4 ↗</a>
    </sub>
  </p>
</div>

<br>

### 04 · 4-Step Long-Horizon Causal KV Streaming (165 Frames · 10.2s)

With strictly causal KV-cached streaming, our **4-step model** sustains sharp, drift-free visual fidelity across **165 autoregressive frames (10.2 seconds)**: clicking the actionable ceiling lamp maintains persistent warm illumination throughout the horizon, whereas clicking non-affordant background glass remains static for the full rollout.

<div align="center">
  <img src="assets/demo_long_horizon_kv.gif" alt="4-Step 165-Frame Long-Horizon Causal KV Streaming" width="100%">
  <p>
    <sub>
      <strong>10.2-Second Autoregressive KV Streaming (4-Step).</strong> Left: actionable ceiling lamp click persists across 165 frames. Right: non-affordant background click remains static across 165 frames.
      &nbsp;·&nbsp; <a href="assets/demo_long_horizon_kv.mp4">Watch full-resolution MP4 ↗</a>
    </sub>
  </p>
</div>

<br>

### 05 · Chain-Reaction &amp; Multi-Object Physical Dynamics

Within the same unified spatial conditioning space, FreeWM captures continuous rigid-body dynamics—from chain-reaction domino collapse to localized multi-object force impulses.

<div align="center">
  <img src="assets/demo_physics.gif" alt="Physical Impulse and Multi-Object Dynamics" width="100%">
  <p>
    <sub>
      Chain-reaction domino collapse (left) and localized multi-object force dynamics (right).
      &nbsp;·&nbsp; <a href="assets/demo_physics.mp4">Watch full-resolution MP4 ↗</a>
    </sub>
  </p>
</div>

---

## 🌐 FreeWM Family

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h4>🎯 FreeWM</h4>
      <sub><code>Core · Work in Progress</code></sub><br><br>
      Open-world object-interactive neural video world model — click, drag, push, and semantically steer objects in real time.
    </td>
    <td width="33.3%" valign="top">
      <h4>⚡ FreeWM-Stream</h4>
      <sub><code>Infra · In Progress</code></sub><br><br>
      Low-latency causal streaming serving engine and live interactive web playground.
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

- [x] **Early Project Preview** — Visual showcase & core research overview
- [ ] **Technical Report & Scaling** — Full methodology, ablations & open-world scaling
- [ ] **Real-Time Streaming & Interactive Demo** — Low-latency causal serving engine & interactive web playground
- [ ] **Code & Pretrained Checkpoints** — Training/inference codebase and open-world object-interactive weights
- [ ] **Multi-Turn & Multi-Intent Control** — Same-object multi-outcome intent steering & long-horizon state persistence
- [ ] **Open-World Evaluation Benchmark** — Held-out object-interaction, counterfactual affordance & live latency benchmark
- [ ] **Future Work · Agentic 3D Worlds** — Reconstructing explicit, programmable & physically interactive 3D scenes from video via VLM agents

---

## 📝 Citation

If you find FreeWM inspiring or useful for your research, please consider citing:

```bibtex
@misc{freewm2026,
  title  = {FreeWM: Towards Open-World Object-Interactive Video World Models},
  author = {FreeWM Team, FreedomIntelligence},
  year   = {2026}
}
```

## 🙏 Acknowledgements

FreeWM builds upon the open-source video generation, vision-language modeling, and streaming video codec ecosystems.
