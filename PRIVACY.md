# SwitchMesh privacy policy

SwitchMesh is a desktop app. With your own model keys, your work goes straight from your computer to the providers you pick.

## What stays on your computer

- Your chats, settings, logs and checkpoints, in the `.switchmesh` folder in your home directory.
- Your model provider keys, in `.switchmesh/.env` on your computer. A separate local process holds them, and commands the agent runs can't read them.

## What leaves your computer

- **To the model providers you choose**: your prompts, plus the parts of your project, files and screenshots the agent reads for a task. Each provider handles that data under its own privacy policy.
- **To the SwitchMesh hosted gateway**, only if you use it instead of your own keys: it passes your requests to the provider and keeps only usage counts.
- **To the websites you ask the agent to open**, when you use browser checks.
- **Update checks**: the app downloads a small signed file listing the latest version. Copies installed from the Microsoft Store update through the Store instead.

SwitchMesh does not collect analytics, sell data, or show ads.

## Removing your data

Delete the `.switchmesh` folder in your home directory, and uninstall the app. Keys you remove in **Settings → Your keys** are deleted from your computer straight away.

## Contact

Open an issue in this repository.
