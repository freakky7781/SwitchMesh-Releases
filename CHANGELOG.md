# Changelog

What changed in each SwitchMesh release. Small fixes raise the last number (1.4.0 → 1.4.1); bigger changes raise the middle one (1.4.1 → 1.5.0).

## 1.4.31 — 2026-12-21

- Fixes the screen that loaded without icons, the chat box or the logo after updating to 1.4.30.

## 1.4.30 — 2026-12-21

- Open files in any editor installed on your computer (VS Code, Cursor, Windsurf, Zed, Sublime Text, JetBrains IDEs, Xcode and more), in your system's default app, or in any app you choose in Desktop preferences.
- Dropdowns in Settings and dialogs now open a menu in SwitchMesh's own style, with headings, a tick on the current choice and full keyboard support.
- Workspace companion is now called Fox companion, with a note on what it does.

## 1.4.29 — 2026-12-21

- Run a downloaded model file (.gguf) on your own computer: add it in Model gateway → Model files, or from Choose a model. SwitchMesh includes the engine, so no other app is needed.
- A model on your computer loads with its first message and unloads after 15 quiet minutes or when SwitchMesh quits, to free memory. SwitchMesh warns when a file is probably too big for this computer's memory.
- Models on your computer (model files, Ollama, LM Studio) always show a cost of $0.

## 1.4.28 — 2026-12-21

- Each custom endpoint you add now shows as its own provider under the name you gave it, where you can change its URL or key, choose its models, or remove it.

## 1.4.27 — 2026-12-21

- Choose a model now opens on your providers; pick one to see just its models, or type to search them all.
- New chats keep the model you last picked instead of going back to the default.
- Red confirm buttons, like Enable Full Access, are readable in dark mode.

## 1.4.26 — 2026-12-21

- Browser tasks accept a plain site name like example.com or localhost:3000; SwitchMesh adds https:// (or http:// for this computer) for you.

## 1.4.25 — 2026-12-21

- On the Mac, when the agent opens its Browser as a tab, Studio's top bar now sits below the tab bar instead of being hidden under it.

## 1.4.24 — 2026-12-21

- Fixed SwitchMesh getting stuck on “Starting SwitchMesh Studio…” after the app crashed: the background runtime now stops when the app closes, and a new launch clears out one left behind.

## 1.4.23 — 2026-12-20

- Every launch and every update now opens on the “Welcome to SwitchMesh Studio · Getting your workspace ready” page from the tour, for about ten seconds, with its status line following the real start-up steps.
- The welcome page waits until the window is on screen, so it also plays when SwitchMesh reopens behind other windows after an update.

## 1.4.22 — 2026-12-20

- No internet? SwitchMesh now shows a clear “You’re offline” window that explains what still works and keeps checking; an Offline badge stays in the top bar.
- When the connection returns, it shows “You’re back online” and carries on.

## 1.4.21 — 2026-12-20

- The welcome screen now plays for about ten seconds, so each start-up step is easy to follow.

## 1.4.20 — 2026-12-20

- SwitchMesh opens on a welcome screen every time: it shows the local runtime starting, your providers, conversations and workspace loading, then fades into the app.
- After an update the welcome screen says which version you're now on, then shows What's new.
- Relaunch to update now shows an Installing screen while the update installs and the app reopens.

## 1.4.19 — 2026-12-20

- New versions show up right after they're published: the updater reads the latest release directly instead of a copy GitHub may have cached.

## 1.4.18 — 2026-12-20

- Check for updates at the bottom of Settings now shows its answer beside the button instead of a notice at the bottom of the screen.

## 1.4.17 — 2026-12-20

- The account menu in the top bar no longer repeats Settings; it's in the side bar.

## 1.4.16 — 2026-12-20

- Check for updates in Desktop preferences now shows “Checking for updates…”, then either “You’re on the latest version” or the new version with its Download button, right in place.

## 1.4.15 — 2026-12-20

- The Update button is now red and octagonal, reads “Update to …” or “Relaunch to update”, and sits at the right end of the top bar next to the workspace panel.

## 1.4.14 — 2026-12-20

- SwitchMesh now checks for updates every 5 minutes, and when you come back to the window.
- The update window is roomier and shows your version and the new one side by side.
- Settings shows the SwitchMesh version at the bottom, with What's new and Check for updates.

## 1.4.13 — 2026-12-20

- Your profile, today's usage and the model gateway are now in one account button in the top bar; click it for a menu with each of them and Settings.
- SwitchMesh now checks for updates every hour, and when you come back to the window after an hour away.

## 1.4.12 — 2026-12-20

- The chosen theme (Light, System or Dark) is now filled completely, in red.

## 1.4.11 — 2026-12-20

- When a new version is out, SwitchMesh shows it in a window once, when you're not busy. Choose Later and an Update button stays in the top bar, with a dot on Settings, until you update.
- The profile and usage pill in the top bar is smaller.

## 1.4.10 — 2026-12-20

- Update messages in Settings no longer show web addresses; they say plainly what went wrong.

## 1.4.9 — 2026-12-20

- Settings at the bottom of the side bar is now a red button.
- The Light / System / Dark switch moved to the bottom of the workspace panel on the right, larger and with labels.

## 1.4.8 — 2026-12-20

- Your profile and today's usage now share one pill in the top bar; each half still opens its own window.

## 1.4.7 — 2026-12-20

- Scroll bars are hidden throughout the app; everything still scrolls with the trackpad, mouse wheel and keyboard.

## 1.4.6 — 2026-12-20

- Usage, the model gateway, the theme switch and your profile now sit in the top bar next to the view name; Settings is back at the bottom of the side bar, full width.

## 1.4.5 — 2026-12-20

- Cleaner side bar: Settings and the model gateway sit beside the logo, with your profile and today’s usage just below. The theme switch is in Settings → Appearance.
- Collapse the conversation list with the arrow next to Conversations; it stays collapsed until you open it.

## 1.4.4 — 2026-12-20

- New setting: Install updates automatically (on by default). Updates download in the background and you choose when to Relaunch to update; with it off, you choose Download update first.
- Add skill and Import plugin have clearer file and folder pickers, and you can drop a file on them.

## 1.4.3 — 2026-12-20

- People who update or reinstall go straight to What’s new; the welcome walkthrough plays only on a first install.

## 1.4.2 — 2026-12-20

- SwitchMesh now updates itself: it checks for new versions when it opens and offers Install and restart.
- Fixed: What’s new now appears after the welcome tour finishes, instead of sometimes not at all.

## 1.4.1 — 2026-12-20

- After an update, Studio shows what changed in the new version once. Open it again any time from Settings → What’s new.

## 1.4.0 — 2026-12-20

- Free image generation with Cloudflare Workers AI: add an optional image key from the welcome screen or Settings → Your keys → Image generation.
- Pictures drawn with code look much better, with a built-in art kit and two rounds of self-review.
- If a chosen OpenRouter image model is blocked in your region, Studio uses the default image model instead and tells you.
- Your prompt is kept when Studio asks you to pick a folder first.
- Continue after an error now uses the model you just selected.
- Remove a saved provider key with the new Remove key button.
- Glide can control up to 50 apps (was 8).
- Settings opens in a larger window, every page has a back button to Settings, and dropdowns and checkboxes are redesigned.
- Settings are saved in your .switchmesh folder, so updates and reinstalls keep them.
- Prevent idle sleep while tasks run now works on Windows too.
- Refreshed Studio help with a new Images, documents and video section.
- Removed Classic Studio and account sync, which the free app no longer uses.
- Windows: a Microsoft Store package and clearer steps for the security warning.
