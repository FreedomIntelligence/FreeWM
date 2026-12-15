<div align="center">

# FreeWM

### Towards Open-World Object-Interactive Video World Models

<p>
  <img src="https://img.shields.io/badge/Paper-Coming%20Soon-1f6feb?style=flat-square" alt="Paper">
  <img src="https://img.shields.io/badge/Project%20Page-Coming%20Soon-30363d?style=flat-square" alt="Project Page">
  <img src="https://img.shields.io/badge/Checkpoints-Coming%20Soon-30363d?style=flat-square" alt="Checkpoints">
  <img src="https://img.shields.io/badge/Streaming-57%20FPS%20%C2%B7%204--Step-2ea043?style=flat-square" alt="57 FPS">
  <img src="https://img.shields.io/badge/License-Apache%202.0-30363d?style=flat-square" alt="License">
</p>

<p>
  <strong>Beyond passive camera roaming.</strong> FreeWM moves video world models from ego-centric navigation to
  <em>real-time, semantically actionable, open-world object interaction</em> — click, drag, push, or steer arbitrary
  objects in arbitrary scenes with causal physical response and zero background hallucination.
</p>

</div>

---

<div align="center">
  <img src="assets/hero_teaser.gif" alt="FreeWM Hero Teaser" width="100%">
  <br>
  <sub>
    <strong>FreeWM in action.</strong> Clicking an actionable object (lamp, TV screen, closet door) triggers coherent physical and lighting dynamics, while clicking non-affordant background stays pixel-accurate and static.
    (<a href="assets/hero_teaser.mp4">Full-resolution MP4</a>)
  </sub>
</div>

---

## Highlights

- **Open-World Object-Centric Interaction** — Unifies spatial clicks, continuous drags, localized physical forces, and semantic user intent in a single causal video world model.
- **Semantically Actionable Control** — Breaks the *spatial shortcut* of naive point-conditioned video models: the exact same coordinate responds strictly according to object affordance and semantic intent (`0/16` held-out background false triggers, up to `-99.0%` counterfactual intent shutoff).
- **Real-Time Causal Streaming** — Runs strictly causal 4-step autoregressive rollouts (`pre-trigger diff = 0.00000`) at **57+ FPS** steady throughput and **~565 ms** end-to-end *Event → First-Correct-RGB* latency (`14.0 GiB` peak VRAM).
- **Built to Scale** — Designed around a unified factorized affordance formulation and automated counterfactual data engine for large-scale open-world interaction scaling.

---

## Demos

### 1. Semantically Actionable Counterfactual Control

A raw pixel coordinate $(x, y)$ is semantically under-determined. FreeWM binds spatial geometry to open-world visual-language affordance so that **the exact same click coordinate** activates under positive intent, stays completely silent under negative intent, and ignores non-affordant background clicks.

<div align="center">
  <img src="assets/demo_semantic_control.png" alt="Semantically Actionable Counterfactual Control" width="100%">
</div>

---

### 2. Physical Impulse & Multi-Object Dynamics

Beyond discrete state toggles, FreeWM models continuous physical impulses and multi-object interactions within the same unified spatial conditioning space.

<div align="center">
  <img src="assets/demo_physics.gif" alt="Physical Impulse and Multi-Object Dynamics" width="100%">
  <br>
  <sub>
    Chain-reaction domino collapse (left) and localized multi-object force dynamics (right).
    (<a href="assets/demo_physics.mp4">Full-resolution MP4</a>)
  </sub>
</div>

---

### 3. Zero-Shot Open-World Generalization

Evaluated on strictly held-out open-world scenes (`OpenVid`), FreeWM's 4-step streaming model triggers localized foreground response while keeping background clicks completely static (`0/16` false triggers) and preserving crisp scene details through long horizons.

<div align="center">
  <img src="assets/demo_unseen_openworld.png" alt="Zero-Shot Open-World Generalization" width="100%">
</div>

---

## Performance Snapshot

All numbers below are measured from a **single 4-step causal streaming checkpoint** (`S=4`, `CFG=1.0`, `pre-trigger = 0.00000`) on 2×H20Z heterogeneous streaming inference:

| Capability | Metric | FreeWM (Single 4-Step Model) |
| :--- | :--- | :---: |
| **Real-Time Streaming** | Steady Throughput / Chunk Latency | **`57.5 FPS`** (`220.4 ms / 12f chunk`) |
| **Interactive Responsiveness** | Event → First-Correct-RGB P50 | **`564.8 ms`** (`0` stale drops, `14.0 GiB` VRAM) |
| **Hallucination Resistance** | Held-Out Open-World Background False Triggers | **`0 / 16` (`0.0%`)** |
| **Counterfactual Semantic Control** | Same-Coordinate `Intent-Off` Suppression | **`-99.0%`** (TV) · **`-95.3%`** (Lamp, median) |

---

## Release Roadmap

- [x] Project preview & interactive visual demos
- [ ] Technical report & scaling study
- [ ] Real-time streaming inference engine & interactive web playground
- [ ] Scaled pretrained checkpoints
- [ ] Open-world object-interaction evaluation benchmark

---

## Citation

If you find FreeWM useful for your research, please consider citing:

```bibtex
@misc{freewm2026,
  title  = {FreeWM: Towards Open-World Object-Interactive Video World Models},
  author = {FreeWM Team},
  year   = {2026}
}
```

## Acknowledgements

FreeWM builds upon the open-source research ecosystem including [Wan2.2](https://github.com/Wan-Video/Wan2.2), [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL), and streaming latent video codecs.
