# Spatial Audio Extended — Wiki

> **Version 2.3.9** · by [danikakes](https://github.com/Danikakes) · Godot 4.6

**Spatial Audio Extended** is an advanced, drop-in replacement for Godot's built-in `AudioStreamPlayer3D` that adds physically-inspired, real-time spatial audio effects to your 3D games.

---

## Features

| Feature | Description |
|---|---|
| **Volume Attenuation** | Multiple falloff curves (Linear, Logarithmic, Inverse, Natural Sound, and user-defined) with configurable inner/outer radii |
| **Room Size Reverb** | Omni-directional raycasts estimate room size and apply reverb automatically |
| **Wall Occlusion** | Multi-wall detection with material-based lowpass filtering and volume reduction |
| **Air Absorption** | Distance-based high-frequency rolloff for realism at range |
| **Sound Speed Delay** | Realistic propagation delay for one-shot sounds (gunshots, explosions, etc.) |
| **Acoustic Materials** | Physics-based surface properties (absorption, scattering, transmission) with 11 built-in presets |
| **Debug Overlay** | Runtime HUD, in-editor ray visualisation, radius wireframes, and A/B effect toggle |
| **Rich Signals** | Zone transitions, occlusion, reverb, air absorption, playback, and diagnostics |

---

## Quick Links

- **[[2. Installation]]** — Installing the plugin and enabling it in your project
- **[[3. Getting Started]]** — Your first `SpatialAudioPlayer3D` in 5 minutes
- **[[4. SpatialAudioPlayer3D Reference]]** — All exported properties and methods
- **[[5. AcousticBody Reference]]** — Giving surfaces acoustic properties
- **[[6. AcousticMaterial Reference]]** — Absorption, scattering, and transmission settings
- **[[7. Material Presets]]** — The 11 built-in acoustic material presets
- **[[8. Signals Reference]]** — Every signal, with arguments and use cases
- **[[9. Debug Tools]]** — In-editor visualisation and runtime overlay
- **[[10. Tips & Recipes]]** — Common patterns and performance advice

---

## Node Overview

```
SpatialAudioPlayer3D ← drop-in replacement for AudioStreamPlayer3D
├── (internal raycasts created automatically)
└── …

CollisionObject3D / CSGShape3D (your wall, floor, prop…)
└── AcousticBody ← add this to give the surface sound properties
 └── [AcousticMaterial] ← assign a preset .tres or create your own
```

---

## Compatibility

- **Godot 4.x** (developed and tested on Godot 4.6+)
- Works with all renderer backends (Forward+, Mobile, Compatibility)
- `@tool` — live preview in the editor
