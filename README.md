# GeneralBot-releases
This is my generalbot installers only
# GeneralBot

**GeneralBot** is an always-on-top floating desktop companion for **macOS** and **Windows** that searches both your **local files** and the **live web** while keeping your private files strictly on your device.

---

## Download

Get the latest installer from the **[Releases page](https://github.com/<YOUR_USERNAME>/<YOUR_REPO>/releases/latest)**:

| Platform | Recommended File |
| :--- | :--- |
| **macOS (Apple Silicon — M1/M2/M3/M4)** | `GeneralBot_*_aarch64.dmg` |
| **macOS (Intel)** | `GeneralBot_*_x64.dmg` |
| **Windows 10 / 11 (64-bit)** | `GeneralBot_*_x64-setup.exe` *(or `.msi`)* |

---

## Key Features

- **Always-On-Top Floating Smiley Orb:** Drag the orb anywhere on your screen; chat windows and menus automatically adapt to every corner without clipping. Click outside to minimize back to the orb, or toggle anytime with `Cmd + Shift + Space` (macOS) / `Ctrl + Shift + Space` (Windows).
- **Privacy-First Two-Lane Architecture:** Local file contents and paths are processed strictly on your device and never sent to external servers or cloud APIs.
- **Offline Local File Search:** Hybrid keyword + semantic search across folders you choose, returning exact file paths, page/line locators, quoted evidence spans, and one-click **Open File** / **Reveal in Folder** actions.
- **1-Click Local AI Setup (Ollama):** Connect an existing Ollama installation or set it up in one click, download/switch/remove local models, and globally **Start** or **Stop** Local and Cloud AI anytime.
- **Live Web Research (No API Key Required):** Keyless web search, live weather, live news headlines, and direct URL summarization work out of the box — with optional support for your own cloud API keys (**Google Gemini**, **Anthropic Claude**, **OpenAI**, **OpenRouter**, etc.) stored securely in **macOS Keychain** or **Windows Credential Manager**.
- **Path Guardrails:** Block sensitive files or folders globally or per chat (e.g., *"never enter ~/private_documents"*) with instant database scrubbing.
- **Clean, Scrollable Citations:** Answers stay pinned in view while references collapse into a compact, independently scrollable **Sources** drawer.

---

## Installation

### macOS (`macOS 12.0+`)
1. Download the `.dmg` matching your Mac (`aarch64` for Apple Silicon M1–M4, or `x64` for Intel).
2. Double-click the `.dmg` and drag **GeneralBot.app** into your **Applications** folder.
3. Open **GeneralBot** from **Applications**.

> **First-Launch Note (macOS Gatekeeper):**  
> Because this community release is not Apple-notarized, macOS may show an *"unverified developer"* prompt on first launch. To allow it:
> 1. Open **System Settings → Privacy & Security**.
> 2. Scroll down to **Security** and click **Open Anyway** next to **GeneralBot**.
> *(Alternatively, run `xattr -cr /Applications/GeneralBot.app` once in Terminal.)*

---

### Windows (`Windows 10 / 11 64-bit`)
1. Download `GeneralBot_*_x64-setup.exe` (recommended) or `GeneralBot_*_x64_en-US.msi` inside GeneralBot-Windows-x64-V1 folder.
2. Double-click the installer and follow the setup prompts. *(Microsoft Edge WebView2 is installed automatically if not already present.)*

> **First-Launch Note (Windows SmartScreen):**  
> Because this community release is unsigned, Windows Defender SmartScreen may display *"Windows protected your PC"*. Click **More info → Run anyway** to continue installation.

---

## Quick Start

1. **Click the Smiley Orb** on your screen to open the companion panel.
2. **Enable Local File Search:** Open the **AI** or **Files** tab to connect an existing Ollama installation or complete the 1-click setup, then pick folders to index in **Setup**.
3. **Search the Web:** Ask any live web, news, weather, or URL question right away — no API key required.
4. **Optional Cloud AI:** Open the **AI** tab to add your own Gemini, Claude, OpenAI, or OpenRouter API key (stored locally in your OS Keychain / Credential Manager and used only for public Web-lane queries).

---

## System Requirements

- **OS:** macOS 12.0+ (Apple Silicon or Intel) or Windows 10 / 11 (64-bit)
- **RAM:** 8 GB minimum (16 GB recommended for larger local Ollama models)
- **Storage:** ~100 MB for the app + space for any local Ollama models you choose to download

---

## Feedback & Issues

Found a bug or have a feature request? Open an issue in the **[Issues](https://github.com/<YOUR_USERNAME>/<YOUR_REPO>/issues)** tab.
