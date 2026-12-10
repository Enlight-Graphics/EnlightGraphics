<div align="center">

<img src="https://raw.githubusercontent.com/Enlight-Graphics/.github/main/profile/assets/logo.png" width="120" alt="Enlight Graphics">

<h1>Enlight</h1>

<p>A graphics engine for Grand Theft Auto: San Andreas.</p>

<a href="https://enlight.graphics"><img src="https://img.shields.io/badge/Website-149DB5?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"></a>
<a href="https://discord.gg/BjYYfeYXV"><img src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
<a href="https://t.me/enlightgraphics"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a>
<a href="https://vk.ru/enlightgraphics"><img src="https://img.shields.io/badge/VK-0077FF?style=flat-square&logo=vk&logoColor=white" alt="VK"></a>

<p><b>English</b> · <a href="README.ru.md">Русский</a></p>

</div>

<p align="center"><a href="https://github.com/Enlight-Graphics/EnlightGraphics/releases"><img src="https://img.shields.io/github/v/release/Enlight-Graphics/EnlightGraphics?style=flat-square&color=149DB5" alt="Release"></a> <a href="https://github.com/Enlight-Graphics/EnlightGraphics/releases"><img src="https://img.shields.io/github/downloads/Enlight-Graphics/EnlightGraphics/total?style=flat-square&color=149DB5" alt="Downloads"></a> <img src="https://img.shields.io/badge/platform-Windows-0078D4?style=flat-square" alt="Windows"></p>

<p align="center"><a href="#download">Download</a> · <a href="#graphics-and-technologies">Features</a> · <a href="#gallery">Gallery</a> · <a href="#community">Community</a></p>

## Overview

Enlight introduces a new rendering system to San Andreas, with reworked lighting, shadows, reflections and atmospheric effects, significantly expanding the game's graphics capabilities.

The project brings modern graphics technologies to San Andreas, including Ray Tracing, Path Tracing, and NVIDIA DLSS and AMD FSR with support for image reconstruction and frame generation.

## Download

<p align="center">
<a href="https://github.com/Enlight-Graphics/EnlightGraphics/releases"><img src="https://img.shields.io/badge/Download_on_GitHub-149DB5?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Releases"></a>
<a href="https://enlight.graphics"><img src="https://img.shields.io/badge/Official_website-149DB5?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official website"></a>
</p>

See the release notes for installation and requirements. Enlight is distributed as binaries; its source code is not published.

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

## Gallery

<!-- Add real screenshots under assets/screenshots/ and uncomment:
<p align="center"><img src="assets/screenshots/cover.webp" width="100%" alt="Enlight gameplay"></p>
<table><tr><td><img src="assets/screenshots/lighting.webp" alt="Lighting"></td><td><img src="assets/screenshots/atmosphere.webp" alt="Atmosphere"></td></tr></table>
-->

Screenshots coming soon.

## Community

<table>
<tr>
<td width="50%" valign="top"><a href="https://enlight.graphics"><img src="https://img.shields.io/badge/Website-149DB5?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"></a><br><br><a href="https://enlight.graphics"><b>enlight.graphics</b></a><br><sub>Official website</sub></td>
<td width="50%" valign="top"><a href="https://discord.gg/BjYYfeYXV"><img src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a><br><br><a href="https://discord.gg/BjYYfeYXV"><b>Join Discord</b></a><br><sub>Community & feedback</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://t.me/enlightgraphics"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a><br><br><a href="https://t.me/enlightgraphics"><b>@enlightgraphics</b></a><br><sub>News & updates</sub></td>
<td width="50%" valign="top"><a href="https://vk.ru/enlightgraphics"><img src="https://img.shields.io/badge/VK-0077FF?style=flat-square&logo=vk&logoColor=white" alt="VK"></a><br><br><a href="https://vk.ru/enlightgraphics"><b>Enlight Graphics</b></a><br><sub>News & community</sub></td>
</tr>
</table>

---

<sub>Enlight is an independent project and is not affiliated with Rockstar Games or Take-Two Interactive.</sub>
