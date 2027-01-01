<p align="center">
  <a href="https://pengby.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
      <img alt="Pengby — open-source AI, from agent to model: Pengby Agent, Pengby Model Runner and Pengby Router." src="assets/banner-light.png" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://pengby.com"><b>pengby.com</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://pengby.com/docs"><b>Docs</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://pengby.com/download"><b>Download</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://pengby.com/product/runner"><b>Model Runner</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://pengby.com/models/local"><b>Local Models</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://pengby.com/pricing"><b>Pricing</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="mailto:admin@pengby.com"><b>admin@pengby.com</b></a>
</p>

<p align="center">
  <img alt="Runs on macOS, Linux and Windows" src="https://img.shields.io/badge/macOS_·_Linux_·_Windows-f59252?style=flat-square&labelColor=161c2a&label=runs%20on">
  <img alt="Open source: Apache 2.0 and MIT" src="https://img.shields.io/badge/open_source-Apache_2.0_·_MIT-e8edf5?style=flat-square&labelColor=161c2a">
  <img alt="17 interface languages" src="https://img.shields.io/badge/languages-17-e8edf5?style=flat-square&labelColor=161c2a">
</p>

**Pengby is an open-source AI agent and the model tools behind it.** Pengby Agent takes on code, research, files,
browser tasks and recurring work, on your desktop, in your terminal, VS Code and Chrome, on your iPhone and in the
cloud. It runs on any model, or on the Claude Code, Codex and Antigravity plans you already pay for. Pengby Model
Runner serves open models from your own hardware, and Pengby Router puts every provider behind one endpoint.

| Project | What it is | License |
| --- | --- | --- |
| **[pengby](https://github.com/pengby-ai/pengby)** | **Pengby Agent.** CLI and terminal UI, Desktop for macOS, Windows and Linux, VS Code and Chrome extensions, a server API and TypeScript and Python SDKs. Any model, or Claude Code, Codex and Antigravity side by side. | Apache&nbsp;2.0 |
| **[pengby&#8209;runner](https://github.com/pengby-ai/pengby-runner)** | **Pengby Model Runner.** One Rust binary for open models: native MLX on Apple silicon (zero Python); CUDA, Vulkan and CPU on Linux and Windows; vLLM and SGLang on GPU racks; encrypted clusters across machines. | Apache&nbsp;2.0 |
| **[pengby&#8209;router](https://github.com/pengby-ai/pengby-router)** | **Pengby Router.** A stateless, OpenAI-compatible router for every model provider you use, with a built-in dashboard. | MIT |

### Install Pengby Agent

One command installs the CLI, the terminal UI and Desktop, and checks every download's SHA-256 first:

```sh
curl -fsSL https://pengby.com/install.sh | sh    # macOS and Linux
```

```powershell
irm https://pengby.com/install.ps1 | iex         # Windows, in PowerShell
```

Prefer a file, or only the CLI? See [Download](https://pengby.com/download) and the
[install guide](https://pengby.com/docs/start/install).

### Run open models on your own hardware

Pengby Model Runner downloads an open model and serves it through the **OpenAI, Anthropic and Ollama APIs**, with
no account and no provider key:

```sh
curl -fsSL https://pengby.com/install-runner.sh | sh    # macOS and Linux
pengby-runner pull qwen3:4b                             # starts the runner and downloads the model
pengby-runner run qwen3:4b "Explain mutexes simply."
pengby-runner serve                                     # on a server: keep it in the foreground
```

```powershell
irm https://pengby.com/install-runner.ps1 | iex         # Windows, in PowerShell
```

- **Fast on a Mac.** MLX is called straight from Rust. On an M5 Max, `qwen3:4b` decodes at 101 tok/s, 1.7× Ollama on
  the same Mac ([benchmarks](https://github.com/pengby-ai/pengby-runner#benchmarks)).
- **From one GPU to a rack.** Models split across GPUs and RAM, and vLLM or SGLang workers join the same API.
- **Long prompts are read once.** The cache spans RAM and SSD and survives restarts. The first token of a 1,760-token
  prompt takes 2.9 s cold, 100 ms from RAM and 255 ms from SSD after a restart.
- **Clusters with a PIN.** Pair machines over SPAKE2 and mTLS, then share models or split a large one between them.
- **19 verified models.** Each is pinned and SHA-256 checked. [Browse them](https://pengby.com/models/local), or pull
  from Hugging Face with `hf:owner/repo`.
- **Built into Pengby Agent.** Find it in Desktop under Settings → Local models, in the terminal UI with
  `/local-models`, and in the CLI as `pengby runner`.

<sub>On a Mac, native MLX needs `brew install mlx-c`; without it, GGUF models run on Metal. For CUDA or Vulkan,
[build from source](https://github.com/pengby-ai/pengby-runner#build-from-source).</sub>

### One agent, everywhere you work

| Where | What you get |
| --- | --- |
| **Terminal** | A quiet, keyboard-first terminal UI, and `pengby run` for scripts and CI |
| **Desktop** | Chats, diff review, a file editor, terminals and a built-in browser on macOS, Windows and Linux |
| **Your editor** | [Pengby for VS Code](https://pengby.com/product/vscode), also for Cursor and Windsurf; others use the [Agent Client Protocol](https://pengby.com/docs/server/acp) |
| **Your&nbsp;Chrome** | Agents work in your own signed-in Chrome, and never on a site you block |
| **Your phone** | Follow chats and approve from the Lock Screen with [Pengby for iPhone](https://apps.apple.com/app/id6824975500); [Android](https://pengby.com/product/android) is coming soon |
| **Cloud** | [Workspaces and schedules](https://pengby.com/product/cloud) that keep going with your laptop closed |
| **Your&nbsp;product** | A versioned server API with [TypeScript and Python SDKs](https://pengby.com/docs/server/sdks) |

### Your plans, your models, your rules

- **Use the plans you have.** Signed in to Claude Code, Codex or Antigravity on this computer? Start a chat on any of
  them, or hand one part of a job with `@claude`, `@codex` or `@antigravity`.
- **Or any model.** Bring a key for OpenAI, Anthropic, Gemini, OpenRouter and more, sign in with ChatGPT, GitHub
  Copilot or xAI, or stay local with Pengby Model Runner, Ollama or LM Studio.
- **Or one plan for coding models.** [Pengby Pass](https://pengby.com/pass) covers a list we keep current, with Cloud
  workspaces and schedules included.
- **Put a team on it.** `/swarm <goal>` splits the work among up to eight agents. Those that change files each get
  their own Git worktree.
- **You decide how much it asks.** Set Review, Auto or Yolo for each chat. Every file read, command and edit stays in
  the transcript.

Questions? Write to **admin@pengby.com**.

<sub>The Pengby name and logo are trademarks of the Pengby project.</sub>
