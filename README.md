<div align="center">

# ⚡ Smart Exe Converter

**SG CHEATS**

### Convert `.BAT` / `.CMD` / `.PS1` scripts into standalone `.EXE` files — with custom icon and AES-256 security.

[![Latest Release](https://img.shields.io/github/v/release/N0NVW3/SmartExeConverter?style=for-the-badge&color=9333ea)](https://github.com/N0NVW3/SmartExeConverter/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/N0NVW3/SmartExeConverter/total?style=for-the-badge&color=9333ea)](https://github.com/N0NVW3/SmartExeConverter/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%2064--bit-9333ea?style=for-the-badge)](#)

</div>

---

## 📥 Download

Download the latest `.exe` from the [**Releases page**](https://github.com/N0NVW3/SmartExeConverter/releases/latest) — that's all you need. No installation, no .NET required (the exe is fully self-contained).

> 1. Open the latest release
> 2. Download **`SmartExeConverter.exe`**
> 3. Double-click and start converting

---

## ✨ Features

- 🔄 **One-click conversion** — `.bat`, `.cmd` and `.ps1` scripts become standalone `.exe` files
- 🖼️ **Custom icon** — pick your own `.ico` (or keep the default), embedded directly in the exe
- 🔐 **AES-256 encryption** — script content is compressed and encrypted inside the exe, so it is **not visible** in strings / hex viewers
- 🔑 **Optional password protection** — protect the generated exe with your own password (wrong password = won't run)
- 👁️ **Hide console** — run the converted exe without a visible console window
- 🛡️ **Run as Administrator** — optional UAC elevation baked into the exe
- 💻 **No dependencies** — single self-contained exe, runs on any Windows 10/11 64-bit PC
- 🌐 **Clickable links** — Discord & GitHub links in the app open right from the banner

---

## 🚀 How to Use

1. **Run** `SmartExeConverter.exe`
2. A **file browse dialog opens directly** — select your `.bat` / `.cmd` / `.ps1` file
   *(you can also drag & drop a script file onto the exe)*
3. **Choose where to save** the output `.exe` (browse dialog, or Cancel = same folder as the script)
4. **Pick an icon** (`.ico`) — or press Cancel to use the default icon
5. **Security options:**
   - Hide console window? *(y/N)*
   - Run as Administrator? *(y/N)*
   - Password-protect the exe? *(y/N — encrypted with your password)*
6. Confirm the summary → the exe is built → **done!** Run it like any normal program.

💡 Tip: arguments you pass to the generated exe are forwarded to your script (e.g. `myscript.exe arg1`).

---

## 🔐 Security Notes

- Script content inside the generated exe is **GZip-compressed + AES-256 encrypted** — it cannot be read by simply opening the exe in a text/hex editor.
- With **password protection**, the encryption key is derived from your password (100,000-round SHA-256 KDF) — nobody can run the exe without it.
- ⚠️ **Keep your password safe.** There is no recovery if you forget it.
- Temporary files created at runtime are securely deleted after the script finishes.

---

## 👥 Server & Developer

|  |  |
|---|---|
| **Server** | SG Cheats |
| **Developer** | NoName |
| **Discord** | [discord.gg/B2V88vUDuW](https://discord.gg/B2V88vUDuW) |
| **GitHub** | [github.com/N0NVW3](https://github.com/N0NVW3) |

---

## 📜 License & Terms

- ✅ **Free to use** for everyone — download and use the exe as-is.
- 🚫 **Source code is NOT included** in this repository and is not open-source.
- 🚫 Do not modify, decompile for redistribution, resell, or redistribute altered versions of this software.
- © All rights reserved by **SG Cheats / NoName**.

---

<div align="center">

Made with ❤️ by **NoName** for **SG Cheats**

[Discord](https://discord.gg/B2V88vUDuW) · [GitHub](https://github.com/N0NVW3)

</div>
