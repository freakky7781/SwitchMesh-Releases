<div align="center">

<img src="assets/icon.png" width="96" alt="SwitchMesh icon">

# SwitchMesh

**A free desktop AI coding agent that runs on the models you choose.**<br>
An open-provider alternative to Cursor, Claude Code and OpenAI Operator, for macOS and Windows.

[**Download for macOS**](macOS/SwitchMesh-macOS-Desktop.dmg) · [**Download for Windows**](Windows/SwitchMesh-Setup.exe) · [What's new](CHANGELOG.md)

![Version](https://img.shields.io/badge/version-1.4.31-e23b4e) ![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Windows-555) ![Price](https://img.shields.io/badge/price-free-2ea44f) ![No account](https://img.shields.io/badge/account-not%20needed-2ea44f)

<img src="assets/demo.gif" width="860" alt="SwitchMesh Studio tour: testing a site in a browser, Glide desktop control, parallel agents, checkpoints and your own keys">

</div>

## Why SwitchMesh

- **Bring your own key, use free tiers.** 18 providers, including Groq, NVIDIA, Google Gemini, OpenRouter, Cerebras, Mistral and SambaNova, which all have free tiers. No subscription, no account.
- **Local-first.** Run models on your own machine with Ollama, LM Studio, or a downloaded `.gguf` model file. Your keys and chats stay on your computer.
- **Tests in a real browser.** The agent opens your site beside the chat, clicks through it, and reports what worked.
- **Glide desktop control.** The agent can look at, click and type in other apps on your computer, one app at a time and with your approval.
- **Parallel agents.** Run reviews and implementations side by side in separate Git worktrees.
- **MCP, plugins and skills.** Connect MCP servers from the public registry, and import Claude and Codex plugin folders.

## Download

| Platform | Download | How to install |
| --- | --- | --- |
| **macOS** (Apple silicon, macOS 12+) | [SwitchMesh-macOS-Desktop.dmg](macOS/SwitchMesh-macOS-Desktop.dmg) | [macOS guide](macOS/installation.md) |
| **Windows** (10 or 11, x64) | [SwitchMesh-Setup.exe](Windows/SwitchMesh-Setup.exe) · [portable zip](Windows/SwitchMesh-Windows-Desktop.zip) | [Windows guide](Windows/installation.md) |

Version 1.4.31. The install guide for your platform covers the first launch and how to check your download against [SHA256SUMS.txt](SHA256SUMS.txt).

## Updates

Installed copies update themselves: SwitchMesh checks this repository when it opens. With **Install updates automatically** on (the default), new versions download in the background and you choose when to **Relaunch to update**; with it off, you're asked to **Download update** first. Every update is signed, and the app refuses one that isn't. See [what changed in each version](CHANGELOG.md).

## Quick start

1. Install SwitchMesh for your platform and open it.
2. Go to **Settings → Your keys** and paste a key from any supported provider. Groq, NVIDIA, Google Gemini, OpenRouter, Cerebras, Mistral and SambaNova all have free tiers.
3. Pick the models you want, choose a project folder, and describe a task, for example *"Understand this project"*.

## Features

### Bring your own keys

- **18 providers**: Groq, NVIDIA, OpenRouter, Google Gemini, Cerebras, Mistral, SambaNova, OpenAI, Anthropic, DeepSeek, xAI, Together AI, Fireworks AI, DeepInfra, Moonshot (Kimi), Z.ai (GLM), Alibaba Qwen and Hyperbolic.
- **Local models** through Ollama and LM Studio, or a downloaded `.gguf` model file that SwitchMesh runs itself, entirely on your machine.
- **Choose models per key**, and switch model or reasoning effort for any task. Studio detects which effort levels each model supports.
- **Your keys stay on your device.** A separate gateway process holds them, so commands the agent runs never see them.
- **Usage and cost per task**: tokens, model calls and an estimated cost under every run.

### An agent that works like a teammate

- **Plans, then works**: a live step-by-step plan shows what the agent is doing and what's next.
- **Reads, edits and runs**: files, searches, shell commands, tests and language diagnostics in your project.
- **Asks when it should**: approval for risky actions, questions with ready-made choices, and suggested next steps under its answer.
- **Six permission modes**: Read-only, Plan, Supervised, Accept Edits, Workspace Auto and Full Access, with your own allow, ask and deny rules per tool.
- **Sandboxed commands**: Workspace Auto keeps commands inside your project folder (macOS sandbox, WSL2 on Windows).
- **Handles long tasks**: older steps are summarized automatically, stalled requests are retried, and provider rate limits are waited out instead of failing the task.
- **Steer while it runs**: pause, resume, cancel, or send a correction in the middle of a task.

### Review and undo

- **Review changes**: see every edit a task made and revert any one of them.
- **Checkpoints**: return the project to how it was at any earlier step.
- **Git built in**: status, staging, diffs, commits and isolated worktrees, with a review before changes are applied.

### Browser checks

- The agent opens your site in a real browser beside the chat, clicks through flows, and reports what worked and what didn't.
- **Take over** at any point, then hand control back.
- Runs separately from your own browser profile. On macOS it asks before opening each site.

### Glide: desktop control (macOS and Windows)

- Control other apps on your computer by voice or text: the agent can look at an app, take a screenshot of it, and click and type in it.
- **Guide mode** highlights the next button instead, so you do the clicking.
- **Live voice**: talk to Glide and it answers aloud. Move your pointer away from SwitchMesh and Glide pauses so you can take over.
- Limited to the app you pick, with approval for each action.
- How it reaches other apps: Accessibility on macOS, UI Automation on Windows.

### Multiple agents

- Start **parallel agents** for reviews or for implementation in separate Git worktrees.
- Follow them all in **Background Tasks**, alongside long-running commands and scheduled runs.

### Automations

- Schedule one-time or recurring tasks in plain language, such as *"check the build every morning at 9"*.
- Results are posted back to the chat that created them.

### Plugins, skills and MCP

- Install plugins from the Studio catalog or import Claude and Codex plugin folders.
- Add skills from a `.skill` or `.zip` archive (up to 200 MB), a skill folder or a `SKILL.md` file, or ask the agent to install one from your Downloads.
- Add MCP connectors, including from the public MCP registry, with separate trust for each.
- Custom `/` commands and `@` file mentions in the composer.
- Project instruction files, personal instructions and optional memory notes.

### Pictures, documents and video

- **Make images** for your projects, such as icons, banners and wallpapers. Add a **free Cloudflare Workers AI key** (about a few dozen images a day at no cost) in **Settings → Your keys → Image generation**, or use an OpenAI, Gemini, OpenRouter, NVIDIA or Together key.
- **Without an image key**, the agent draws pictures with code (Python and Pillow) and looks at each result to improve it.
- **Preview documents** such as PDFs, Word, Excel and PowerPoint files, and make short videos.

### Made for everyday use

- Light, dark and system appearance, text sizes, and keyboard shortcuts.
- Voice dictation, searchable chat history and archive, and a command palette.
- Attach files up to 200 MB. Text, images and PDFs are read straight into the message; larger files and archives are handed to the agent to open.
- With your OK, the agent can open files outside the project, such as your Downloads, Desktop or Documents. Key files and app secrets are never read.
- Notifications when a task finishes, and keeps your computer awake while work is running.
- Hand off from VS Code, Cursor, Windsurf, Vim or Neovim, use the shared command-line tool, or run tasks on your own server over SSH.

## Where your data lives

Your chats, keys, settings and logs stay in the `.switchmesh` folder in your home directory. Your project content goes only to the model providers you choose.

## Free to use

SwitchMesh is free. There is no subscription and no account: you bring your own model keys, and most providers in the list above have free tiers. See [LICENSE](LICENSE) for the terms.

## Report a problem

Open an issue in this repository with what you did, what you expected, and what happened. Logs are in `~/.switchmesh/logs` on macOS and `%USERPROFILE%\.switchmesh\logs` on Windows; check them for anything private before attaching them.
