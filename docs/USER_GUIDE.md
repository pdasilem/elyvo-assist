# Elyvo Assist — User Guide

> 🌐 This guide is also available in: **English** · [Беларуская](USER_GUIDE.be.md) · [Deutsch](USER_GUIDE.de.md) · [Español](USER_GUIDE.es.md) · [Français](USER_GUIDE.fr.md) · [Italiano](USER_GUIDE.it.md) · [Português](USER_GUIDE.pt.md) · [Русский](USER_GUIDE.ru.md) · [Українська](USER_GUIDE.uk.md)

Elyvo Assist is a desktop AI assistant for meetings, research, and brainstorming. It lives as a translucent overlay above any window, summoned with a hotkey. It can listen to your microphone and system audio, transcribe live, look at your screen, and answer questions in context.

This guide covers installation and an overview of the main features.

- [Installation](#installation)
- [First launch](#first-launch)
- [Permissions](#permissions)
- [The overlay and hotkeys](#the-overlay-and-hotkeys)
- [Features overview](#features-overview)
- [Settings](#settings)
- [Updating](#updating)
- [Uninstalling](#uninstalling)
- [Translator: virtual microphone](#translator-virtual-microphone)
- [Troubleshooting](#troubleshooting)

---

## Installation

Installers and binaries are published through [GitHub Releases](https://github.com/pdasilem/elyvo-assist/releases). Download the file that matches your platform from the latest release. All builds are 64-bit (`x86_64` / Apple Silicon).

Each release contains, per version `X.Y.Z`:

| Platform | File |
|----------|------|
| Windows | `elyvo-assist-X.Y.Z-windows-x64-setup.exe` |
| macOS (Apple Silicon) | `elyvo-assist-X.Y.Z-macos-arm64.dmg` (+ `install-macos.sh`) |
| Debian / Ubuntu | `elyvo-assist-X.Y.Z-linux-x86_64.deb` |
| Arch / Manjaro | `elyvo-assist-X.Y.Z-1-x86_64.pkg.tar.zst` (+ `install.sh`) |

### Windows

1. Download the `...-setup.exe` (NSIS) installer.
2. Run it and follow the prompts. The app installs to `Program Files\Elyvo Assist`.
3. Launch **Elyvo Assist** from the Start menu.

### macOS

Elyvo Assist runs on Macs with Apple Silicon (M1 and newer) with macOS 12.3 or newer.

1. Open **Terminal** (Applications → Utilities).
2. Paste this line and press **Return**:

   ```bash
   curl -fsSL https://github.com/pdasilem/elyvo-assist/releases/latest/download/install-macos.sh | bash
   ```

The installer downloads Elyvo Assist, puts it into **Applications** and starts it.

> **Linux requirements.** Elyvo Assist targets the **KDE Plasma** desktop on **Wayland**, and integrates with KWin (KDE's compositor). Other desktops (GNOME, etc.) can run the app, but window behaviour may differ. You also need a running **PipeWire** session for microphone and system-audio capture.

### Linux — Debian / Ubuntu

```bash
sudo apt install ./elyvo-assist-X.Y.Z-linux-x86_64.deb
```

`apt` resolves the runtime dependencies (WebKitGTK 4.1, OpenSSL 3, PipeWire). On older `apt` versions use `sudo dpkg -i ...` followed by `sudo apt -f install` to pull in missing dependencies.

### Linux — Arch / Manjaro

The fastest path is the published installer script, which downloads the package, installs the required system libraries, and runs `pacman` for you:

```bash
curl -fsSL https://github.com/pdasilem/elyvo-assist/releases/latest/download/install.sh -o install.sh
bash install.sh
```

The script only supports `pacman`-based systems and will install any missing runtime packages (GTK3, WebKit2GTK 4.1, PipeWire, libayatana-appindicator, and so on).

Prefer to do it by hand? Download the `.pkg.tar.zst` and install it directly:

```bash
sudo pacman -U elyvo-assist-X.Y.Z-1-x86_64.pkg.tar.zst
```

---

## First launch

1. **Sign in.** Sign in with **email and password**, a **one-time email code**, or **Google**. New accounts are created from the same screen (email → verification code → set a password).
2. **Onboarding.** A short setup wizard walks you through a few steps — including **permissions** and **creating your first project** — and ends with an **About you** step where you can optionally attach a file (`.pdf`, `.doc`, `.docx`, `.md`, `.txt`) to give the assistant more context about you. You can edit this later from your **Profile**.
3. **Start using it.** After onboarding the **Dashboard** opens. Summon the chat overlay at any time with the toggle hotkey (default `Ctrl+\`).

---

## Permissions

To listen and to see your screen, Elyvo Assist needs two OS-level permissions, requested during onboarding:

- **Microphone** — to capture what you say.
- **Screen capture** — so *Ask about my screen* can see the active window.

On **Windows** and **macOS**, these are handled through the normal OS prompts. On **Linux**, grant them when asked; if you deny one by mistake, grant it from your OS's privacy/permissions settings instead.

Audio and microphone settings themselves can't be configured inside the app — Elyvo always uses your system's **default** input and output device.

> On Linux, microphone and system-audio capture use PipeWire and the desktop portal. Make sure PipeWire is running (it is the default on current Manjaro and Ubuntu).

---

## The overlay and hotkeys

Elyvo Assist is driven almost entirely by the keyboard so you can use it without leaving your meeting. The chat overlay floats on top of other windows and is draggable.

Default hotkeys (all rebindable in **Settings → Keybinds**):

| Action | Default | What it does |
|--------|---------|--------------|
| Toggle visibility | `Ctrl+\` | Show / hide the Elyvo overlay |
| Ask Elyvo | `Ctrl+Enter` | Ask about your screen or current audio |
| Clear chat | `Ctrl+R` | Clear the current conversation |
| Start / stop session | `Ctrl+Shift+\` | Begin or end a listening session |
| Move overlay | `Ctrl+↑ / ↓ / ← / →` | Reposition the window on screen |
| Scroll response | `Ctrl+Shift+↑ / ↓` | Scroll the answer up / down |

To rebind, open **Settings → Keybinds**, click a shortcut, and press the new combination.

---

## Features overview

### Sessions

A **session** is when Elyvo is actively listening and keeping context. Start or stop a session with `Ctrl+Shift+\`. During a session, Elyvo captures your microphone and system audio, transcribes it live, and keeps the running transcript as context for your questions. Elyvo uses your system's **default** input device (you can't change it in the app); in Settings you can see the detected device and test your microphone and system-audio levels with live meters.

### Ask about your screen or audio

Press **Ask Elyvo** (`Ctrl+Enter`) and Elyvo answers using what's currently on your screen and the recent audio/transcript as context — useful for "summarize what was just said", "what's this error", or "draft a reply to this". You can also type a normal message into the chat box at any time.

### Quick actions

During a session the chat offers five one-click actions. They are **role-aware**: each takes its meaning from the active mode's situation and goal, so the same button helps differently depending on whether you are answering, assessing, negotiating, or learning.

- **Assist** — the substance the moment calls for: the answer to what you were just asked; a reference answer or a quick evaluation when *you* are the one assessing; the complete solution when the screenshot holds a task. It is material for you to think with, not words to say aloud.
- **What should I say?** — the single next thing to say out loud, in your voice, ready to speak as-is.
- **Follow-up questions** — a set of 3–4 questions you could ask next to move your goal forward: a menu to choose from, not one line.
- **What did they mean?** — decodes the other side's last remark: their point, their intent, and any concern they implied but did not say.
- **Recap** — up to three bullets on what changed, was decided, or was asked since you last checked in.

How the rotation works: in a candidate-style mode Assist answers the question directed at you; in an assessor-style mode it hands you the reference answer to judge a reply against; in a negotiation-style mode Follow-up questions become discovery probes. In a lecture or webinar mode, where you mostly listen, Assist explains the point that was just made in plainer terms, Follow-up questions turn into questions for the speaker or checks on your own understanding, and Recap catches you up after a distraction. The active mode's system prompt steers this — the buttons stay the same (see **AI Modes** below).

### AI Modes

**Modes** let you tailor how the assistant behaves for different situations. Each mode has its own system prompt and an optional notes template. Manage them under **Modes**:

- Start from the **Template Gallery** — its templates come from the server, depend on your plan, and change over time — or create a mode from scratch. Lower plans get a standard set covering the common situations; higher plans get an extended one.
- Edit the system prompt to set tone, role, and rules for that situation.
- Attach **mode files** — reference material the assistant should keep in mind for that mode.
- Mark one mode active; there is always a general/default mode available.

### Ambient AI chat

Ambient chat is a lightweight, always-available chat that follows you across the app and can be scoped to a project. It is part of the paid plan (see **Settings → Billing**).

### What your plan includes

Elyvo works on every plan; an extended subscription widens the limits and unlocks the collaborative side of the app. In broad terms, a higher plan gives you:

- longer and more frequent sessions;
- an extended set of ready-made modes in the Template Gallery;
- room for more projects and more documents;
- the ability to share a project with other people — on any plan you can always accept an invitation and work in someone else's project;
- use of the app on more than one device at the same time;
- the assistant's self-learning, so it keeps getting better from your sessions.

What your current plan includes, and how to change it, is in **Settings → Billing**. Where a limit applies, the app tells you the moment you reach it rather than failing silently.

### Projects

**Projects** group related sessions and give the assistant shared, persistent context. Within a project you can manage:

- **Members** — see who's in the project and invite others by email (each invitee shows as *pending* until they accept). Sending invitations requires a plan that includes sharing; accepting one and working in someone else's project does not.
- **Memory** — facts and context the assistant should remember across sessions in that project.
- **Rules** — guidance the assistant follows for that project.
- **Settings** — a per-project **mode**, **output language**, and **transcript language**, plus **Enrich context** — a toggle (off by default) that lets the assistant pull relevant context from your *other* sessions in the same project (cross-session recall).

When someone invites *you* to their project, the invitation appears at the top of **Projects** with **Accept** / **Reject** buttons. Ambient chat can be scoped to a project so answers draw on that project's memory and rules.

If the owner's plan stops including sharing, a shared project becomes **read-only** for everyone until its members are removed. Nothing is deleted, and full access returns as soon as the project is no longer shared — or the plan includes sharing again.

### Documents

Elyvo can keep a personal library of reference documents that you can pull up as their own overlay while you work — handy for keeping notes, a brief, or a checklist on hand during a call.

- **Manage your documents.** In **Settings → Resources**, add Markdown (`.md`) files — up to **1 MB** each — under *Your documents*, or delete ones you no longer need. Documents are private to your account. How many documents you can keep depends on your plan.
- **Enable per project.** For the active project, tick the documents you want ready to hand. Enabled documents **auto-open as tabs** in the Documents viewer whenever you open it for that project. Enabling a document controls what the viewer shows for that project; it does not feed the file's contents into the assistant's answers.
- **Open the viewer.** From the chat overlay's session menu (the `···` button), choose **Documents**. It opens as its own draggable window. The same menu item toggles it closed.
- **Read and switch.** Each document opens in its own tab. Use the **+** tab to open any of your documents, click a tab to switch, and **×** to close it. Content renders as formatted Markdown and follows your chat theme and font size.

### Calendar and meetings

Connect **Google Calendar** (from **Settings → General**) to see your upcoming meetings inside Elyvo. On a meeting card, **Join meeting →** just opens the call link (Zoom/Meet/Teams) in your browser, while **Take Notes** starts a listening session. Shortly before a meeting, Elyvo also shows an in-app reminder with its own **Take Notes** button that does both at once — starts the session and opens the call link — so the assistant is listening from the moment you join.

### Dashboard and history

The **Dashboard** is your home base: it lists past sessions as a searchable, date-grouped list (the search box is in the app header) and lets you open a session's detail, which has three tabs — **Summary** (the meeting summary), **Transcript** (the captured transcript), and **Usage** (the questions you asked Elyvo during the session and its answers). Use it to review or follow up after a meeting. On the **Summary** tab, the copy button copies the whole summary at once.

### Memory and self-learning

Elyvo improves with use. Under your **Profile** you can review and edit:

- **User memory** — long-lived facts about you and your preferences that the assistant applies everywhere.
- **Disambiguations** — clarifications the assistant has learned (for example, which "John" or which project you mean) so it stops guessing wrong.

Self-learning depends on your plan. Without it the assistant still uses everything you add yourself — it just stops collecting new facts on its own.

---

## Settings

Open Settings from the user menu. The tabs are:

- **General** — core preferences, the detected audio input device and the microphone / system-audio test meters, Google Calendar connection, screen-capture options, and **Check for updates**.
- **Keybinds** — view and rebind every hotkey.
- **Profile** — your onboarding answers, user memory, and disambiguations.
- **Security** — account security options, including the devices signed in to your account. On plans limited to a single device, signing in elsewhere signs this one out.
- **Language** — interface / response language.
- **Resources** — upload and manage your Markdown documents, and choose which are enabled for the active project (see [Documents](#documents)).
- **Billing** — your subscription and plan: what it includes and how to change it. Your plan gates paid features such as ambient AI chat, sharing, and the project and document limits.

---

## Updating

Elyvo Assist does **not** update itself, but it does check automatically: the server polls GitHub for new releases (roughly every 8 hours, plus once on server startup) and, when a newer version is found, pushes a dismissible **"New version!"** announcement to your Dashboard with a download link. You can also trigger **Check for updates** in **Settings → General** at any time to open the [Releases](https://github.com/pdasilem/elyvo-assist/releases) page in your browser directly.

To update, download the newest installer for your platform from [Releases](https://github.com/pdasilem/elyvo-assist/releases) and run it over your existing install — settings and sign-in are preserved.

- **Arch / Manjaro:** re-run the `install.sh` from the latest release, or `sudo pacman -U` the new `.pkg.tar.zst`.
- **Debian / Ubuntu:** `sudo apt install ./elyvo-assist-<new-version>-linux-x86_64.deb`.
- **Windows:** run the new installer.
- **macOS:** run the installation command again.

---

## Uninstalling

- **Windows** — *Settings → Apps → Installed apps → Elyvo Assist → Uninstall*.
- **macOS** — drag **Elyvo Assist** from *Applications* to the Trash.
- **Debian / Ubuntu** — `sudo apt remove elyvo-assist`.
- **Arch / Manjaro** — `sudo pacman -R elyvo-assist`.

---

## Translator: virtual microphone

The translator sends your translated voice to your call app through a virtual microphone.

**Windows.** Download VB-CABLE from [vb-audio.com/Cable](https://vb-audio.com/Cable/), extract the archive, run the installer as administrator and restart your computer.

**macOS.** Download VB-CABLE for macOS from [vb-audio.com/Cable](https://vb-audio.com/Cable/) and install it.

**Linux.** Nothing to install — Elyvo creates the virtual microphone itself.

**Setting up your call app.** After you turn the translator on, choose “CABLE Output” (Windows), “VB-Cable” (macOS) or “Elyvo-Translator-Microphone” (Linux) as the microphone in Zoom, Teams, Discord or your other call app. After you turn the translator off, switch back to your own microphone.

---

## Troubleshooting

**The overlay won't appear.** Make sure the app is running (check the tray/menu bar) and press the toggle hotkey (`Ctrl+\`). On macOS, confirm Accessibility permission is granted, otherwise global hotkeys won't fire.

**No audio is captured.** Confirm microphone and screen-capture access in your OS privacy settings, then use the microphone / system-audio test in **Settings → General** to confirm levels. Elyvo uses your system's default input device, so set the right default in your OS sound settings. On Linux, confirm PipeWire is running.

**Sign-in problems.** Try the alternate method (email/password vs. Google), and make sure your system clock is correct — OAuth and token validation are time-sensitive.

**You were signed out unexpectedly.** On plans limited to a single device, signing in on another device signs this one out — just sign in again to continue here. You can review the devices on your account in **Settings → Security**.

For anything else, open an issue on the [releases repository](https://github.com/pdasilem/elyvo-assist/issues).