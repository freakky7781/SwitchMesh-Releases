# Install SwitchMesh on Windows

| File | For |
| --- | --- |
| `SwitchMesh-Setup.exe` | Recommended. Installer with shortcuts and an uninstall entry |
| `SwitchMesh-Windows-Desktop.zip` | Portable copy, no installation |

Both are for 64-bit Windows 10 or 11 on x64 PCs. SwitchMesh is a regular Windows program with its own window, drawn with Microsoft WebView2, which comes with Windows 10 and 11. Starting it again while it's open brings the open window to the front, and closing the window quits SwitchMesh. It remembers the window's size and position.

## Install with the installer

1. Download `SwitchMesh-Setup.exe` and run it.
2. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. This is expected for now; see [Windows says the app isn't safe](#windows-says-the-app-isnt-safe) below for why, and how to check your download first.
3. In the setup window, keep the install folder (`%LOCALAPPDATA%\Programs\SwitchMesh`) or choose another, pick whether you want Desktop and Start Menu shortcuts, and click **Install**.
4. Open **SwitchMesh** from the Start Menu or the Desktop shortcut.

The installer installs for your user only and doesn't need administrator rights.

## Run the portable copy

1. Download `SwitchMesh-Windows-Desktop.zip`.
2. Right-click it, choose **Extract All…**, and pick a folder.
3. Open the folder and run **SwitchMesh.exe**. Keep `switchmesh-gateway.exe` in the same folder: SwitchMesh needs it.
4. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway** (see [below](#windows-says-the-app-isnt-safe)). If Windows blocks the zip's files, right-click the zip before extracting, choose **Properties**, tick **Unblock**, and click **OK**.

## Windows says the app isn't safe

**Why it happens.** Windows SmartScreen warns about any program that isn't signed with a code-signing certificate, or that few people have downloaded yet. SwitchMesh isn't code-signed yet, so Windows can't tell who published it and shows **"Windows protected your PC"** with **Don't run** as the only visible button. It does not mean Windows found anything harmful in the file.

**Check your download first (recommended).** This confirms the file is exactly the one we published and wasn't changed on the way:

1. Open **PowerShell** (press the Windows key, type *PowerShell*, press Enter).
2. Run this, using the folder you downloaded to:

   ```powershell
   Get-FileHash "$env:USERPROFILE\Downloads\SwitchMesh-Setup.exe" -Algorithm SHA256
   ```

3. Compare the long `Hash` value with the line for `Windows/SwitchMesh-Setup.exe` in [SHA256SUMS.txt](../SHA256SUMS.txt). Upper or lower case doesn't matter. If they differ, delete the file and download it again from the official page; don't run it.

**Then run it.**

1. On the **"Windows protected your PC"** screen, click **More info** (the small link under the message).
2. Check that **App** says `SwitchMesh-Setup.exe`, then click **Run anyway**.
3. Windows remembers this choice for this file, so you only see it once per download.

**If antivirus or Smart App Control blocks it.** Some antivirus tools quarantine new unsigned programs; restore the file from quarantine or add an exception for the SwitchMesh folder. On PCs with **Smart App Control** turned on (Windows 11 clean installs), unsigned apps can't be run at all and there's no *Run anyway*; use another PC or wait for the signed release.

This warning goes away once SwitchMesh is published with a code-signing certificate.

## Set up

1. A short feature tour plays on first launch. Watch it, or skip it.
2. Open **Settings → Your keys** and paste an API key from any supported provider, for example a free key from Groq, NVIDIA, Google Gemini or OpenRouter. Keys stay on your PC in `%USERPROFILE%\.switchmesh\.env`.
3. Choose the models you want from that provider, then pick one in the composer.
4. Choose a project folder and describe a task.

For local models, start Ollama or LM Studio on this PC and choose a model from the **Local** group.

If Windows Firewall asks about network access, SwitchMesh only needs to talk to itself on this PC and to your model providers. **Private networks** is enough.

## Update

SwitchMesh updates itself. It checks for a new version when it opens and every few hours. With **Settings → Desktop preferences → Install updates automatically** on (the default), the update downloads in the background and a banner offers **Relaunch to update**; with it off, the banner offers **Download update** first, then **Relaunch to update**. Every update is checked against the SwitchMesh release signature before it installs, and the app reopens on the new version and shows what changed. You can also use **Check for updates** in the same place. Updates wait while a task is running. Copies from the Microsoft Store update through the Store, and the portable copy updates by hand (below).

To update by hand, run the new `SwitchMesh-Setup.exe`. It finds the installed copy, shows the installed and new versions, and offers **Update**: it closes SwitchMesh, replaces it in the same folder and keeps your shortcuts. If that exact version is already installed it offers **Reinstall** instead, and if a newer version is installed it says so before changing anything. For the portable copy, extract the new zip over the old folder. Your chats, keys and settings in `%USERPROFILE%\.switchmesh` are always kept.

## Uninstall

1. Open **Settings → Apps → Installed apps**, find **SwitchMesh Studio**, and choose **Uninstall**. This also removes the window's data in `%LOCALAPPDATA%\SwitchMesh`. For the portable copy, delete its folder.
2. Delete the Start Menu folder if it's still there: `%APPDATA%\Microsoft\Windows\Start Menu\Programs\SwitchMesh`.
3. To also remove your chats, keys and settings, delete `%USERPROFILE%\.switchmesh`.

## Glide

Glide works with other Windows apps through Windows UI Automation; no extra permission is needed. Apps running as administrator cannot be controlled.

In **Guide me**, Glide brings the app to the front and draws a frame around the next control to click; the frame lets clicks through and disappears when you switch apps or after a few seconds.

Voice input isn't available in the Windows app yet: type your instructions to Glide, and it still answers aloud. For dictation in the message box, press **Windows key + H** to use Windows voice typing.

## Attachments and skills

Attach files up to 200 MB. Text files, images and PDFs are read into the message; bigger files and archives such as `.skill`, `.zip` or Office files are saved for the agent, which opens them with its tools. **Integrations → Workspace skills → Add skill** installs a `.skill` or `.zip` skill archive. You can also ask the agent to open or install files from your Downloads, Desktop or Documents; it asks first unless the task has Full Access.

## Images and PDFs in chat

SwitchMesh reads the text of attached PDFs, and uses the text recognition built into Windows for images and scanned pages. It reads with the languages installed under **Settings → Time & language → Language**.

## Troubleshooting

- **Nothing opens, or the window is blank**: install the Microsoft Edge WebView2 Runtime from Microsoft (it's already on most Windows 10 and 11 PCs). Without it, SwitchMesh falls back to an Edge app window.
- **Antivirus removes the file**: unsigned new apps are sometimes flagged. Restore it from quarantine, or add an exception for the SwitchMesh folder.
- **Tasks fail right away**: check that a key is saved in **Settings → Your keys** and that a model is selected.
- **Logs** are in `%USERPROFILE%\.switchmesh\logs\`.
