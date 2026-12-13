<div align="center">

<img src="assets/header.svg" alt="SanzX · embedded systems and firmware" width="100%" />

<br>

[![about](https://img.shields.io/badge/about-21262d?style=flat-square&labelColor=21262d&color=21262d)](#about)
[![projects](https://img.shields.io/badge/projects-21262d?style=flat-square&labelColor=21262d&color=21262d)](#projects)
[![stack](https://img.shields.io/badge/stack-21262d?style=flat-square&labelColor=21262d&color=21262d)](#stack)
[![stats](https://img.shields.io/badge/stats-21262d?style=flat-square&labelColor=21262d&color=21262d)](#stats)
[![contact](https://img.shields.io/badge/contact-f0a020?style=flat-square&labelColor=f0a020&color=f0a020)](#contact)

<br>

![focus](https://img.shields.io/badge/focus-embedded%20%C2%B7%20firmware%20%C2%B7%20IoT-f0a020?style=flat-square&labelColor=21262d)
![status](https://img.shields.io/badge/status-high%20school%20student-f0a020?style=flat-square&labelColor=21262d)
![next](https://img.shields.io/badge/next-PENS%20Surabaya-f0a020?style=flat-square&labelColor=21262d)

</div>

<img src="assets/boot.svg" alt="boot log" width="100%" />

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

Each one built on what the previous one taught me. Click a project to open its details.

<img src="assets/timeline.svg" alt="G-BOX, AI-Pocket, Media Hub, SANZXCAM, RYNE Engine, Accretion Phone" width="100%" />

<br>

<details>
<summary><b>01 · G-BOX</b> &nbsp;<sub>ESP32 · game loop, framebuffer, 2D physics</sub></summary>
<br>

ESP32 with a 128×64 SSD1306 OLED over I2C. My first handheld console, with Flappy Bird, Space Invaders and Asteroids.

Built the game loop from scratch, pushed pixels by hand into a monochrome buffer, and finally used `sin`/`cos` for something other than a math test: making 2D movement feel right.

</details>

<details>
<summary><b>02 · ESP32-C3 Ultra Edition / AI-Pocket v1.0</b> &nbsp;<sub>ESP32-C3 · power, mesh, Gemini</sub></summary>
<br>

ESP32-C3 SuperMini with a 128×64 OLED. My first real step into networking and power efficiency.

- Battery monitor: a voltage divider plus firmware that catches drain and leakage
- 6-button virtual keyboard for text input, connected to Gemini 2.0 Flash
- Internet-free messaging on ESP-NOW mesh

</details>

<details>
<summary><b>03 · ESP32-S3 Media Hub v9.1</b> &nbsp;<sub>ESP32-S3 · color display, DMA video, web APIs</sub></summary>
<br>

ESP32-S3 N16R8 with a 320×170 ST7789 TFT. First time with a color display and real web data.

- `.mjpeg` playback over DMA using LovyanGFX and JPEGDEC
- ISS tracker, NASA APOD and Groq AI, parsed with ArduinoJson
- BFS pathfinding for enemies in Pacman and Tank Battle

</details>

<details>
<summary><b>04 · SANZXCAM v6.1</b> &nbsp;<sub>ESP32-S3 · camera, sensor fusion, stabilization</sub></summary>
<br>

ESP32-S3, 16-bit DVP camera, MPU6050, ILI9341. Terminal-style camera UI.

- Kalman-filter sensor fusion for electronic image stabilization
- HDR from a triple capture
- Dynamic Island style UI, with sprite restoration to avoid tearing
- Gemini 2.5 Flash Lite for Mood Reader and ANPR
- Steganography: payloads hidden in a JPEG's COM marker and in a BMP's LSB bits

</details>

<details>
<summary><b>05 · RYNE Engine v1.4.0</b> &nbsp;<sub>ESP32-WROVER · on-device learning, A2DP</sub></summary>
<br>

ESP32-WROVER, SSD1306 OLED, Bluetooth A2DP source. My first project with machine learning running locally.

- Softmax multiclass "vibe" classifier living in PSRAM, retrained every 5 minutes from skip-rate and volume
- RYNE-CRS: my own recommendation algorithm (not UCB1), based on Bayesian probability and a power-law curiosity model
- OLED face animations synced with a FreeRTOS task on Core 1 that watches audio buffer health

</details>

<details>
<summary><b>06 · Accretion Phone, running nyx OS v84</b> &nbsp;<sub>ESP32-S3 · everything above, as one system</sub></summary>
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

<details open>
<summary><b>Languages and libraries</b></summary>
<br>

| | |
|---|---|
| **Languages** | C++, C, Python |
| **Libraries** | Arduino Core, FreeRTOS, LovyanGFX, JPEGDEC, ArduinoJson |

</details>

<details>
<summary><b>Hardware and services</b></summary>
<br>

| | |
|---|---|
| **Hardware** | ESP32 / C3 / S3 / WROVER, SSD1306, ST7789, ILI9341, MPU6050, INMP441, OPI PSRAM |
| **Services** | Gemini API, Groq API, ESP-NOW, Git and GitHub |

</details>

<img src="assets/divider.svg" alt="" width="100%" />

## Stats

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=silentproject2025&show_icons=true&hide_border=true&count_private=true&bg_color=0d1117&title_color=f0a020&icon_color=f0a020&text_color=c9d1d9">
    <img alt="GitHub stats" height="165" src="https://github-readme-stats.vercel.app/api?username=silentproject2025&show_icons=true&hide_border=true&count_private=true&title_color=b07410&icon_color=b07410&text_color=24292f">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=silentproject2025&layout=compact&hide_border=true&bg_color=0d1117&title_color=f0a020&text_color=c9d1d9">
    <img alt="Top languages" height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=silentproject2025&layout=compact&hide_border=true&title_color=b07410&text_color=24292f">
  </picture>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/silentproject2025/silentproject2025/output/github-snake-dark.svg">
  <img alt="Contribution snake" width="100%" src="https://raw.githubusercontent.com/silentproject2025/silentproject2025/output/github-snake.svg">
</picture>

<img src="assets/divider.svg" alt="" width="100%" />

## Contact

[![GitHub](https://img.shields.io/badge/GitHub-silentproject2025-21262d?style=flat-square&logo=github&logoColor=white)](https://github.com/silentproject2025)
[![Instagram](https://img.shields.io/badge/Instagram-@sanzx__project.id-21262d?style=flat-square&logo=instagram&logoColor=white)](https://instagram.com/sanzx_project.id)
