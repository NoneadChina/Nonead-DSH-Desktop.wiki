# Nonead DSH Desktop User Manual

![NONEAD AI · Harness](https://www.nonead.com/software/ndsh-desktop/Nonead-DSH-Desktop-User-Manual/assets/nonead-ai-harness.png)

**Differences between Nonead DSH Desktop and Nonead-DSH-Desktop Essentials**  
Nonead DSH Desktop is a pure version of the DeepSeek Harness desktop edition, with no third-party plugins preinstalled; users can install them on their own. The latest version is 2.2.8.  
Nonead-DSH-Desktop Essentials is designed to improve the ease of use of the DeepSeek Harness desktop edition, since plugin installation requires accessing GitHub, which is intermittently connected. This version comes with 35 essential local plugins preinstalled. The preinstalled plugins are suitable for most users, and it is ready to use immediately after installation—out of the box. The latest version is 2.2.9 - Essentials.  

> **User Manual · English Edition**
> From installation to everyday use — how to work with it, where to look, and what to do when something goes wrong.

| Item | Details |
| --- | --- |
| Version | 2.2.8 (DSH runtime 0.2.2-rc.1) |
| Platforms | Windows x64 · macOS Universal · Linux x64 |
| Publisher | Tuode Technology (NONEAD) |
| Date | November 2026 |
| Plugins shipped | No third-party plugins; install what you need (see Section 9) |
| Audience | First-time users of this product |
| Reading order | Read the chapters in order, or jump straight to the section you need |
| Links | GitHub · GitCode · Website · Download (auto-detects your OS) |
| Languages | 中文 · English · Deutsch · Español · Français · 日本語 · Português · Русский (switchable in the HTML edition) |

---

## Reading Guide

This is an operating manual for ordinary users. It does not require you to write code, and you do not need Node.js, pnpm, or any other development tool installed beforehand — the installer bundles the entire runtime, so it works as soon as installation finishes.

> Note: figure numbers in this document match the HTML edition in the same folder exactly, so you can compare the two versions side by side.

---

## In This Manual

The thirteen sections follow the order "get it installed → put it to work → fix it when it breaks". If you only want to solve one specific problem, jump straight to Section 12.

- **1 · What This Is** — three layers; in daily use you only touch the top one.
- **2 · Installation** — which package to take on each platform, and how to install it.
- **3 · First Launch** — the seven-step wizard, and why closing is not quitting.
- **4 · Main Window at a Glance** — what each of the four areas is for.
- **5 · Your First Conversation** — how to state a request so it lands.
- **6 · The Tray Menu** — every system-level entry point lives here.
- **7 · Settings** — what each section lets you change.
- **8 · Profiles** — switching between configuration sets, and falling back when one fails.
- **9 · Plugins** — what ships in the box, the three ways to install, and how to remove.
- **10 · Safe Mode and Recovery Mode** — how to rescue a broken plugin or a failed start.
- **11 · Updates** — five stages and four reusable actions.
- **12 · Troubleshooting** — a symptom table and diagnostic export.
- **13 · Data and Help** — where files live and where to read more.

---

## 1. What This Is

**In one sentence:** it puts DeepSeek Harness agent capabilities inside a desktop application. Double-click the icon and you can start a conversation, have it read and write files, run commands, and call tools.

The product has three layers. You only ever deal with the third one; the first two run in the background.

```mermaid
flowchart TB
  A["Desktop shell<br/>window · tray · updates · terminal · multiple profiles"]
  B["Host (background service)<br/>loads plugins, runs tools, manages sessions and files"]
  C["Web UI (what you see in the window)<br/>conversation · input box · sidebar · settings"]
  A --> B --> C
```

*Figure 1 — The product has three layers; day-to-day work only touches the top one.*

> **How is this different from the web version?** The web version can only chat. The desktop version gives it your whole computer: read your files, run commands, install plugins, connect to your working directories — all locally, on your machine. Your data does not leave the machine.

---

## 2. Installation

Get the installer for your platform from the product download page and double-click it. The installer already includes Electron, Node.js, pnpm, and a pinned version of the DSH runtime, so **you do not need to install any environment separately**. This build bundles Electron 44.0.0, Node.js 24.21.0, pnpm 11.8.0, Python 3.12.14, and DSH runtime `0.2.2-rc.1`.

| Platform | Download | How to install |
| --- | --- | --- |
| Windows x64 | `.exe` installer | Double-click and follow the prompts |
| macOS (Intel / Apple Silicon universal) | `.dmg` disk image | Open it, then drag the icon into Applications |
| Linux x64 | `.AppImage` | Run `chmod +x` to make it executable, then double-click or run it from the command line |

*Table 1 — Installing on the three platforms. On Linux, if FUSE is missing, run it with `--appimage-extract-and-run` instead.*

**Upgrading does not require you to close the old version by hand.** The installer first asks the running instance to quit, force-closes it if it does not, and then replaces the files; if it truly cannot close it, the install stops with an explicit error instead of producing an app that will not open. Save your work before upgrading all the same.

> Note: Windows ARM64 is currently an experimental build. The main executable is ARM64-native, but some payloads inside the package (the bundled Python / Node / Office runtimes, some native modules) are still x64, and the build has not been fully validated on ARM devices. Regular users should take the x64 build.

---

## 3. First Launch

On first start the app prepares a default configuration (a profile named `desktop`) and starts the local UI service. You will see a wizard with seven steps; you can skip ahead at any point and fill in the rest later on the settings page:

| Step | What it asks | Suggestion |
| --- | --- | --- |
| 1 Welcome | Explains what the wizard will configure | Click **Get Started** |
| 2 Window mode | Compatible / Extended / Enhanced — decides the window layout and how desktop operations work | If unsure, pick **Compatible mode**, which has the fewest compatibility problems; Extended and Enhanced do not support Linux |
| 3 Window material | A solid background or a translucent one | Solid is more reliable on old GPUs and over remote desktop |
| 4 Plugin marketplace | Off / `dsh-market` / `dsh-community-market`; only one at a time | Leaving it off still works; turn one on when you need it |
| 5 Phone connection | Whether to reach this computer from a phone or a browser through Agents-Anywhere (Beta) | Leave it off if unsure; once enabled, pairing is completed under **Phone connection** in the sidebar |
| 6 Desktop notifications | Whether to send system notifications when a regular, background or automated task finishes or fails | Turn them all on; long tasks no longer need watching |
| 7 Browser access | Whether the current profile may be opened in a browser, and whether that is this machine only or the whole LAN | For your own use choose **This computer only**; LAN access needs an HTTPS certificate |

*Table 2 — The seven steps of the first-run wizard.*

When the wizard finishes you land in the main window. **Closing the window does not quit the app**: by default the close button hides the window to the tray, and the background service and any running tasks keep going. To really quit, use **Quit** in the tray menu.

---

## 4. Main Window at a Glance

| Area | Position | What it does |
| --- | --- | --- |
| Sidebar | Left | Session list, new session, plugin and skill entry points, phone connection, settings; collapsible |
| Conversation area | Centre | The messages between you and it, tool calls as they happen, file changes and command output |
| Input box | Bottom | Where you state the request; attach files, switch models, choose the working directory; interrupt at any time after sending |
| Desktop control bar | Top of the window | Provided by the desktop shell: back / forward, refresh, window controls; its form differs between window modes |

*Table 3 — The four areas of the main window.*

> **The working directory matters.** By default it can only read and write the directory you selected for the session. Check the directory when you open a new session — far cheaper than discovering later that it changed the wrong place.

---

## 5. Your First Conversation

1. Start a new session and pick the working directory.
2. Say in one sentence "what to do + where + what the result should look like". For example: "Read the README in this folder and list the download links in it that are out of date."
3. Once it starts working, watch the tool calls and the files it changes; if it needs to change direction, interrupt it and state the new requirement.
4. If the result is not what you wanted, say precisely what is wrong. It revises with the context in hand — there is no need to open a new session.

**Three points for a clear request:**

- **Scope**: which directory, which files — do not let it improvise.
- **Acceptance**: what counts as done (it runs, the tests pass, the table has no empty cells).
- **Constraints**: what must not be touched, which format must be preserved, whether it may use the network.

---

## 6. The Tray Menu

Once the window is closed, the tray icon is the app's main entrance. Right-click it to see:

| Menu item | What it does |
| --- | --- |
| Open DSH Desktop | Brings the window back |
| New Profile… | Creates a separate configuration set |
| Profile: `<name>` | The profile in use; switch here |
| Mode: Enhanced / Compatible / Extended | Switches the window mode quickly (takes effect after a restart) |
| Check for Updates… | Checks for a new version manually |
| Install Stable Version… | Moves from the beta channel back to the stable release |
| Enter Safe Mode… | Starts with a temporary environment to isolate a plugin problem (see Section 10) |
| Exit Safe Mode and Restart… | Safe mode only; returns to a normal start |
| Open DSH Terminal | Opens the built-in terminal, where you can run `dsh` commands |
| Export Diagnostics… | Bundles logs and system information for a bug report |
| Reload Interface | Equivalent to refreshing a web page; does not restart the background service |
| Restart in Recovery Mode | Opens the Recovery Assistant first, without loading the current profile or its plugins |
| Quit | Really quits the app and stops the background service |

*Table 4 — The tray menu.*

---

## 7. Settings

The settings entry sits at the bottom of the sidebar (`Settings` → `Desktop Settings`). The sections are:

| Section | What you can change | When it takes effect |
| --- | --- | --- |
| Profile | Choose the profile to start with, create one, delete one (deleting removes its configuration and plugin files too) | Restart |
| Window mode | Compatible / Extended / Enhanced, and the window material (solid / translucent) | Automatic restart after saving |
| Plugin marketplace | Off / `dsh-market` / `dsh-community-market`; only one at a time | Restart; after an upgrade from an older version the marketplace is off by default and needs an explicit choice |
| Browser and LAN | Allow opening in a browser (compatible mode only), this machine only or the LAN, the local CA certificate fingerprint and download | Immediately or after a restart |
| Agents-Anywhere (Beta) | The phone-connection switch; when on, pairing is completed under **Phone connection** in the sidebar | Immediately |
| Desktop notifications | Regular task finished / failed, background task finished / failed, automation finished / failed | Immediately |
| Logs | Developer logging switch and log level; logs are included in the diagnostic bundle | Immediately |
| Version and updates | Current version, check for updates, restart, restart in recovery mode | Immediately |
| Developer options | Reload interface, toggle developer tools | Immediately |
| Bottom actions | Export diagnostics, open the DSH terminal | — |

*Table 5 — Sections of the desktop settings page.*

> In safe mode this page is read-only, and browser access, LAN access, Agents-Anywhere, notifications and similar items are disabled too — that is by design, not a fault.

---

## 8. Profiles: Multiple Configurations

A profile is a self-contained configuration set: sessions, plugins and settings each belong to it and do not interfere with other profiles. The usual arrangement is one for "work" and one for "personal", or one for "everyday" and one for "trying new plugins".

```mermaid
flowchart LR
  A["Start DSH Desktop"] --> B{"Choose a profile"}
  B --> C["Profile: desktop"]
  B --> D["Profile: work"]
  C --> E["Load that profile's plugins and settings"]
  D --> E
  E --> F{"Startup succeeded?"}
  F -- Yes --> G["Main window"]
  F -- No --> H["Recovery Assistant"]
```

*Figure 2 — The profile decides which plugins and settings load; a failed start lands in the Recovery Assistant.*

**Three practical rules:**

- If one profile breaks, switch to another and keep working; you do not have to repair the broken one first.
- A new profile starts empty (only the official base components), so you install plugins again — that is exactly why it is clean.
- Deleting a profile deletes its local configuration and plugin files too, and cannot be undone.

---

## 9. Plugins: Shipped State and How to Install

### 9.1 What Ships in the Box

The installer **does not preinstall any third-party plugin**. The default profile created on first start loads only two official base components:

- `@deepseek-ai/dsh-base` — the Host kernel: sessions, tools, file access, model integration.
- `@deepseek-ai/dsh-web-app` — the web interface you see.

So a fresh install gives you a clean desktop app that can hold a conversation, read and write files, and run commands. The plugin marketplace, expert teams, voice input, the task board, the code graph and everything else **you install yourself**. That is deliberate design: you decide what goes in, and when something breaks it is easy to point at "the one I just installed".

> An earlier edition of this manual listed every plugin measured on one particular machine. That was a snapshot of that machine, not the shipped state, and the list has been removed. To see what your machine has, use the method in 9.3.

### 9.2 Three Ways to Install

| Route | Best for | How to use |
| --- | --- | --- |
| Plugins page | Official and third-party plugins | Sidebar **Plugins** → **Add plugin** → **Install a third-party plugin**; enter an npm package name, a Git repository address, or a local directory |
| Plugin marketplace | Community third-party plugins | First choose a marketplace under Settings → **Plugin marketplace** and restart, then search and install there |
| DSH terminal | Known package names, batch operations | Tray → **Open DSH Terminal**, then run `dsh plugin add <package>` |

*Table 6 — The three ways to install a plugin.*

**The Plugins page** (the **Plugins** entry in the sidebar; its subtitle is "Install, enable, and configure plugins") does two jobs:

- **Installing something new**: click **Add plugin**, choose **Install a third-party plugin**, and enter an npm package name (such as `dsh-xxx` or `@author/plugin`), a GitHub repository address, or a local directory. You can pick the registry during installation: **Default registry**, **Official npm registry**, **Mainland China mirror**, or a **Custom address** for an internal npm registry.
- **Managing what is installed**: in **Installed plugins** you can enable, disable, uninstall and check for updates, and see each plugin's version, source and running state.

Some plugins **ship with DSH**: they show as "This plugin ships with DSH — Enable it without downloading another copy", take effect as soon as you enable them, and offer **Update** when they are older than the current DSH version. This group includes expert teams, voice input, the plugin marketplace, automated review, the terminal, session search, session titles, badge skills, Ralph, thinking-chain translation, Inspector, LiveShare, Forge, worktree tools and personalised recommendations. Heavier items that are not installed by default (the Claude Code subagent, the Codex subagent, and Computer Use desktop control) are also enabled on demand from the Plugins page.

Base components built into DSH (things like `dsh-base` and `dsh-web-app`) do not appear in the manageable list on the Plugins page; their running state is shown under **Settings → Built-in plugins**.

**The plugin marketplace** currently has two options: `dsh-community-market` (the built-in open marketplace, with custom data sources) and `dsh-market` (a popular community marketplace drawing on awesome-dsh-plugin). Only one can be enabled at a time.

**The three terminal commands** (without `--profile` they act on the active profile):

```bash
dsh plugin add <package>      # install
dsh plugin remove <package>   # uninstall
dsh plugin update             # update installed plugins
```

### 9.3 Restart After Installing, Then Confirm

A newly installed plugin is only loaded after you **restart the app** — when installation finishes, the interface says "Installed; restart DSH to load it." To confirm it is really there:

1. Open the Plugins page and check that it appears under **Installed plugins** and is enabled.
2. Look in the sidebar for its entry point (a marketplace, a board, an expert-team page and so on).
3. If you are still unsure, open **Settings → Logs**, raise the log level and restart once; a failed load usually leaves an explicit error.

### 9.4 Disabling and Uninstalling

- **Disable first, uninstall second.** Disabling only stops it from loading on the next start; the installed files and configuration remain, so you can turn it back on at any time. Uninstalling runs `dsh plugin remove` and deletes the package, after asking "Uninstalling removes the features it provides." The Recovery Assistant calls disabling **Disable** — same thing.
- Components the plugin manager itself needs (Host, the web service, file access and so on) are marked "Plugin management needs it; it cannot be switched off or uninstalled." That is what keeps you from uninstalling the app into a brick. Base components such as `dsh-base` and `dsh-web-app` never enter the manageable list at all; you can only inspect their state under **Settings → Built-in plugins**.
- A profile upgraded from an older version keeps the plugin marketplace off by default until you explicitly choose one in settings. That is not a fault.

### 9.5 When a Plugin Breaks the App

You do not need to reinstall the system or delete your data directory. Go through the Recovery Assistant in Section 10: first disable the plugin you installed most recently under **Plugin management**, then start again; if that is not enough, use **Roll back** to return to the last checkpoint that could start.

---

## 10. Safe Mode and Recovery Mode

Both features solve the same class of problem: **it will not start after I installed something**. The difference: safe mode is "get in cleanly and keep working", recovery mode is "stop outside the door and repair".

### 10.1 Safe Mode

Safe mode starts with a **separate temporary data directory**: it does not read your existing plugins, settings, sessions or workspace records, so they cannot drag it down either. Not one byte of the original data is touched.

**How to enter**: tray → **Enter Safe Mode…**; or click **Safe mode** on the first page of the Recovery Assistant.

**What you can do in safe mode:**

- Decide whether the problem really is a plugin — if everything works in safe mode, the fault is almost certainly in a plugin or in the configuration.
- Hold conversations and read and write files through the web interface, so urgent work still gets done.
- Read logs and export diagnostics (the bundle can also be exported from the Recovery Assistant).

**Limits** (by design):

- The desktop settings page is fixed read-only.
- Browser access, LAN access, Agents-Anywhere, desktop notifications and other items that depend on persisted configuration are unavailable.
- A "Safe mode" banner stays at the top of the interface, reminding you that you are running in the temporary environment.

**Leaving**: tray → **Exit Safe Mode and Restart…**. The temporary environment is cleaned up on the next normal start, so it does not sit on disk taking up space.

### 10.2 The Recovery Assistant (Recovery Mode)

**When you land here:**

- You chose **Restart in Recovery Mode** from the tray, or Settings → Version and Updates → **Restart in Recovery Mode**.
- Startup failed repeatedly and the app fell back to the assistant on its own.
- When the interface cannot start at all, a separate "Recover DSH Desktop" dialog appears, from which you can retry recovery without restarting the background service.

The Recovery Assistant tells you three things: **why you are here** (a manual entry says "Recovery mode was entered manually"), **which profile and which directory are in use**, and **which startup stage it stopped at** (Electron initialisation → shell environment preparation → desktop runtime preparation → profile selection → plugin configuration assembly → plugin service start → desktop UI start → confirming the startup result). Whichever stage it stopped at narrows the scope of the problem.

The interface has six tabs:

| Tab | Purpose | When to use it |
| --- | --- | --- |
| Quick recovery | The front door to safe mode, plugin management, checkpoints, profile switching, data management and diagnostics | You do not know which one to click — start here |
| Plugin management | Lists directly installed plugins; **Disable** keeps the installation but stops it loading, **Uninstall** removes it; built-in and protected items are read-only | You suspect the plugin you just installed |
| Roll back | Restores a startup checkpoint: the profile, the shared `settings.yaml` and the data-directory patch (including plugin enablement) together | You remember that "it was fine yesterday" |
| Switch profile | Lists available profiles and lets you switch or create one; the current profile is kept | One profile is broken — use another first |
| Reset and data management | View or change the data directory, restore the default directory, factory reset | Nothing else can save it |
| Diagnostics | View or edit `settings.yaml`, the profile patch and the plugin list; open the profile directory; export a diagnostic bundle | You want the root cause or are filing an issue |

*Table 7 — The six tabs of the Recovery Assistant.*

**How rollback works:** after every successful start the app saves a "startup checkpoint" — the configuration that could run at that moment. Rolling back returns the profile, `settings.yaml` and the plugin enablement state to that point together. A checkpoint shows one of three states: "Recoverable / Unreadable / No checkpoint yet"; "Unreadable" means that checkpoint itself is damaged — pick an earlier one.

**Factory reset:** moves the whole current data directory to the trash (the Recycle Bin on Windows) and creates a fresh default profile after a restart. **Project files outside the data directory are not deleted** — it only clears its own configuration and sessions. Before running it, make sure you truly no longer need the old sessions.

### 10.3 The Way Out

Once things are fixed there is nothing to clean up by hand: leave the Recovery Assistant normally and start the app. If you click **Restart** from recovery mode, the app goes through the normal startup sequence again; if that fails it returns to the Recovery Assistant instead of looping endlessly.

---

## 11. Updates

```mermaid
flowchart LR
  A["Check for updates"] --> B{"New version?"}
  B -- No --> C["Report that it is up to date"]
  B -- Yes --> D["Download the installer"]
  D --> E["Install and restart"]
  E --> F["Old instance exits → files replaced"]
  F --> G["New version starts; profiles and plugins kept"]
```

*Figure 3 — The update flow.*

Five stages: **check → download → install → restart → confirm the version**. Four reusable actions:

- **Check manually**: tray → **Check for Updates…**, or Settings → Version and Updates → **Check for Updates**.
- **Restart**: Settings → Version and Updates → **Restart**; you can also click the update notice in the title bar.
- **Clear installation leftovers**: a failed update is usually an old instance holding the files. Quit from the tray and run the installer again; there is no need to delete directories by hand.
- **Go back**: return from the beta channel to the stable release with **Install Stable Version…** in the tray; to return to the last state that could start, use **Roll back** in the Recovery Assistant.

> Updates do not touch your profiles, plugins or session data — they live in the data directory, and the installer only replaces the program itself.

---

## 12. Troubleshooting

Match the symptom first, then decide whether the Recovery Assistant is needed.

| Symptom | First step | If that does not help |
| --- | --- | --- |
| Double-clicking the icon does nothing / a blank window | Quit from the tray and start again; check whether an instance is already running | Restart in recovery mode and see which startup stage it stops at |
| Startup hangs or keeps restarting | Recovery Assistant → **Switch profile** to one that works | Recovery Assistant → **Plugin management** → disable the plugin you installed most recently |
| The interface errors or panels return 4xx after installing a plugin | Disable that plugin on the Plugins page and restart | Uninstall it and install an alternative |
| A plugin is installed but nothing happens | Check on the Plugins page that it is enabled, then quit completely and start again | Look for a load error under **Settings → Logs** |
| The window is gone and the app cannot be found | Check the tray icon; the app does not quit by default | Tray → **Open DSH Desktop** |
| A task goes quiet halfway through | Check whether it was stopped for safety or is waiting for confirmation; check the log level | Export diagnostics and report it with the timestamp |
| The app will not open in a browser | Confirm the window mode is **Compatible mode** | Turn **Allow opening in a browser** back on in settings |
| A device on the LAN cannot connect | Confirm LAN access is on and the device trusts the certificate | Check the firewall and whether the machine's IP has changed |
| An update will not install | Quit the app from the tray and run the installer again | Export diagnostics and attach the installer error screenshot |
| The settings page is greyed out | You are most likely in safe mode — check the banner at the top | Exit safe mode and restart |

*Table 8 — Common symptoms and what to do.*

### Exporting Diagnostics

Tray → **Export Diagnostics…**, or the same item at the bottom of the settings page. The bundle contains local paths, logs, system information, and memory fragments from a crash. **Read it yourself before sharing**: paths and session fragments can contain private content.

---

## 13. Where Your Data Lives and Where to Get Help

| Content | Location |
| --- | --- |
| Application data (profiles, settings, sessions, plugins) | Windows: `%APPDATA%\Nonead DSH Desktop`; macOS: `~/Library/Application Support/Nonead DSH Desktop`; Linux: `~/.config/Nonead DSH Desktop` |
| The program itself | On Windows, `D:\Software\Nonead DSH Desktop` by default (changeable during installation); on macOS, Applications; on Linux, wherever the AppImage lives |
| Desktop logs | Switch them on under Settings → Logs; they travel with the diagnostic bundle |
| Session files | The session store inside the data directory; Recovery Assistant → **Diagnostics** opens the profile directory directly |
| Your project files | The working directory you pick per session — **not** inside the application data, and not deleted on uninstall |

*Table 9 — Where your data lives. With a standalone install or a changed install directory, use the actual path.*

### More Documentation

- `README.md` / `README.zh.md` — installation, build, development environment.
- `docs/` — architecture notes, the release process, the plugin development guide.
- `Nonead-DSH-Desktop-User-Manual.en.md` in this folder and the HTML editions in eight languages: corresponding content for side-by-side reference.

---

## Acknowledgements

This product stands on the upstream DeepSeek Harness and the open-source community: Electron, Node.js, pnpm, Python, and the Cordis plugin system with the official bundle ecosystem. Thanks to the upstream maintainers and to every contributor.

Information about third-party plugin authors ships with each plugin and is visible on its detail page in the Plugins page or the marketplace. This manual no longer lists individual versions and authors, because that belongs to your installation choices rather than to the product's shipped state.

> **About the publisher:** This manual and the product are published by Nonead Technology. **Nonead Technology (Suzhou Nonead Robot Technology Co., Ltd.) has no affiliation, association or connection with DeepSeek or its affiliates** — the product is developed and maintained independently, does not represent DeepSeek's positions or views, and is not authorised, endorsed or approved by DeepSeek.
>
> - Legal name: Suzhou Nonead Robot Technology Co., Ltd.
> - Address: Room 9-10, 4F, Building B, Tengfei Xinsu Fang, No. 5 Xinghan Street, Suzhou Industrial Park, Jiangsu, China
> - Website: https://www.nonead.com
> - Tel: 0086-0512-67263000
> - Email: service@nonead.com

---

*This manual is updated with each version. If something no longer matches the version you are running, please open an issue on GitHub / GitCode.*

