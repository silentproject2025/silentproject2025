<div align="center">

<img src="assets/hero.svg" alt="silent project · embedded systems and firmware" width="100%" />

<br>

[![about](https://img.shields.io/badge/about-0f1114?style=flat-square&labelColor=0f1114&color=0f1114)](#about)
[![projects](https://img.shields.io/badge/projects-0f1114?style=flat-square&labelColor=0f1114&color=0f1114)](#projects)
[![stack](https://img.shields.io/badge/stack-0f1114?style=flat-square&labelColor=0f1114&color=0f1114)](#stack)
[![stats](https://img.shields.io/badge/stats-0f1114?style=flat-square&labelColor=0f1114&color=0f1114)](#stats)
[![contact](https://img.shields.io/badge/contact-3be8b0?style=flat-square&labelColor=3be8b0&color=3be8b0)](#contact)

![focus](https://img.shields.io/badge/focus-embedded%20%C2%B7%20firmware%20%C2%B7%20IoT-3be8b0?style=flat-square&labelColor=0f1114)
![status](https://img.shields.io/badge/status-high%20school%20student-3be8b0?style=flat-square&labelColor=0f1114)
![next](https://img.shields.io/badge/next-PENS%20Surabaya-3be8b0?style=flat-square&labelColor=0f1114)

</div>

## About

I like the spot where hardware and software meet: one wrong `volatile` and the whole thing hangs, one good DMA transfer and a $3 chip feels like magic.

No bootcamp, no course. Everything I know came from datasheets, forum threads at 2 AM, and a pile of bricked boards.

**What I enjoy working on**

- Hardware-level tuning: OPI PSRAM, and dropping below Arduino when it gets in the way
- FreeRTOS on dual-core ESP32-S3: tasks, mutexes, hunting race conditions
- Edge ML that runs fully on the device, no cloud

**Next:** studying at PENS (Politeknik Elektronika Negeri Surabaya) to put a formal foundation under what I taught myself.

<details>
<summary><b>Currently exploring</b> (click to open)</summary>
<br>

- Bare-metal ESP-IDF
- TinyML model compression
- Bootloader and OTA reliability for the Accretion Phone
- Low-power mesh networking

</details>

<img src="assets/divider.svg" alt="" width="100%" />

## Projects

Six devices, each one built on what the one before taught me.

<table>
<tr>
<td width="33%"><img src="assets/card-1.svg" alt="G-BOX" width="100%" /></td>
<td width="33%"><img src="assets/card-2.svg" alt="AI-Pocket" width="100%" /></td>
<td width="33%"><img src="assets/card-3.svg" alt="Media Hub" width="100%" /></td>
</tr>
<tr>
<td width="33%"><img src="assets/card-4.svg" alt="SANZXCAM" width="100%" /></td>
<td width="33%"><img src="assets/card-5.svg" alt="RYNE Engine" width="100%" /></td>
<td width="33%"><img src="assets/card-6.svg" alt="Accretion Phone" width="100%" /></td>
</tr>
</table>

Open a project below for the details.

<details>
<summary><b>01 · G-BOX</b></summary>
<br>

ESP32 with a 128×64 SSD1306 OLED over I2C. My first handheld console, with Flappy Bird, Space Invaders and Asteroids.

Built the game loop from scratch, pushed pixels by hand into a monochrome buffer, and finally used `sin`/`cos` for something other than a math test: making 2D movement feel right.

</details>

<details>
<summary><b>02 · ESP32-C3 Ultra Edition / AI-Pocket v1.0</b></summary>
<br>

ESP32-C3 SuperMini with a 128×64 OLED. My first real step into networking and power efficiency.

- Battery monitor: a voltage divider plus firmware that catches drain and leakage
- 6-button virtual keyboard for text input, connected to Gemini 2.0 Flash
- Internet-free messaging on ESP-NOW mesh

</details>

<details>
<summary><b>03 · ESP32-S3 Media Hub v9.1</b></summary>
<br>

ESP32-S3 N16R8 with a 320×170 ST7789 TFT. First time with a color display and real web data.

- `.mjpeg` playback over DMA using LovyanGFX and JPEGDEC
- ISS tracker, NASA APOD and Groq AI, parsed with ArduinoJson
- BFS pathfinding for enemies in Pacman and Tank Battle

</details>

<details>
<summary><b>04 · SANZXCAM v6.1</b></summary>
<br>

ESP32-S3, 16-bit DVP camera, MPU6050, ILI9341. Terminal-style camera UI.

- Kalman-filter sensor fusion for electronic image stabilization
- HDR from a triple capture
- Dynamic Island style UI, with sprite restoration to avoid tearing
- Gemini 2.5 Flash Lite for Mood Reader and ANPR
- Steganography: payloads hidden in a JPEG's COM marker and in a BMP's LSB bits

</details>

<details>
<summary><b>05 · RYNE Engine v1.4.0</b></summary>
<br>

ESP32-WROVER, SSD1306 OLED, Bluetooth A2DP source. My first project with machine learning running locally.

- Softmax multiclass "vibe" classifier living in PSRAM, retrained every 5 minutes from skip-rate and volume
- RYNE-CRS: my own recommendation algorithm (not UCB1), based on Bayesian probability and a power-law curiosity model
- OLED face animations synced with a FreeRTOS task on Core 1 that watches audio buffer health

</details>

<details>
<summary><b>06 · Accretion Phone, running nyx OS v84</b></summary>
<br>

ESP32-S3, ILI9341 with resistive touch, MPU6050, SD card over SDIO 1-bit. More than 13,000 lines, 26 built-in apps, no real OS underneath.

- Lock screen with glassmorphism
- Home screen with momentum scrolling, flicker-free through double buffering and canvas sprites in PSRAM
- Gemini integration with voice dictation from an INMP441 mic, using a hand-written JSON parser instead of ArduinoJson to save RAM
- OTA updates over Wi-Fi or SD card
- "Inferno": a raycasting FPS in the spirit of DOOM and Wolfenstein, steady 16 FPS, autosave to SD

</details>

<img src="assets/divider.svg" alt="" width="100%" />

## Stack

<img src="assets/ticker.svg" alt="C++, C, Python, Arduino Core, FreeRTOS, LovyanGFX, JPEGDEC, ArduinoJson, ESP-NOW, Gemini API, Groq API, ESP32, ESP32-C3, ESP32-S3, ESP32-WROVER, SSD1306, ST7789, ILI9341, MPU6050, INMP441, OPI PSRAM" width="100%" />

<img src="assets/divider.svg" alt="" width="100%" />

## Stats

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=silentproject2025&show_icons=true&hide_border=true&count_private=true&bg_color=0a0b0d&title_color=3be8b0&icon_color=3be8b0&text_color=c9d1d9">
    <img alt="GitHub stats" height="165" src="https://github-readme-stats.vercel.app/api?username=silentproject2025&show_icons=true&hide_border=true&count_private=true&title_color=0e8f6a&icon_color=0e8f6a&text_color=24292f">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=silentproject2025&layout=compact&hide_border=true&bg_color=0a0b0d&title_color=3be8b0&text_color=c9d1d9">
    <img alt="Top languages" height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=silentproject2025&layout=compact&hide_border=true&title_color=0e8f6a&text_color=24292f">
  </picture>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/silentproject2025/silentproject2025/output/github-snake-dark.svg?v=2">
  <img alt="Contribution snake" width="100%" src="https://raw.githubusercontent.com/silentproject2025/silentproject2025/output/github-snake.svg?v=2">
</picture>

<img src="assets/divider.svg" alt="" width="100%" />

## Contact

[![GitHub](https://img.shields.io/badge/GitHub-silentproject2025-0f1114?style=flat-square&logo=github&logoColor=white)](https://github.com/silentproject2025)
[![Instagram](https://img.shields.io/badge/Instagram-@sanzx__project.id-0f1114?style=flat-square&logo=instagram&logoColor=white)](https://instagram.com/sanzx_project.id)
