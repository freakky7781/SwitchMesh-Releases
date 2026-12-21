# Install SwitchMesh on macOS

| File | For |
| --- | --- |
| `SwitchMesh-macOS-Desktop.dmg` | Apple silicon Macs (M1 or later), macOS 12 Monterey or later |

This build runs on Apple silicon only. Intel Macs are not supported yet.

## Install

1. Download `SwitchMesh-macOS-Desktop.dmg` and open it.
2. Drag **SwitchMesh** from the disk image window into your **Applications** folder (open a Finder window and choose **Applications** in the sidebar).
3. Eject the disk image.

### Check your download (optional)

To make sure the file is the one published here, open Terminal and run:

```bash
shasum -a 256 ~/Downloads/SwitchMesh-macOS-Desktop.dmg
```

Compare the result with the line for `macOS/SwitchMesh-macOS-Desktop.dmg` in [SHA256SUMS.txt](../SHA256SUMS.txt). If they differ, delete the file and download it again from this page; don't open it.

## First launch

SwitchMesh is not yet notarized by Apple, so macOS blocks it the first time you open it. This is because the app isn't signed with an Apple developer certificate yet; it doesn't mean macOS found anything harmful in it.

1. Open **SwitchMesh** from Applications. macOS says it cannot verify the app. Click **Done** (or **Cancel**).
2. Open **System Settings → Privacy & Security**, scroll down to the message about SwitchMesh, and click **Open Anyway**.
3. Confirm with your password or Touch ID, then click **Open**.

You only need to do this once. If you prefer Terminal, this removes the download flag instead:

```bash
xattr -dr com.apple.quarantine /Applications/SwitchMesh.app
```

## Set up

1. A short feature tour plays on first launch. Watch it, or skip it.
2. Open **Settings → Your keys** and paste an API key from any supported provider, for example a free key from Groq, NVIDIA, Google Gemini or OpenRouter. Keys stay on your Mac in `~/.switchmesh/.env`.
3. Choose the models you want from that provider, then pick one in the composer.
4. Choose a project folder and describe a task.

For local models, start Ollama or LM Studio on this Mac and choose a model from the **Local** group.

## Permissions SwitchMesh may ask for

Each is optional and asked only when a feature needs it:

- **Accessibility** and **Screen Recording**: for Glide and desktop app control.
- **Microphone** and **Speech Recognition**: for voice dictation and Glide voice commands.
- **Notifications**: for alerts when a task finishes.

You can change them later in **System Settings → Privacy & Security**.

## Update

SwitchMesh updates itself. It checks for a new version when it opens and every 5 minutes. With **Settings → Desktop preferences → Install updates automatically** on (the default), the update downloads in the background and a banner offers **Relaunch to update**; with it off, the banner offers **Download update** first, then **Relaunch to update**. Every update is checked against the SwitchMesh release signature before it installs, and the app reopens on the new version and shows what changed. You can also use **Check for updates** in the same place. Updates wait while a task is running.

To update by hand instead, download the new `.dmg` and drag SwitchMesh into Applications again, replacing the old copy. Your chats, keys and settings in `~/.switchmesh` are always kept.

## Uninstall

1. Quit SwitchMesh and move **SwitchMesh** from Applications to the Trash.
2. To also remove your chats, keys and settings, delete the `~/.switchmesh` folder:

```bash
rm -rf ~/.switchmesh
```

## Troubleshooting

- **"SwitchMesh is damaged and can't be opened"**: run the `xattr` command above, then open it again.
- **The window opens but tasks fail right away**: check that a key is saved in **Settings → Your keys** and that a model is selected.
- **Logs** are in `~/.switchmesh/logs/`.
