<div align="center">

<img src="https://raw.githubusercontent.com/Enlight-Graphics/.github/main/profile/assets/logo.png" width="120" alt="Enlight Graphics">

<h1>Enlight</h1>

<p>Графический движок для Grand Theft Auto: San Andreas.</p>

<a href="https://enlight.graphics"><img src="https://img.shields.io/badge/Website-25C5CF?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"></a>
<a href="https://discord.gg/BjYYfeYXV"><img src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
<a href="https://t.me/enlightgraphics"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a>
<a href="https://vk.ru/enlightgraphics"><img src="https://img.shields.io/badge/VK-0077FF?style=flat-square&logo=vk&logoColor=white" alt="VK"></a>

<p><a href="README.md">English</a> · <b>Русский</b></p>

</div>

<p align="center"><a href="https://github.com/Enlight-Graphics/EnlightGraphics/releases"><img src="https://img.shields.io/github/v/release/Enlight-Graphics/EnlightGraphics?style=flat-square&color=25C5CF" alt="Release"></a> <a href="https://github.com/Enlight-Graphics/EnlightGraphics/releases"><img src="https://img.shields.io/github/downloads/Enlight-Graphics/EnlightGraphics/total?style=flat-square&color=25C5CF" alt="Downloads"></a> <img src="https://img.shields.io/badge/platform-Windows-0078D4?style=flat-square" alt="Windows"></p>

<p align="center"><a href="#скачать">Скачать</a> · <a href="#графика-и-технологии">Возможности</a> · <a href="#галерея">Галерея</a> · <a href="#сообщество">Сообщество</a></p>

## О проекте

Enlight привносит в San Andreas новую систему рендеринга с переработанным освещением, тенями, отражениями и атмосферными эффектами, значительно расширяя графические возможности игры.

Проект переносит в San Andreas технологии современной игровой графики, включая Ray Tracing, Path Tracing, а также NVIDIA DLSS и AMD FSR с поддержкой реконструкции изображения и генерации кадров.

## Скачать

<p align="center">
<a href="https://github.com/Enlight-Graphics/EnlightGraphics/releases"><img src="https://img.shields.io/badge/Скачать_на_GitHub-25C5CF?style=for-the-badge&logo=github&logoColor=101820" alt="GitHub Releases"></a>
<a href="https://enlight.graphics"><img src="https://img.shields.io/badge/Официальный_сайт-25C5CF?style=for-the-badge&logo=googlechrome&logoColor=101820" alt="Official website"></a>
</p>

Инструкции по установке и системные требования — в описании релизов. Enlight распространяется в виде готовых сборок; исходный код не публикуется.

## Графика и технологии

Enlight сочетает растеризацию и трассировку лучей, предлагая разные способы рендеринга освещения, теней и отражений.

### Освещение и тени

- **Global Illumination (GI)** — непрямое освещение на основе световых проб или трассировки лучей.
- **Path Tracing** — гибридный и полный режимы моделирования распространения и многократного отражения света.
- **Shadows** — каскадные карты теней (CSM) и тени от солнца и локальных источников света с трассировкой лучей.
- **Ambient Occlusion** — RTAO и менее требовательная альтернатива SSAO для контактного затенения.

### Отражения и вода

Для отражений на автомобилях и воде предусмотрены Screen Space Reflections (SSR) и аппаратная трассировка лучей (DXR). Динамические кубические карты захватывают окружающую сцену для отражений окружения.

### Атмосфера и погода

- Объёмные облака с рассеянием солнечного света, облачными тенями и движением под действием ветра.
- Объёмный туман, атмосферная дымка и световые лучи солнца.
- Погодные профили от ясного неба до дождя и грозы.

### Реконструкция изображения и генерация кадров

- **NVIDIA DLSS** — Super Resolution, Frame Generation, DLAA.
- **AMD FSR** — масштабирование FSR 3.1 и FSR 1.0, а также отдельная поддержка FSR Frame Generation.

### Графический API

На данный момент используется DirectX 12 с DXR. Enlight рендерит игровой мир в собственном окне, в отдельном 64-битном процессе.

> [!NOTE]
> Доступность технологий зависит от версии Enlight и видеокарты.

## Галерея

<!-- Add real screenshots under assets/screenshots/ and uncomment:
<p align="center"><img src="assets/screenshots/cover.webp" width="100%" alt="Enlight gameplay"></p>
<table><tr><td><img src="assets/screenshots/lighting.webp" alt="Lighting"></td><td><img src="assets/screenshots/atmosphere.webp" alt="Atmosphere"></td></tr></table>
-->

Скриншоты появятся позднее.

## Сообщество

<table>
<tr>
<td width="50%" valign="top"><a href="https://enlight.graphics"><img src="https://img.shields.io/badge/Website-25C5CF?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"></a><br><br><a href="https://enlight.graphics"><b>enlight.graphics</b></a><br><sub>Официальный сайт</sub></td>
<td width="50%" valign="top"><a href="https://discord.gg/BjYYfeYXV"><img src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a><br><br><a href="https://discord.gg/BjYYfeYXV"><b>Присоединиться</b></a><br><sub>Общение и обратная связь</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://t.me/enlightgraphics"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"></a><br><br><a href="https://t.me/enlightgraphics"><b>@enlightgraphics</b></a><br><sub>Новости и обновления</sub></td>
<td width="50%" valign="top"><a href="https://vk.ru/enlightgraphics"><img src="https://img.shields.io/badge/VK-0077FF?style=flat-square&logo=vk&logoColor=white" alt="VK"></a><br><br><a href="https://vk.ru/enlightgraphics"><b>Enlight Graphics</b></a><br><sub>Новости и сообщество</sub></td>
</tr>
</table>

---

<sub>Enlight — независимый проект, не связанный с Rockstar Games или Take-Two Interactive.</sub>
