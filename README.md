<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="wk0t — systems, static recompilation, homebrew and tooling" src="assets/banner-dark.svg" width="100%">
</picture>

<br/>

[![GitHub](https://img.shields.io/badge/github-wk0t-0d1117?style=flat-square&labelColor=161b22&color=38bdf8)](https://github.com/wk0t)
[![Location](https://img.shields.io/badge/location-France-0d1117?style=flat-square&labelColor=161b22&color=64748b)](https://github.com/wk0t)
[![Track](https://img.shields.io/badge/track-Bac%20Pro%20CIEL-0d1117?style=flat-square&labelColor=161b22&color=f59e0b)](https://github.com/wk0t)
[![Followers](https://img.shields.io/github/followers/wk0t?style=flat-square&labelColor=161b22&color=34d399)](https://github.com/wk0t?tab=followers)
[![Stars](https://img.shields.io/github/stars/wk0t?affiliations=OWNER&style=flat-square&labelColor=161b22&color=a78bfa)](https://github.com/wk0t?tab=repositories)

<p>
  <a href="#featured-work">Featured Work</a> &nbsp;&middot;&nbsp;
  <a href="#all-repositories">All Repositories</a> &nbsp;&middot;&nbsp;
  <a href="#focus-areas">Focus Areas</a> &nbsp;&middot;&nbsp;
  <a href="#stack--tooling">Stack &amp; Tooling</a>
</p>

</div>

---

Computer science student in France (**Bac Pro CIEL** — cybersecurity, networking, electronics, and systems). I like taking hardware and software down to the metal: static recompilation of console binaries, homebrew on constrained devices, deterministic tooling for networks and AI agents, and self-contained apps with zero ads or tracking.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/focus-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/focus-light.svg">
  <img alt="wk0t engineering snapshot" src="assets/focus-dark.svg" width="100%">
</picture>

## Featured Work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/wk0t/pbr-pc-port"><strong>pbr-pc-port</strong></a> &nbsp;<code>v1.6.1</code> &nbsp;<code>C</code><br/>
      <sub>Static Recompilation &middot; Wii &rarr; Windows x64</sub>
      <p>Native PC port of <em>Pokémon Battle Revolution</em> (RPBP01) built by translating the user's own <code>main.dol</code> to C against a custom OpenGL 3.3 / Win32 runtime. No emulator, 7 upscalers, optical-flow frame generation, UDP LAN multiplayer, Gen 4 DS save importer, and full 6/6 RecompLauncher support.</p>
      <code>-68.1% RAM</code> &nbsp;<code>-88.2% TEV shaders</code> &nbsp;<code>BYO disc</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/wk0t/packettracer-mcp"><strong>packettracer-mcp</strong></a> &nbsp;<code>87 tools</code> &nbsp;<code>Python</code><br/>
      <sub>Model Context Protocol &middot; Cisco Packet Tracer 9.0.1</sub>
      <p>Local stdio MCP server driving Cisco Packet Tracer on Windows via IPC (<code>:39000</code>) and scoped UI controls. Builds topologies, applies IOS configuration, parses PDF/DOCX course labs, automates verification and enforces safe working copies.</p>
      <code>MCP</code> &nbsp;<code>pktctl 0.2.2</code> &nbsp;<code>MIT</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/wk0t/ti-isaac-ce"><strong>ti-isaac-ce</strong></a> &nbsp;<code>v1.2</code> &nbsp;<code>C / eZ80</code><br/>
      <sub>Calculator Homebrew &middot; TI-83 Premium CE</sub>
      <p>Action roguelike inspired by <em>The Binding of Isaac</em> written in C with CEdev. Procedural floors, bosses, champions, floor curses, 4 unlockable characters, 24 passive items, 82 original 16&times;16 pixel-art sprites and flash-archived save slots.</p>
      <code>320x240</code> &nbsp;<code>3 save slots</code> &nbsp;<code>MIT</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/wk0t/Twitch3ds"><strong>Twitch3ds</strong></a> &nbsp;<code>v1.0.0</code> &nbsp;<code>C / ARM</code><br/>
      <sub>Console Homebrew &middot; New Nintendo 3DS / 2DS</sub>
      <p>Native live Twitch client with hardware H.264 decoding via the MVD chip, fixed-point Helix AAC audio, 804 MHz &amp; Core 2 threading, dual-screen IRC chat, and safe OAuth device login via <code>twitch.tv/activate</code>.</p>
      <code>H.264 MVD</code> &nbsp;<code>804 MHz</code> &nbsp;<code>MIT</code>
    </td>
  </tr>
</table>

## All Repositories

| Repository | Category | Stack | Target | Latest | License |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [**pbr-pc-port**](https://github.com/wk0t/pbr-pc-port) | Static recompilation | `C` `Python` `GLSL` | Windows x64 *(exp. Linux / macOS / Android)* | [`v1.6.1`](https://github.com/wk0t/pbr-pc-port/releases/tag/v1.6.1) | Source-available |
| [**packettracer-mcp**](https://github.com/wk0t/packettracer-mcp) | Networking / MCP | `Python` `PowerShell` | Windows x64 &middot; Packet Tracer 9.0.1 | `main` | MIT |
| [**ti-isaac-ce**](https://github.com/wk0t/ti-isaac-ce) | Homebrew game | `C` `Python` | TI-83 Premium CE (`eZ80`) | [`v1.2`](https://github.com/wk0t/ti-isaac-ce/releases/tag/v1.2) | MIT |
| [**Twitch3ds**](https://github.com/wk0t/Twitch3ds) | Homebrew app | `C` | New 3DS / New 2DS *(audio-only Old 3DS)* | [`v1.0.0`](https://github.com/wk0t/Twitch3ds/releases/tag/v1.0.0) | MIT |
| [**GamingDaily**](https://github.com/wk0t/GamingDaily) | Daily magazine (29 RSS) | `PowerShell` `Java` `HTML` `Swift` | Windows &middot; Android &middot; Linux &middot; iOS | [`v1.1.0`](https://github.com/wk0t/GamingDaily/releases/tag/v1.1.0) | MIT |
| [**Tech-Daily**](https://github.com/wk0t/Tech-Daily) | Daily magazine (27 RSS) | `PowerShell` `Java` `HTML` `Swift` | Windows &middot; Android &middot; Linux &middot; iOS | [`v1.1.0`](https://github.com/wk0t/Tech-Daily/releases/tag/v1.1.0) | MIT |
| [**discord-agent-cli**](https://github.com/wk0t/discord-agent-cli) | Agent-first CLI (24 cmds) | `Python` | Cross-platform | `main` | MIT |

## Focus Areas

```
  [01] Systems & Recompilation    PowerPC-to-C lifting, native Win32/OpenGL 3.3 runtimes, memory hardening
  [02] Constrained Homebrew       New 3DS (MVD H.264, Core 2, ndsp) & TI-83 Premium CE (eZ80, CEdev)
  [03] Networking & Automation    Cisco Packet Tracer IPC, MCP servers, structured JSON CLIs, homelab
  [04] Self-Contained Apps        Zero-server RSS magazines, shared WebView UIs, ad-free local readers
```

## Stack & Tooling

| Domain | Technologies |
| :--- | :--- |
| **Languages** | `C` &middot; `Python` &middot; `TypeScript` &middot; `PowerShell` &middot; `GLSL` &middot; `SQL` &middot; `HTML / CSS / JS` |
| **Graphics & Embedded** | `OpenGL 3.3` &middot; `SDL2` &middot; `devkitPro / libctru / citro2d` &middot; `CEdev (eZ80)` &middot; `Arduino` |
| **Systems & Infra** | `Windows / Win32` &middot; `Linux` &middot; `Proxmox VE` &middot; `Nginx` &middot; `Cisco IOS` &middot; `GitHub Actions` |
| **Build & Automation** | `MinGW-w64 / GCC` &middot; `CMake / Ninja` &middot; `uv` &middot; `MCP (stdio)` &middot; `Android SDK (no-Gradle)` |

---

<div align="center">
  <sub>Built without trackers, bloat, or auto-generated stat widgets &mdash; all repositories include full build instructions.</sub>
</div>
