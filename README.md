<p align="center">
  <img src="docs/media/banner.svg" alt="Morizen Android" width="100%">
</p>

<p align="center">
  <b>Minecraft: Java Edition 26.3, rewritten in Rust. In your pocket.</b><br>
  A native Android launcher and game, styled like Morizen on PC.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Minecraft-Java%2026.3-5D9C3F?style=for-the-badge" alt="Minecraft Java 26.3">
  <img src="https://img.shields.io/badge/Rust-wgpu-B7410E?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Android-9%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 9+">
  <img src="https://img.shields.io/badge/Vulkan-%7C%20GLES%203-AC162C?style=for-the-badge&logo=vulkan&logoColor=white" alt="Vulkan / GLES 3">
  <img src="https://img.shields.io/badge/License-MIT-FFD21E?style=for-the-badge" alt="MIT">
</p>

<p align="center">
  <a href="../../releases">⬇ Download</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-install">Install</a> ·
  <a href="#-build">Build</a> ·
  <a href="#-credits">Credits</a>
</p>

---

## ⛏ What is this?

**Morizen Android** is the phone version of [Morizen](https://github.com/its-Kobi/Morizen): a fork of [Horizon](https://github.com/horizon-rust/horizon), which rewrites Minecraft: Java Edition in pure Rust with `wgpu`.

The launcher keeps **Morizen's PC look** (warm black, gold accent, square pixel panels) and uses the **layout of MojoLauncher**: account on the left, settings on the right, menu rows in the middle, and the profile bar with a big gold **Play** button along the bottom.

> **Unofficial.** Not made by, approved by or associated with Mojang, Microsoft or the Horizon project. You need your own copy of Minecraft: Java Edition.

## ✨ Features

| | |
|---|---|
| 🎨 **Morizen look** | Warm black and gold theme, square corners, bevelled buttons |
| 📱 **Mobile layout** | MojoLauncher-style home: hero, menu rows, profile bar and Play |
| 👤 **Accounts** | Microsoft, Ely.by, or **offline** names, switch from the top bar |
| 🎮 **Touch controls** | Dynamic joystick, D-pad, Bedrock-style, on-screen layout editor |
| ⌨ **Hardware input** | Keyboard, mouse, Bluetooth and USB controllers |
| ⚡ **Renderers** | Vulkan, with OpenGL ES fallback for older phones |
| 🧩 **Mods & packs** | `.hmod` mods, resource packs, shaders |
| 🗂 **File manager** | Import and export worlds and folders |
| 🌐 **Multiplayer** | Java servers and LAN worlds |

## 🖼 Screenshots

<p align="center">
  <img src="docs/media/home.png" width="32%" alt="Home">
  <img src="docs/media/versions.png" width="32%" alt="Mods">
  <img src="docs/media/settings.png" width="32%" alt="Settings">
</p>

<sub>Put your screenshots in <code>docs/media/</code> as <code>home.png</code>, <code>versions.png</code> and <code>settings.png</code>.</sub>

## 📥 Install

1. Open the [**Releases**](../../releases) page and download the `.apk` for your phone:
   - `arm64` for almost every modern phone
   - `armv7` for older 32-bit phones
2. Open the file and allow installing from this source when Android asks.
3. Start **Morizen**, pick or add an account (offline works), then press **Play**.

**You need:** Android 9 or newer, a GPU with Vulkan or OpenGL ES 3, and about 4 GB of RAM.

## 🛠 Build

The APK is built by GitHub Actions: push to the `android` branch and run **Android dev APKs** from the **Actions** tab. Download the result under **Artifacts**.

To build locally you need Rust, the Android NDK, a JDK and `cargo-ndk`; see [`packaging/android/build_apk.py`](packaging/android/build_apk.py).

## 🤝 Contributing

Bug reports, testing on real phones and screenshots all help. Open an [issue](../../issues) or a pull request.

## ❤ Credits

- **[Horizon](https://github.com/horizon-rust/horizon)** by Ludovic Marie and contributors: the engine.
- **[Horizon-Android](https://github.com/GoyDevv/Horizon-Android)** by GoyDevv: the Android port this is built on.
- **[MojoLauncher](https://github.com/MojoLauncher/MojoLauncher)**: the layout inspiration.
- **[Morizen](https://github.com/its-Kobi/Morizen)** by its-Kobi: the look.

Licensed under [MIT](LICENSE). Minecraft is a trademark of Mojang Synergies AB.
