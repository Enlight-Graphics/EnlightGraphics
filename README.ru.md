<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/wordmark-light.svg">
  <img src="assets/wordmark-light.svg" width="460" alt="Enlight">
</picture>

Графический движок для Grand Theft Auto: San Andreas.

[English](README.md) / **Русский**

**[Скачать Enlight](https://github.com/Enlight-Graphics/EnlightGraphics/releases)** &nbsp; / &nbsp; [Официальный сайт](https://enlight.graphics)

<a href="assets/province-day.webp"><img src="assets/province-day.webp" width="100%" alt="Enlight — MTA Province, дневное освещение" /></a>

## О проекте

Enlight привносит в San Andreas новую систему рендеринга с переработанным освещением, тенями, отражениями и атмосферными эффектами, значительно расширяя графические возможности игры.

Проект переносит в San Andreas технологии современной игровой графики, включая Ray Tracing, Path Tracing, а также NVIDIA DLSS и AMD FSR с поддержкой реконструкции изображения и генерации кадров.

## Графика и технологии

Enlight сочетает растеризацию и трассировку лучей.

### Освещение и тени

- **Global Illumination (GI)** — непрямое освещение на основе световых проб или трассировки лучей.
- **Path Tracing** — гибридный и полный режимы моделирования распространения и многократного отражения света.
- **Shadows** — каскадные карты теней (CSM) и тени от солнца и локальных источников света с трассировкой лучей.
- **Ambient Occlusion** — RTAO и менее требовательная альтернатива SSAO для контактного затенения.

### Отражения и вода

Отражения на автомобилях и воде: Screen Space Reflections (SSR), трассировка лучей (DXR) и динамические кубические карты.

### Атмосфера и погода

- Объёмные облака с рассеянием солнечного света, облачными тенями и движением под действием ветра.
- Объёмный туман, атмосферная дымка и световые лучи солнца.
- Погода от ясного неба до дождей и гроз.

### Реконструкция изображения и генерация кадров

- **NVIDIA DLSS** — Super Resolution, Frame Generation, DLAA.
- **AMD FSR** — масштабирование FSR 3.1 и FSR 1.0, а также отдельная поддержка FSR Frame Generation.

### Графический API

На данный момент используется DirectX 12 с DXR. Enlight рендерит игровой мир в собственном окне, в отдельном 64-битном процессе.

> [!NOTE]
> Доступность технологий зависит от версии Enlight и видеокарты.

<a href="assets/province-evening.webp"><img src="assets/province-evening.webp" width="100%" alt="Enlight — MTA Province, вечернее освещение" /></a>

## Релизы

Инструкция по установке, требования и список изменений указаны в каждом релизе. Enlight распространяется в виде готовых сборок; исходный код не публикуется.

[Скачать Enlight](https://github.com/Enlight-Graphics/EnlightGraphics/releases)

## Сообщество

[Discord](https://discord.gg/BjYYfeYXV) — Общение и обратная связь  
[Telegram](https://t.me/enlightgraphics) / [VK](https://vk.ru/enlightgraphics) — Новости и обновления

---

<sub>Enlight — независимый проект, не связанный с Rockstar Games или Take-Two Interactive.</sub>
