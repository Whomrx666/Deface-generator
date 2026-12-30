# Deface Generator
![deface generator preview](Deface-generator.jpg)

<p align="center">
  <strong>HTML Deface Theme Generator – 10 Themes + 10 Backgrounds (Fully Responsive)</strong><br>
  <em>"Craft the visual statement. Own the screen." – Mr.X</em>
</p>

## Introduction
**Deface Generator** is a lightweight, interactive HTML template generator built for designers, security researchers, and educational demonstrations. It generates a fully responsive single-file HTML page with **10 customizable cyberpunk/retro themes**, **10 dynamic animated backgrounds**, **10 status messages**, custom logo support (local file embedded as Base64 or remote URL), and personalizable text fields (Hacked By, Hacker Alias, Quote/Message, Team, Greetz, and Contact). Powered purely by Python's standard library, it runs smoothly on **Termux (Android)**, Linux, Windows, and macOS—**no root required** and **no external dependencies needed**.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/Deface-generator.git
$ cd Deface-generator
$ python3 install.py
```

## Run manually
```bash
$ python3 deface-generator.py
```

## Features
- **10 Fully Responsive Themes** – Cyberpunk Neon, Dark Minimalist, Retro Vaporwave, Hacker Terminal, Glitch Art, Galactic Space, Nature Green, Military Camo, Anime Pop, and Steampunk.
- **10 Dynamic Backgrounds** – Matrix Rain, Binary Rain, Static Glitch, Cyber Grid 3D, Neon Particles, Honeycomb Hex, Digital Raindrops, Pulsing Circles, Falling Code, and Static Neon Glow (plus option `0` for none).
- **10 Status Messages** – Selectable system status badges (`SYSTEM BREACHED`, `ACCESS GRANTED`, `SYS HACKED`, `DEFACED SUCCESSFULLY`, `ROOT SHELL OBTAINED`, `BACKDOOR INSTALLED`, `FIREWALL DISABLED`, `SECURITY COMPROMISED`, `SHELL UPLOADED`, `DOMAIN OWNED`).
- **Flexible Logo Handler** – Embed a local image file (auto-converted to Base64 with MIME detection), use a remote image URL, or omit the logo entirely.
- **Responsive Mobile-Friendly Layout** – Uses CSS `clamp()`, flexible grid, and `@media` queries so the template looks clean on both phones and desktops.
- **Google Fonts Integration** – Each theme automatically loads matching heading and body fonts (Orbitron, Playfair Display, Pacifico, Monoton, Audiowide, Lobster, Bangers, Cinzel, etc.).
- **Glitch & Pulse Animations** – Built-in CSS keyframe animations for logos, containers, and the Glitch Art theme.
- **Cross-Platform Smart Paths** – Automatically suggests `/sdcard/Download` on Termux (Android) or `Desktop` / current directory on Windows and Linux.
- **Filename Sanitizer** – Automatically ensures `.html` extension and cleans unsafe characters.
- **Cyberpunk Terminal UI** – Neon ASCII banner, animated loading bar, color-coded prompts, and a stylish "Exit Sequence" animation.
- **Zero Dependencies** – Uses only built-in Python modules (`os`, `sys`, `html`, `time`, `base64`, `mimetypes`, `re`).

## Menu Options & Flow
| Step | Prompt | Description |
|------|--------|-------------|
| 1 | Hacked by (main title) | Primary headline text |
| 2 | Hacker alias (subtitle) | Secondary handle/alias |
| 3 | Message (quote) | Custom quote or statement |
| 4 | Team name | Team/group name displayed in info grid |
| 5 | Greetz (shoutout) | Shoutout list |
| 6 | Contact info | Contact link or handle |
| 7 | Choose Logo Source | `0` No logo · `1` Local file (Base64) · `2` Image URL |
| 8 | Select Theme | Choose theme number `1–10` |
| 9 | Select Status Message | Choose status number `1–10` |
| 10 | Select Background | Choose background number `0–10` |
| 11 | Save HTML file now? | `y` to save, `n` to cancel |
| 12 | File name & Folder | Custom filename (auto `.html`) and target directory |

## Themes Overview
| #  | Theme | Primary | Secondary | Font Pairing |
|----|-------|---------|-----------|--------------|
| 01 | Cyberpunk Neon | `#00f3ff` | `#ff00ff` | Orbitron / Share Tech Mono |
| 02 | Dark Minimalist | `#d4af37` | `#ffffff` | Playfair Display / Roboto |
| 03 | Retro Vaporwave | `#ff66c4` | `#00ffff` | Pacifico / Arial |
| 04 | Hacker Terminal | `#0f0` | `#0a0a0a` | Courier New |
| 05 | Glitch Art | `#ff0040` | `#00ffff` | Monoton / Space Mono |
| 06 | Galactic Space | `#9b59b6` | `#3498db` | Audiowide / Raleway |
| 07 | Nature Green | `#2ecc71` | `#f1c40f` | Lobster / Open Sans |
| 08 | Military Camo | `#bdc3c7` | `#7f8c8d` | Staatliches / Teko |
| 09 | Anime Pop | `#ff6b6b` | `#feca57` | Bangers / Comic Neue |
| 10 | Steampunk | `#cd7f32` | `#f5deb3` | Cinzel / IM Fell English |

## Backgrounds Overview
| #  | Background | Description |
|----|------------|-------------|
| 00 | None | Theme background color only |
| 01 | Matrix Rain | Classic green falling digital rain |
| 02 | Binary Rain | Cyan falling 0/1 binary stream |
| 03 | Static Glitch | Scanlines and animated SVG noise |
| 04 | Cyber Grid 3D | Synthwave perspective neon grid |
| 05 | Neon Particles | Floating cyan/magenta particle canvas |
| 06 | Honeycomb Hex | Static SVG hexagon mesh |
| 07 | Digital Raindrops | Blue falling raindrop lines |
| 08 | Pulsing Circles | Expanding neon pulse rings |
| 09 | Falling Code | Magenta falling code snippets |
| 10 | Static Neon Glow | Rotating conic neon gradient glow |

## Instructions
1. **Install** the tool using the commands above.
2. **Run** `python3 deface-generator.py` to launch the interactive generator.
3. **Fill in custom fields** – Hacked By, Alias, Message, Team, Greetz, and Contact (all fields are optional; press Enter to leave blank).
4. **Choose a logo source** – Select `1` for a local image path (embedded as Base64), `2` for a URL, or `0` for no logo.
5. **Select theme, status, and background** – Pick numbers from the displayed lists.
6. **Save the output** – Confirm with `y`, enter a filename (default `deface.html`), and specify the destination folder (defaults to `/sdcard/Download` on Termux or current directory on desktop).
7. **Open in browser** – View the generated responsive HTML file in Chrome, Firefox, or any modern browser.
8. **Exit** – Press Enter to trigger the stylish exit sequence and close the program safely.

## Observation
This tool is intended strictly for **educational, design, and authorized template creation purposes only**. It generates static HTML templates and does not perform any network attacks, unauthorized access, or system modifications. Using generated pages to deface, mislead, or damage systems without explicit written permission is illegal and unethical. The author assumes no responsibility for any misuse, damage, or legal consequences arising from the use of this tool.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)<br>
[![Bot](https://img.shields.io/badge/BOT-VISIT-red?style=for-the-badge&logo=probot)](https://whomrx-bot.pages.dev)<br>
[![Market](https://img.shields.io/badge/MARKET-VISIT-red?style=for-the-badge&logo=shopify)](https://whomrx-market.pages.dev)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-Deface%20Generator-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>