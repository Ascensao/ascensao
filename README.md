<p align="center">
  <img src="assets/header.svg" width="100%" alt="Bernardo Ascensão: software, data and infrastructure">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ascensao/"><img src="https://img.shields.io/badge/LinkedIn-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzdFQzNCNCIgZD0iTTQuOTggMy41YTIuNSAyLjUgMCAxIDEgMCA1IDIuNSAyLjUgMCAwIDEgMC01ek0zIDkuNzVoNFYyMUgzek05LjUgOS43NWgzLjh2MS42aC4wNWMuNTMtMSAxLjgzLTIuMDUgMy43Ny0yLjA1IDQuMDMgMCA0Ljc4IDIuNjUgNC43OCA2LjFWMjFoLTR2LTQuOWMwLTEuMTctLjAyLTIuNjgtMS42My0yLjY4LTEuNjQgMC0xLjg5IDEuMjgtMS44OSAyLjZWMjFoLTR6Ii8%2BPC9zdmc%2B" alt="LinkedIn"></a>
</p>

I build software across the whole stack: data pipelines and models, native apps for Windows, iPhone and the web, and the servers they run on, which I set up and secure myself. Based in Portugal.

### What I do

<table>
<tr>
<td width="50%" valign="top">
<b>Software engineering</b><br>
Desktop apps in Rust and Tauri, iPhone apps in Swift and React Native, web apps in TypeScript and React, back ends in Python.
</td>
<td width="50%" valign="top">
<b>Markets and data</b><br>
Market data pipelines, order-flow and footprint charts, options analytics, backtesting and quantitative research across equities, futures and crypto.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<b>Infrastructure and security</b><br>
Proxmox VE and ZFS, encrypted off-site backups, private networking and post-quantum key exchange.
</td>
<td width="50%" valign="top">
<b>AI and computer vision</b><br>
Models for market research, local language models, and object detection and tracking in video.
</td>
</tr>
</table>

### Stack

**Languages**<br>
<img src="https://skillicons.dev/icons?i=c,cpp,cs,rust,swift,java,py,ts,js,bash,powershell,html,css&perline=14" alt="C, C++, C#, Rust, Swift, Java, Python, TypeScript, JavaScript, Bash, PowerShell, HTML, CSS">

**Apps and web**<br>
<img src="https://skillicons.dev/icons?i=react,nodejs,tauri,vite,svelte,apple,windows&perline=14" alt="React, Node.js, Tauri, Vite, Svelte, Apple platforms, Windows"><br>
<img src="https://img.shields.io/badge/Expo-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=expo" alt="Expo"> <img src="https://img.shields.io/badge/SwiftUI-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=swift" alt="SwiftUI">

**Data**<br>
<img src="https://skillicons.dev/icons?i=postgres,sqlite,supabase&perline=14" alt="PostgreSQL, SQLite, Supabase"><br>
<img src="https://img.shields.io/badge/pandas-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=pandas" alt="pandas"> <img src="https://img.shields.io/badge/NumPy-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=numpy" alt="NumPy"> <img src="https://img.shields.io/badge/SciPy-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=scipy" alt="SciPy">

**AI and computer vision**<br>
<img src="https://skillicons.dev/icons?i=pytorch,opencv&perline=14" alt="PyTorch, OpenCV"><br>
<img src="https://img.shields.io/badge/YOLO-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=ultralytics" alt="YOLO"> <img src="https://img.shields.io/badge/Ollama-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=ollama" alt="Ollama">

**Infrastructure and security**<br>
<img src="https://skillicons.dev/icons?i=linux,debian,ubuntu,docker,nginx,cloudflare,workers,githubactions,git,github&perline=14" alt="Linux, Debian, Ubuntu, Docker, Nginx, Cloudflare, Cloudflare Workers, GitHub Actions, Git, GitHub"><br>
<img src="https://img.shields.io/badge/Proxmox-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=proxmox" alt="Proxmox"> <img src="https://img.shields.io/badge/WireGuard-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=wireguard" alt="WireGuard"> <img src="https://img.shields.io/badge/Tailscale-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=tailscale" alt="Tailscale"> <img src="https://img.shields.io/badge/Caddy-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=caddy" alt="Caddy"> <img src="https://img.shields.io/badge/OpenSSL-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=openssl" alt="OpenSSL"> <img src="https://img.shields.io/badge/Let%27s%20Encrypt-0F2A26?style=for-the-badge&logoColor=7EC3B4&logo=letsencrypt" alt="Let's Encrypt">

**Tools**<br>
<img src="https://skillicons.dev/icons?i=vscode,visualstudio&perline=14" alt="Visual Studio Code, Visual Studio">

### Security

- **Post-quantum key exchange:** SSH and TLS with hybrid ML-KEM (`mlkem768x25519-sha256`, `X25519MLKEM768`).
- **Encrypted backups:** encrypted on the client, replicated between two countries and verified on a schedule, with Proxmox Backup Server and ZFS.
- **Network:** apps published through Cloudflare Tunnels, and admin access over a private WireGuard network (Tailscale).
- **Applications:** two-factor sign-in, HMAC-signed requests between the edge and the servers, strength-checked passwords and access logs.
- **Monitoring:** a daily health report on disks, ZFS pools and backups, and urgent alerts by email.

### Open source

| Project | What it does | Language |
| --- | --- | --- |
| [Intraday Momentum Strategy](https://github.com/Ascensao/Intraday-momentum-strategy) | Replicates the paper "Beat the Market" on SPY, compares Polygon and Alpaca data and backtests the results | Python |
| [ChatGPT Voice Assistant](https://github.com/Ascensao/python_chatGPT_voice) | Voice assistant built on the ChatGPT API | Python |
| [Crypto Performance Tracker](https://github.com/Ascensao/crypto-performance-tracker) | Downloads crypto market data and charts comparative performance | Python |
| [InstaReel Bulk Download](https://github.com/Ascensao/InstaReelBulkDownload) | Bulk download of Instagram Reels | Python |
| [Plate Vision](https://github.com/Ascensao/plate-vision) | Licence plate detection with a deep-learning model | Python |
| [Website Image Optimizer](https://github.com/Ascensao/WebsiteImageOptimizer) | Bulk WebP conversion for faster websites | Python |

### Activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Ascensao&hide_border=true&border_radius=12&background=071F1C&stroke=1E3A35&ring=1E8C78&fire=7EC3B4&currStreakNum=FFFFFF&sideNums=FFFFFF&currStreakLabel=7EC3B4&sideLabels=C9DED8&dates=7FA39A" alt="GitHub contributions and streak">
</p>

