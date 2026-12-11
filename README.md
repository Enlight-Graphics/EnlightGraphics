<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/wordmark-light.svg">
  <img src="assets/wordmark-light.svg" width="460" alt="Enlight">
</picture>

A graphics engine for Grand Theft Auto: San Andreas.

**English** / [Русский](README.ru.md)

**[Download Enlight](https://github.com/Enlight-Graphics/EnlightGraphics/releases)** &nbsp; / &nbsp; [Official website](https://enlight.graphics)

<a href="assets/province-day.webp"><img src="assets/province-day.webp" width="100%" alt="Enlight — MTA Province, daylight" /></a>

## Overview

Enlight introduces a new rendering system to San Andreas, with reworked lighting, shadows, reflections and atmospheric effects, significantly expanding the game's graphics capabilities.

The project brings modern graphics technologies to San Andreas, including Ray Tracing, Path Tracing, and NVIDIA DLSS and AMD FSR with support for image reconstruction and frame generation.

## Graphics and technologies

Enlight combines rasterization and ray tracing.

### Lighting and shadows

- **Global Illumination (GI)** — indirect lighting using light probes or ray tracing.
- **Path Tracing** — hybrid and full modes for simulating light transport and multiple light bounces.
- **Shadows** — cascaded shadow maps (CSM) and ray-traced shadows from the sun and local light sources.
- **Ambient Occlusion** — RTAO and a screen-space alternative (SSAO) for contact shading.

### Reflections and water

Screen-space reflections (SSR), ray-traced reflections (DXR) and dynamic cubemaps for vehicles and water.

### Atmosphere and weather

- Volumetric clouds with sunlight scattering, cloud shadows and wind-driven movement.
- Volumetric fog, atmospheric haze and sun shafts.
- Weather ranging from clear skies to rain and thunderstorms.

### Image reconstruction and frame generation

- **NVIDIA DLSS** — Super Resolution, Frame Generation, DLAA.
- **AMD FSR** — FSR 3.1 and FSR 1.0 upscaling, with FSR Frame Generation available separately.

### Rendering API

The current rendering API is DirectX 12 with DXR. Enlight renders the game world in its own window, in a separate 64-bit process.

> [!NOTE]
> Feature availability depends on the release and GPU.

<a href="assets/province-evening.webp"><img src="assets/province-evening.webp" width="100%" alt="Enlight — MTA Province, evening lighting" /></a>

## Releases

Installation instructions, requirements and changes are included in each release. Enlight is distributed as binaries; its source code is not published.

[Download Enlight](https://github.com/Enlight-Graphics/EnlightGraphics/releases)

## Community

[Discord](https://discord.gg/BjYYfeYXV) — Community and feedback  
[Telegram](https://t.me/enlightgraphics) / [VK](https://vk.ru/enlightgraphics) — News and updates

---

<sub>Enlight is an independent project and is not affiliated with Rockstar Games or Take-Two Interactive.</sub>
