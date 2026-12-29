<p align="center">
  <a href="https://pengby.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
      <img alt="Pengby Agent — the open-source AI agent for code and everything else." src="assets/banner-light.png" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://pengby.com"><b>pengby.com</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://pengby.com/docs"><b>Docs</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://pengby.com/download"><b>Download</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://pengby.com/pricing"><b>Pricing</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="mailto:admin@pengby.com"><b>admin@pengby.com</b></a>
</p>

<p align="center">
  <img alt="Runs on macOS, Linux and Windows" src="https://img.shields.io/badge/macOS_·_Linux_·_Windows-f59252?style=flat-square&labelColor=161c2a&label=runs%20on">
  <img alt="17 interface languages" src="https://img.shields.io/badge/languages-17-e8edf5?style=flat-square&labelColor=161c2a">
</p>

**Pengby Agent is an open-source AI agent for code, research, files, browser tasks and recurring work.** Tell it
what you need: it does the work, shows every step and asks before anything that matters. It remembers your
projects, learns the skills you teach it and works with any model: your ChatGPT or GitHub Copilot plan, a key for
Claude, GPT, Gemini and more, or a model on your own machine.

### What people hand it

- **Code** — fix a failing test, build a feature, review a pull request, with diffs and test runs you can check
- **Research and writing** — compare the options, read the sources, write the one-page brief
- **Your browser** — look things up, fill in forms and fetch files in your own Chrome; every site asks first
- **Recurring work** — a morning brief, a weekly report or a nightly check, in the cloud with your laptop closed

### One agent. Everywhere you work.

| Where | What you get |
| --- | --- |
| **Terminal** | A quiet, keyboard-first terminal UI, and a CLI for scripts and CI |
| **Desktop** | macOS, Windows and Linux, with diff review, a file editor, terminals and a built-in browser |
| **Your editor** | Through the Agent Client Protocol, with the same chats everywhere |
| **Your Chrome** | Pengby for Chrome lets agents work in your own signed-in Chrome — every site asks first |
| **Cloud** | Work that keeps going when you close the lid, schedules, one account for every model |
| **Your product** | A versioned server API with TypeScript and Python SDKs |
| **Your phone** | Follow every chat and approve from the Lock Screen or the notification shade: [Pengby for iPhone](https://apps.apple.com/app/id6824975500) is on the App Store, Android is coming soon |

### Install on macOS, Linux and Windows

One command installs the terminal app and Desktop, and checks every download's SHA-256 first:

```sh
curl -fsSL https://pengby.com/install.sh | sh                      # macOS and Linux
curl -fsSL https://pengby.com/install.sh | sh -s -- --no-desktop   # without Desktop
```

```powershell
irm https://pengby.com/install.ps1 | iex                              # Windows, in PowerShell
$env:PENGBY_NO_DESKTOP='1'; irm https://pengby.com/install.ps1 | iex  # without Desktop
```

Or download it from [pengby.com/download](https://pengby.com/download): `.dmg` or `.zip` for macOS,
`.AppImage` or `.deb` for Linux and `.exe` for Windows, each for Intel/AMD and ARM.

### Capable, and on your terms

- **You decide what it may do.** Each chat is in Review, where Pengby asks before anything sensitive, or
  Auto, where a reviewer model answers routine requests and leaves the rest to you. Your rules are plain
  text you can read.
- **See every step.** Every file it read, every command it ran and every change it made, in order, with
  what it cost.
- **Any model.** Sign in with your ChatGPT, GitHub Copilot or xAI subscription, bring your own keys for
  OpenAI, Anthropic, Gemini, OpenRouter and dozens more, run models locally with Ollama or LM Studio — or
  use one Pengby account for all of them.

### Open at the core. Hosted when you want it.

| Project | What it is | License |
| --- | --- | --- |
| **[pengby](https://github.com/pengby-ai/pengby)** | Pengby Agent, with Pengby CLI, Pengby Desktop, Pengby for Chrome, the server and the SDKs — free on your computer | Apache 2.0 |
| **[pengby-router](https://github.com/pengby-ai/pengby-router)** | Pengby Router: a stateless, OpenAI-compatible router for every model provider, to host yourself | MIT |

[Pengby Cloud](https://pengby.com/product/cloud) is the hosted service at pengby.com. Pengby for
[iPhone and iPad](https://apps.apple.com/app/id6824975500) is free on the App Store, and [Android](https://pengby.com/product/android) is coming soon.
Questions? Write to us at **admin@pengby.com**.

<sub>The Pengby name and logo are trademarks of the Pengby project.</sub>
