<div align="center">

# FreeWM

### Towards Open-World Object-Interactive Video World Models

<p>
  <img src="https://img.shields.io/badge/Paper-Coming%20Soon-1f6feb?style=flat-square" alt="Paper">
  <img src="https://img.shields.io/badge/Project%20Page-Coming%20Soon-30363d?style=flat-square" alt="Project Page">
  <img src="https://img.shields.io/badge/Checkpoints-Coming%20Soon-30363d?style=flat-square" alt="Checkpoints">
  <img src="https://img.shields.io/badge/License-Apache%202.0-30363d?style=flat-square" alt="License">
</p>

<p>
  <strong>Beyond passive camera roaming.</strong> FreeWM brings real-time, semantically grounded object interaction
  to open-world video world models — click, drag, push, or steer objects directly in a scene and watch the world
  respond naturally.
</p>

</div>

---

<div align="center">
  <img src="assets/hero_teaser.gif" alt="FreeWM Hero Teaser" width="100%">
  <br>
  <sub>
    Clicking actionable objects triggers coherent physical and lighting dynamics, while background clicks remain static.
    (<a href="assets/hero_teaser.mp4">MP4</a>)
  </sub>
</div>

---

## Highlights

- **Open-World Object Interaction** — Supports clicks, drags, physical impulses, and semantic intent in a single interactive video world model.
- **Semantically Actionable** — Understands what can be interacted with and what the user intends, avoiding hallucinated background motion.
- **Real-Time Causal Streaming** — Generates strictly causal video responses in real time for live interactive sessions.

---

## Demos

### Semantically Grounded Control

The same click coordinate responds differently depending on object affordance and user intent.

<div align="center">
  <img src="assets/demo_semantic_control.png" alt="Semantically Grounded Control" width="100%">
</div>

---

### Physical Dynamics

Continuous physical impulses and multi-object interactions within the same framework.

<div align="center">
  <img src="assets/demo_physics.gif" alt="Physical Dynamics" width="100%">
  <br>
  <sub>
    Chain-reaction collapse (left) and localized force manipulation (right).
    (<a href="assets/demo_physics.mp4">MP4</a>)
  </sub>
</div>

---

### Open-World Generalization

Localized foreground response on unseen scenes while keeping non-interactive background regions static.

<div align="center">
  <img src="assets/demo_unseen_openworld.png" alt="Open-World Generalization" width="100%">
</div>

---

## Roadmap

- [x] Project preview & interactive demos
- [ ] Technical report
- [ ] Inference code & interactive playground
- [ ] Pretrained checkpoints & evaluation benchmark

---

## Citation

```bibtex
@misc{freewm2026,
  title  = {FreeWM: Towards Open-World Object-Interactive Video World Models},
  author = {FreeWM Team},
  year   = {2026}
}
```
