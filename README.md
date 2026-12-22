# Magicicada Chorus Rise // Topological & Spectral Observatory

[![Live Observatory](https://img.shields.io/badge/Live_Observatory-GitHub_Pages-96FF00?style=flat-square&logo=github&logoColor=06020A)](https://hhwolfling.github.io/Magicicada-Chorus-Rise/)
[![Shop & Portal](https://img.shields.io/badge/Atelier_Shop-HhWolfling-FF1453?style=flat-square)](https://hhwolfling.royalotter33.chatgpt.site/#shop)
[![Gumroad](https://img.shields.io/badge/Gumroad-Digital_Artifacts-D400FF?style=flat-square&logo=gumroad&logoColor=ffffff)](https://hhwolfling.gumroad.com/)
[![Code License: AGPL-3.0](https://img.shields.io/badge/Code-AGPL--3.0-00F5C8?style=flat-square)](https://www.gnu.org/licenses/agpl-3.0)
[![Visuals: CC BY-NC-SA 4.0](https://img.shields.io/badge/Math_%26_Visuals-CC_BY--NC--SA_4.0-FFD447?style=flat-square)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

> **Live Interactive Observatory:** [hhwolfling.github.io/Magicicada-Chorus-Rise](https://hhwolfling.github.io/Magicicada-Chorus-Rise/)  
> **Atelier & Shop:** [hhwolfling.royalotter33.chatgpt.site/#shop](https://hhwolfling.royalotter33.chatgpt.site/#shop) · [hhwolfling.gumroad.com](https://hhwolfling.gumroad.com/)

A non-linear phase-lock, topological geometry, and spectral DSP observatory coupling coprime periodical cicada cycles **(13, 17)**, non-Abelian braids **$B_3$**, 8D **octonionic Fano-plane** dynamics, **Sri Meru** stepped elevation harmonics, and **Kuramoto Sisterbrood** synchronization inside **Kepler's *Stella Octangula***.

Every WebGL engine runs directly in any modern browser as a self-contained HTML artifact—zero build step, built-in **4K PNG (`[S]`)** and **5-second seamless loop (`.webm`, `[R]`)** exporters, optional Web Audio synthesizers (`64.0 Hz` pilot / `65.41 Hz` C2 anchor / `432 Hz` shimmer), and a **`[PERF: ECO / HD] [E]`** toggle for smooth rendering on older hardware.

---

## Interactive WebGL Observatory Suite

| # | Engine | File | Default Palette & Signature Optical Mode |
| :-: | :--- | :--- | :--- |
| **00** | **Observatory Portal** | [`index.html`](./index.html) | **Spring Brood** (`#96FF00` / `#FF1453` / `#B8005C` / `#FFD447`) · Dual-filament $B_3$ commutator braid & Chladni petals |
| **01** | **Prime Torus Manifold ($T^2$)** | [`prime_torus_webgl.html`](./prime_torus_webgl.html) | **Magic Rainbow** · Sticky Candy + prime-cavitation air bubbles, 365nm Mineral Edge-Bleed, Fresnel shell & 360° astrolabe |
| **02** | **8D Octonion Fano Manifold** | [`octonionic_shader_webgl_v2.html`](./octonionic_shader_webgl_v2.html) | **Hadal Bioluminescence** · Opalescent Soap-Film thin-film iridescence, Ctenophore Biolume (Jellyfish Float) & C1/C2 sub-hum |
| **03** | **Sri Meru × 8D Octonion** | [`sri_meru_octonion_webgl_v2.html`](./sri_meru_octonion_webgl_v2.html) | **Mineral Glow (365nm UV)** · Laser Mineral Temple, 4 architectural camera views (`[V]`), Velvet Galaxy & subtle Indra's Net |
| **04** | **Stella Octangula // Kuramoto** | [`kuramoto_sisterbrood_webgl_v2.html`](./kuramoto_sisterbrood_webgl_v2.html) | **Spring Brood** · Dichroic Crystal *Stella Octangula*, GPU spherical-harmonic heart, 30 oscillators & phase-lock tether filaments |

### Shared Observatory Controls & Studio Hotkeys

* **Orbit & Zoom:** Drag to orbit · Scroll to zoom · `[0]` Reset camera view · `[C]` Toggle auto-orbit
* **Capture & Clean Framing:** `[H]` Hide/show HUD · `[S]` Export centered **3840 × 2160 (4K) PNG** · `[R]` Record clean **5-second `.webm` loop**
* **Performance & Audio:** `[E]` Toggle **`ECO` / `HD`** resolution scaling · `[M]` Toggle optional Web Audio synthesizer (silent by default)
* **Engine-Specific:** `[1–5]` Switch prime broods & `[X]` Scatter phases & `[T]` Toggle plasma tethers (*Stella Octangula*) · `[V]` Cycle 4 camera views (*Sri Meru*) · `[G]` Glass shell & `[A]` Astrolabe reticle (*Torus* / *Stella Octangula*)

---

## Core Mathematical & Optical Foundations

* **Non-Commutative Commutator Torque:** $\Phi = [H, C] = 2(H \times C) \neq 0$ (`Phi = [H, C] = 2 * (H x C) != 0`), coupling kinetic intent ($H$) and structural boundary constraints ($C$).
* **Coprime Brood Phase-Lock:** $\gcd(13, 17) = 1$ with 221-year emergence super-cycle (`gcd(13, 17) = 1`), generalized across `[7:11, 11:13, 13:17, 17:19, 23:29]`.
* **Kuramoto Order Parameter:** $r(t) e^{i\psi(t)} = \frac{1}{N} \sum_{j=1}^{N} e^{i\theta_j(t)}$ (`r(t) * exp(i * psi(t)) = (1 / N) * sum(exp(i * theta_j(t)))`), driving live coherence ignition toward $\Omega = 0$ laminar lock.
* **Thin-Film Optical Interference:** $\Delta = 2 n d \cos(\theta_t) + \frac{\lambda}{2}$ (`Delta = 2 * n * d * cos(theta_t) + (lambda / 2)`), powering iridescent soap-film membranes and dichroic crystal bevels.
* **LyMora Color Theory:** Pitch-black mineral voids (`#020205`–`#06020A`), blue-shifted strawberry/plum reds (`#FF1453`, `#B8005C`) under ACES Filmic tonemapping, and zero-mud cyclic spectral ordering ($S_{\text{mid}} > 0.50$).

---

## Theoretical Blueprints & Python DSP Modules

* [`HARMONIC_TOPOLOGY.md`](./HARMONIC_TOPOLOGY.md) — End-to-end mathematical pipeline from coprime broods & 8D octonions to the 10-voice Mahavidya STFT matrix.
* `mahavidya_dsp_profiles.py` — Deterministic 10-voice STFT commutator synthesizer ($\Phi = [Z_H, Z_C]$).
* `src/mixtum_dsp.py` — Non-linear STFT commutator relaxation pulse generator.
* `src/octonion_manifold_rotation.py` — 8D Fano-plane non-associative signal trajectory map.
* `src/binaural_braid_spatializer.py` — 3D ITD/ILD binaural acoustic spatializer for $B_3$ braid orbits.
* `src/lindblad_quantum_dissipator.py` — Open quantum Lindblad decoherence shield verification.
* `src/braid_group_b3.py` — 3D non-Abelian braid word $\sigma_1 \sigma_2^{-1} \sigma_1 \sigma_2^{-1}$ across `65.41 / 196 / 293.66 Hz`.
* `src/chladni_3d_volumetric_clean.py` — 3D volumetric standing-wave nodal isosurface chamber.

### Quick Local Run

No build tools required for the visual Observatory:

```bash
git clone https://github.com/HhWolfling/Magicicada-Chorus-Rise.git
cd Magicicada-Chorus-Rise
# Open index.html directly in any WebGL-capable browser, or serve locally:
python -m http.server 8000
```

---

## Connected HhWolfling Ecosystem

* [The-Commutator-Theorem](https://github.com/HhWolfling/The-Commutator-Theorem) — Formal statement of $\Phi = [H, C]$ emergent torque
* [Gematria-Primus-Lattice-Resonance](https://github.com/HhWolfling/Gematria-Primus-Lattice-Resonance) — Prime-weighted mod-29 harmonic lattices
* [Kuramoto-Braid-Glitch](https://github.com/HhWolfling/Kuramoto-Braid-Glitch) — Multi-braid phase-shifting matrices
* [HhWolfling Atelier & Shop](https://hhwolfling.royalotter33.chatgpt.site/#shop) · [Gumroad Digital Releases](https://hhwolfling.gumroad.com/)

---

## Author & Licensing

Designed and constructed by **Hanna Urbańska (`HhWolfling` / `LyMora`)**.  
* **Source Code:** [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0)  
* **Mathematical Formulations, Palettes & Visual Outputs:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
