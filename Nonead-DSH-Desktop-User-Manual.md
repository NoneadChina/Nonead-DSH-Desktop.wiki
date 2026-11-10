# Nonead DSH Desktop User Manual

![NONEAD AI · Harness](https://www.nonead.com/software/ndsh-desktop/Nonead-DSH-Desktop-User-Manual/assets/nonead-ai-harness.png)

**Differences between Nonead DSH Desktop and Nonead-DSH-Desktop Essentials**  
Nonead DSH Desktop is a pure version of the DeepSeek Harness desktop edition, with no third-party plugins preinstalled; users can install them on their own. The latest version is 2.2.8.  
Nonead-DSH-Desktop Essentials is designed to improve the ease of use of the DeepSeek Harness desktop edition, since plugin installation requires accessing GitHub, which is intermittently connected. This version comes with 35 essential local plugins preinstalled. The preinstalled plugins are suitable for most users, and it is ready to use immediately after installation—out of the box. The latest version is 2.2.9 - Essentials.  

> **User Manual · English Edition (Essentials)**
> From installation to everyday use: how to work with it, where to look, and what to do when something goes wrong.

| Item | Details |
| --- | --- |
| Version | 2.2.9 (DSH runtime 0.2.2-rc.1) |
| Platforms | Windows x64 · macOS Universal · Linux x64 (AppImage / deb / rpm) |
| Publisher | NONEAD |
| Date | November 2026 |
| Plugins shipped | **35 plugins preinstalled and ready to use** (see Section 9) |
| Audience | First-time users of this product |
| Reading order | Read the chapters in order, or jump straight to the section you need |
| Links | GitHub · GitCode · Website · Download (auto-detects your OS) |
| Languages | Chinese · English · German · Spanish · French · Japanese · Portuguese · Russian (switchable in the HTML edition) |

---

## Reading Guide

This is an operating manual for ordinary users. It does not require you to write code, and you do not need Node.js, pnpm or any other development tool installed beforehand — the installer already carries the whole runtime, so it works as soon as installation finishes.

Two things in this edition are worth reading first: **the 35 plugins that work out of the box** (Section 9, one by one by category) and **the updated wizard, tray and settings page** (Sections 3, 6 and 7). They are described differently from the previous edition of this manual.

> Note: figure numbers in this document match the HTML edition in the same folder exactly, so the two editions can be compared side by side.

---

## In This Manual

The thirteen sections follow the order "get it installed → put it to work → fix it when it breaks". If you only want to solve one specific problem, jump straight to Section 12.

- **1 · What This Is** — three layers; in daily use you only touch the top one.
- **2 · Installation** — which package to take on each platform, and how to install it.
- **3 · First Launch** — the six-step wizard, and why closing is not quitting.
- **4 · Main Window at a Glance** — what each of the four areas is for.
- **5 · Your First Conversation** — how to state a request so it lands.
- **6 · The Tray Menu** — every system-level entry point lives here.
- **7 · Settings** — what each section lets you change.
- **8 · Profiles** — switching between configuration sets, and falling back when one fails.
- **9 · Preinstalled Plugins** — 35 plugins in seven categories, one by one, plus how to manage them and how to install them again.
- **10 · Safe Mode and Recovery Mode** — how to rescue a broken plugin or a failed start.
- **11 · Updates** — five stages and four reusable actions.
- **12 · Troubleshooting** — a symptom table and diagnostic export.
- **13 · Data and Help** — where files live and where to read more.

---

## 1. What This Is

**In one sentence:** it puts DeepSeek Harness agent capabilities inside a desktop application. Double-click the icon and you can start a conversation, have it read and write files, run commands and call tools.

The product has three layers. You only ever deal with the third one; the first two run in the background.

```mermaid
flowchart TB
  A["Desktop shell<br/>window · tray · updates · terminal · multiple profiles"]
  B["Host (background service)<br/>loads plugins, runs tools, manages sessions and files"]
  C["Web UI (what you see in the window)<br/>conversation · input box · sidebar · settings"]
  A --> B --> C
```

*Figure 1 — The product has three layers; day-to-day work only touches the top one.*

> **How is this different from the web version?** The web version can only chat. The desktop version gives it your whole computer: read your files, run commands, install plugins, connect to your working directories — all of it happens locally, on your machine. Your data does not leave the machine.

**This edition (Essentials) also differs from the general edition in the software repository:** it is not an empty shell that waits for you to install plugins, but an installer that carries 35 plugins already picked to work together. The first time you open it, those capabilities are already waiting on the Plugins page — no hunting through npm for them one by one.

---

## 2. Installation

Get the installer for your platform from the product download page and double-click it. The installer already includes Electron, Node.js, pnpm and a pinned version of the DSH runtime, so **you do not need to install any environment separately**. This build bundles Electron 44.0.0, Node.js 24.21.0, pnpm 11.8.0, Python 3.12.14, and DSH runtime `0.2.2-rc.1`.

| Platform | What you download | How to install |
| --- | --- | --- |
| Windows x64 | `.exe` installer | Double-click it and follow the prompts |
| macOS (Intel / Apple Silicon universal) | `.dmg` disk image (universal binary) | Open it, then drag the icon into Applications |
| Linux x64 | `.AppImage` / `.deb` / `.rpm` | For AppImage, `chmod +x` it and run it; for deb / rpm use your system package manager |

*Table 1 — Installing on the three platforms. On Linux, if FUSE is reported missing, run it with `--appimage-extract-and-run` instead.*

**An upgrade install does not require you to close the old version by hand.** The installer first asks the running instance to quit, force-closes it if it does not, and then replaces the files; if it truly cannot close it, the install stops with an explicit error instead of producing an app that will not open. Saving your work before upgrading is still advisable. Uninstalling likewise asks the running program to confirm and close first, so files are not held open halfway through removal.

> Note: the download page currently offers three builds — Windows x64, the macOS universal package and Linux x64. The Linux arm64 build is produced in the test channel and has not reached the stable download links yet; on ARM devices, if you hit problems with native modules, use the x64 build for that platform or the test-channel build.

---

## 3. First Launch

On first start the app prepares a default configuration (a profile named `desktop`) and starts the local UI service. You first see a wizard with six steps; you can **skip setup** at any point and fill things in later on the settings page:

| Step | What this step asks | Suggestion |
| --- | --- | --- |
| 1 Welcome | Explains what the wizard will configure | Click **Get Started** |
| 2 Plugin marketplace | Off / `dsh-community-market` (Beta) / `dsh-market`; only one can be enabled at a time | Leaving it off still works; pick one if you want a marketplace, and you can change it later |
| 3 Remote control | Whether to reach this computer from a phone or a browser through Agents-Anywhere (Beta) | Leave it off if unsure; once enabled, pairing is completed under **Phone connection** in the sidebar |
| 4 Computer Use | Whether the AI may operate the desktop (click, type, look at the screen) | Turn it off if you do not need it; once on, every action still needs your approval |
| 5 Recovery mode | Introduces how to reach the Recovery Assistant when the app will not start | Worth a glance — remember that **Recovery Assistant…** is in the tray |
| 6 Built-in plugins | Describes the plugins this installer carries across seven broad categories, then starts installing them one by one | Click **Finish and start** and let it finish |

*Table 2 — The six steps of the first-run wizard.*

The last page first gives you a **category overview**: Memory and Context, Interface and Workspace, Agents and Skills, Documents and Media, Code and Engineering, Robots and Simulation, Connection and Automation — each stating what that category can do for you and how many plugins it holds. Only after you click **Finish and start** does the wizard install them, one at a time, showing for each plugin its name, version, category, full description and a line of thanks to its author. **You do not need to do anything while it installs; just let the progress finish** — 35 packages go in one by one, so the first launch takes a little longer than usual.

> **What happens if you skip setup?** **Skip setup** takes you straight to the main window, and this batch of preinstalled plugins is **not** installed automatically. To get them back: Settings → Desktop tools → **Setup wizard**, run it again and click finish on the last page.

When the wizard finishes you land in the main window. **Closing the window does not quit the app**: by default the close button hides the window to the tray, and the background service and any running tasks keep going. To really quit, use **Quit** in the tray menu.

---

## 4. Main Window at a Glance

| Area | Position | What it does |
| --- | --- | --- |
| Sidebar | Left | Session list, new session, plugin and skill entry points, task board, phone connection, settings; collapsible |
| Conversation area | Centre | The messages between you and it, tool calls as they happen, file changes and command output, rendered charts and panels |
| Input box | Bottom | Where you state the request; attach files, switch models, choose the working directory; interrupt at any time after sending |
| Desktop control bar | Top of the window | Provided by the desktop shell: back / forward, refresh, window controls; its form differs slightly between platforms |

*Table 3 — The four areas of the main window.*

> **The working directory matters.** By default it can only read and write the directory you selected for the session. Checking the directory when you open a session is far cheaper than discovering afterwards that it changed the wrong place.

With the preinstalled plugins in place, the sidebar and the input box also gain some entry points: Skills Centre, task board, cost dashboard, input history, expert teams and more. They all come from the plugins in Section 9; disable the plugin and the entry point disappears.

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
| Open Nonead DSH Desktop | Brings the window back |
| Reload Interface | Equivalent to refreshing a web page; does not restart the background service |
| Open DSH Terminal | Opens the built-in terminal, where you can run `dsh` commands (Windows / macOS only) |
| Export Diagnostics… | Bundles logs and system information for a bug report |
| Enter Safe Mode… | Starts with a temporary environment to isolate a plugin problem (see Section 10) |
| Exit Safe Mode and Restart… | Safe mode only; returns to a normal start |
| Profile: `<name>` | Submenu: switch profile, New Profile…, Manage Profiles… |
| Settings… | Opens the desktop settings page |
| Check for Updates… | Checks for updates manually; when one is available this item becomes Download / Install / Restart |
| Open in Browser | Appears once browser access is on; opens the current interface in your default browser |
| Recovery Assistant… | Enters recovery mode without loading the current profile or its plugins |
| Quit | Really quits the app and stops the background service too |

*Table 4 — The tray menu. Items ending in "…" open a window or dialog.*

> The "Mode: Enhanced / Compatible / Extended" setting mentioned in the previous edition has been removed: since 2.2.9 the window mode is fixed, and settings keep only **Window appearance (material)**.

---

## 7. Settings

The settings entry sits at the bottom of the sidebar (`Settings` → `Desktop Settings`). The sections are:

| Section | What you can change | When it takes effect |
| --- | --- | --- |
| Profile | Choose the profile to start with, create one, delete one (deleting moves it into the recovery backup directory; shared sessions and settings are kept) | Restart |
| Window appearance | Solid colour or a glass background; the Compatible / Extended / Enhanced window modes are gone | Immediately |
| Browser and LAN | Allow opening in a browser, this machine only or the LAN, export the local CA certificate | Immediately or after a restart |
| Desktop notifications | Whether to send a system notification when a regular, background or automated task finishes or fails | Immediately |
| Permissions | View and request system permissions (microphone, screen recording, accessibility and so on) | Immediately |
| Startup | Start the app on login and keep the window in the background | Immediately |
| Background running | Whether the app keeps running in the background after the window is closed | Immediately |
| Desktop tools | Setup wizard, open the data / profile / log directory, developer tools, log level, developer logging, open the Recovery Assistant | Immediately |
| Version and updates | Current version, check for updates, restart | Immediately |
| Plugins and marketplace | Moved to the Plugins page: the marketplace switch and the remote-control switch both live there | — |

*Table 5 — Sections of the desktop settings page.*

> **Where did the plugin marketplace and remote control go?** Since 2.2.9 both have moved from the settings page to the Plugins page; settings now shows a short note and a **Go to the Plugins page** button. The old path "Settings → Plugin marketplace" no longer exists.

> In safe mode this page is read-only, and browser access, LAN access, remote control, notifications and similar items are disabled too — that is by design, not a fault.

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

- If one profile breaks, switch to another and keep working; you do not have to repair it first.
- A new profile contains only the official base components, and **the 35 preinstalled plugins go only into the profile the wizard completed on**. To keep using them under another profile, check the actual list on the Plugins page and install whatever is missing.
- Deleting a profile moves it into the recovery backup directory (it is not erased immediately), and shared sessions and settings are kept; but for that profile it is gone, so confirm before you do it.

---

## 9. Preinstalled Plugins

This section is the heart of this edition of the manual. The 2.2.9 installer **carries 35 plugins** across seven broad categories, installed into the current profile automatically when the first-run wizard completes. What follows first explains what is included and how it gets installed, then introduces each plugin by category, and ends with how to manage them and how to install them again.

### 9.1 What Ships Preinstalled

The installer distributes all 35 plugin archives together (in the `plugins/` directory), and the first-run wizard installs them into the profile one at a time. They are not "optional downloads": they are **there as soon as installation finishes**. Open the Plugins page and you will see all 35 under **Installed plugins**, enabled by default.

| Category | Count | What this category solves | Entry points you will recognise |
| --- | --- | --- | --- |
| Memory and Context | 4 | Lets a conversation remember how it got here, so important facts need not be repeated every time | memory recall, context dashboard, compression |
| Interface and Workspace | 9 | Panels, boards and marketplace tools that shape the workspace the way you want it | sidebar, task board, cost dashboard, plugin marketplace |
| Agents and Skills | 9 | More summonsable agents, expert teams and skills, ready when called | expert teams, Skills Centre, PPT, subagents |
| Documents and Media | 5 | Reads and writes Office documents, spreadsheets, images and video directly | Excel chat, image generation, document to Markdown, video |
| Code and Engineering | 2 | Code review and repository visualisation, so you can see the engineering picture more clearly | Git graph, code review |
| Robots and Simulation | 2 | Drives Universal Robots arms, and lets you practise in offline simulation | robot arm control, offline simulation |
| Connection and Automation | 4 | Hooks up MCP, configuration and history tooling to string a workflow together | MCP connector, configuration migration, input history, prompt rewind |

*Table 6 — Overview of the seven preinstalled plugin categories. Categories and counts come from the `plugin/manifest.json` inside the installer.*

> **Why "preinstalled" rather than "built in"?** Strictly speaking these are ordinary plugins **distributed with the installer and installed into your profile by the first-run wizard** — the same kind of thing you install yourself from the Plugins page, which is why they can be disabled, uninstalled and updated. That is different from genuinely built-in, non-removable base components such as `dsh-base` and `dsh-web-app` (those appear under **Settings → Built-in plugins**).

### 9.2 How Preinstallation Happens

```mermaid
flowchart TB
  A["Installer's plugins/<br/>35 .tgz + manifest.json"] --> B["First-run wizard, page 6<br/>category overview"]
  B --> C{"Click Finish and start?"}
  C -- Yes --> D["Save the wizard's choices"]
  D --> E["Before the Host starts<br/>install one by one (file: local package)"]
  E --> F["Written into the profile's package.json dependencies"]
  F --> G["Added to profile.bundles (enabled)"]
  G --> H["Available in the first session"]
  C -- Skip --> I["Not installed automatically<br/>rerun the wizard to install"]
```

*Figure 3 — The preinstallation flow. Installation happens after the wizard's choices are saved and before the Host starts, so the plugins are already there the first time you reach the main window.*

A few details worth knowing:

- **Installation is one plugin at a time**, and each one is announced on the wizard with its name, version, category, description and author. Do not close the window before all of them are done.
- **Success means the package name appears in the profile's `package.json` dependencies**, not that a command printed no error; when installation finishes the name is also added to `profile.bundles`, otherwise you would get "installed but not enabled".
- **One failing plugin does not block startup**: if some fail, a summary dialog lists each name and reason, and the same is written to the desktop log (`bundled plugin not installed: <name>: <reason>`), while the wizard finishes as usual. Afterwards you can check on the Plugins page which ones are really in the list.
- **Only the profile the wizard completed on gets them.** Profiles created later are clean; rerun the wizard or install from the Plugins page when you need them.

### 9.3 The Full List by Category

The seven categories below cover all 35 plugins. The `v` after each name is the version shipped in the installer; the "Best for" line is advice for choosing, not a functional limit.

#### Memory and Context (4)

- **`@a9i5k4/dsh-auto-memory`** · v3.3.17 · a9i5k4 — Proactive associative memory. Before work starts it recalls the relevant past work and settled decisions and injects them into context; three layers of automatic consolidation turn logs into notes, ledgers and whiteboards. *Best for: a project that runs for many days and has to continue across sessions.*
- **`@yolk_vat-y/dsh-project-memory`** · v0.6.12 · 00080000 — Durable project memory. Indexes documents such as PDFs and Markdown plus code symbols into a project-local store; retrieval cites its source as `path:line`, and tasks, files read and lessons learned are stored too. *Best for: many documents and a large codebase you do not want to read through again and again.*
- **`billion-context`** · v0.1.213 · ranxianglei — Context compression. Folds long conversations into summaries so they finish inside a smaller context window with fewer tokens; the project claims support for single sessions lasting months and tens of billions of tokens in total. *Best for: a session that runs very long and keeps hitting the context ceiling.*
- **`dsh-context`** · v0.83.1 · bowenliang123 — Context insight. A dashboard shows what the context is made of and how it grows, and lets you compress when needed; it provides the `/context` command and a sidebar panel. *Best for: working out who is really filling up the context.*

#### Interface and Workspace (9)

- **`@changfenhuang/dsh-genui`** · v0.16.0 · changfenhuang — Generated UI. The model can render layouts, charts, forms, quizzes, mermaid diagrams and 3D scenes inside a reply using `dsh-ui` fences, and clicks on the panel can be sent back to the model. *Best for: turning an explanation into a clickable panel or comparison table.*
- **`@linxin666/dsh-client-ui-skill-explorer`** · v0.4.16 · linxin666 — Skills Centre. Browses loaded skills by source (built-in, project, user, custom, runtime), toggles whether the model may call them, and creates or deletes skills. *Best for: seeing exactly which skills this machine has and who provides each one.*
- **`@linxin666/dsh-client-ui-task-board`** · v0.4.16 · linxin666 — Task board. Cards are hosted by the Host and really open a DSH session to run, with cron scheduling and cross-platform sleep inhibition. *Best for: reviews, inspections and scheduled pipelines running unattended.*
- **`@michengai/dsh-archive-manager`** · v1.3.1 · MichengAI — Session archive. Archives, restores, favourites and permanently deletes sessions, and can diagnose a damaged session log. *Best for: clearing history out, or getting back a conversation you archived by mistake.*
- **`dsh-better-sidebar`** · v0.30.1 · community contributor — Better sidebar. Puts the file tree, editor, changes, tasks and side chat into one column, independent per session; it also offers other plugins a registration service for sidebar tabs and file viewers. *Best for: editing files while you chat, without switching windows.*
- **`dsh-client-auto-continue`** · v0.17.4 · community contributor — Auto-continue. When a request is interrupted for a non-human reason such as a network error, it automatically sends a localised continue prompt; you can also turn on looping after a successful turn. *Best for: long unattended runs.*
- **`dsh-cost-meter`** · v1.9.62 · community contributor — Cost and quota dashboard. Token and cost totals for this session, today and history, with a built-in catalogue of 170+ model prices matched automatically; it also checks the quota of 16 Coding Plan subscriptions and custom provider balances, and warns before peak/off-peak pricing changes. *Best for: checking spend and subscription quota.*
- **`dsh-find-plugins`** · v0.3.0 · Eray114514 — Plugin discovery. Aggregates five community catalogues and searches GitHub and npm live, ranking by relevance, trust, freshness and popularity rather than by star count alone. *Best for: first checking whether a capability already has a ready-made plugin.*
- **`dshmarket`** · v1.73.17 · community contributor — Visual plugin marketplace. Browse and search community plugins inside DSH and install them with one click; if you pick the wrong one, disable it on the Plugins page. *Best for: browse, click, installed.*

#### Agents and Skills (9)

- **`@deepseek-ai/dsh-tool-subagent`** · v0.2.2-rc.1 · DeepSeek Harness Team — Subagent delegation. Gives the model a named tool that hands an independent task to a chosen subagent backend; each call returns a sub-id, and the runtime handles completion notices and cleanup. *Best for: splitting work that does not depend on itself into parallel runs.*
- **`@michengai/dsh-agency-agents`** · v1.2.27 · MichengAI — Expert library. 331 summonsable professional agents and 5 expert teams built in, divided by ability to handle all kinds of tasks, with support for custom ways of working together. *Best for: naming a specialist perspective directly instead of having the main session analyse everything generically.*
- **`@michengai/dsh-skills-manager`** · v1.4.0 · MichengAI — Skill management. Loads and safely manages the machine's agent skills in one place, with installation from GitHub, preview of updates and backup/rollback. *Best for: gathering skills scattered across places into one place to maintain.*
- **`@tt-a1i/archify-dsh`** · v1.1.0 · tt-a1i — Architecture diagram skill. Brings Archify into DSH as a pure skill package, so the model can generate architecture, flow, sequence, data-flow and state diagrams from a description. *Best for: mapping a system's structure or expressing a technical plan.*
- **`@weibaohui/skills-management`** · v0.9.3 · weibaohui — Skill marketplace. One page manages the skills of the various coding agents on this machine (Claude, ZCode, Codex and a dozen other executors), with one-click adoption into the DSH user library; it includes a marketplace of 6600+ skills and reports the injection cost of each skill. *Best for: organising skills across tools, or checking the token cost before installing.*
- **`@wenaixi/dsh-superpower`** · v8.0.0 · wenaixi — Engineering skill pack. Ports the 15 engineering-discipline skills of obra/superpowers, with each skill description switchable between Chinese and English and each skill independently toggleable. *Best for: adding a systematic set of method constraints to everyday development.*
- **`dsh-github-skills`** · v0.2.1 · community contributor — GitHub workflow skills. Takes OpenAI Codex's GitHub workflow semantics as its upstream baseline and adapts them to DSH's multiple providers, approval mechanism and on-demand skill loading. *Best for: getting the agent to handle issues, PRs and Actions more consistently.*
- **`dsh-ppt-master`** · v6.1.0 · community contributor — PPT generation workflow. Produces editable PPTX from content, and can also emit SVG snapshots, fill native templates and enhance an existing PPTX. *Best for: turning an outline or an article into a deck quickly.*
- **`dsh-superagent`** · v0.1.0 · DeepSeek Harness Team — Proactive agent prototype. Watches a GitHub repository (optionally Lark), evaluates requests against a policy, turns authorised requests into tickets and runs them in separate sessions, with a web panel summarising what needs a human. **A DeepSeek research prototype, not an official product.** *Best for: observing and experimenting with the "proactive agent" shape; not recommended for production workflows yet.*

#### Documents and Media (5)

- **`dsh-excel-chat`** · v0.43.0 · community contributor — Excel chat. Reads, edits and cleans spreadsheets and generates reports in natural language, re-checking formulas and fixing silent errors after every edit; the core operations do not need Excel installed locally (charts and PDF export go through Windows Excel). *Best for: bulk edits and cleaning dirty data.*
- **`dsh-image-gen`** · v0.11.1 · shanliuling — Image generation. Draws and edits images inside DSH by talking, with channels including Gemini, OpenAI, Seedream, DashScope and a local ComfyUI, and support for subscription accounts without an API key. *Best for: illustrations, edits, or generating assets in bulk.*
- **`dsh-markitdown`** · v0.2.2 · community contributor — Document to Markdown. Calls Microsoft MarkItDown to convert PDF, Word, Excel, PPT, HTML, CSV, EPUB or a URL into body text the model can read. *Best for: converting first, before reading any non-text file.*
- **`dsh-remotion`** · v0.10.5 · stardustlc — Video workbench. Turns a React project into video, with the official Remotion skills, project search, templates, asset ordering, Studio preview and MP4 export built in. *Best for: generating animated video from code.*
- **`dsh-univer-office`** · v0.4.0 · DreamNum — Office integration. Brings spreadsheets, documents, presentations, canvas and multi-dimensional tables into DSH, where changes can be previewed, approved or discarded in the conversation. *Best for: collaborative editing and review around Excel, Word and PPT.*

#### Code and Engineering (2)

- **`@linxin666/dsh-client-ui-git-graph`** · v0.4.14 · linxin666 — Git graph. Switches branches in an empty session and shows a visual commit graph and worktree isolation; Git operations run in the host process with safety guards. *Best for: multi-agent parallel development, or when you would rather not go back to a terminal for git.*
- **`@michengai/dsh-code-review`** · v1.0.9 · MichengAI — Code review. Starts a review in the current session, has an independent subagent inspect the Git changes, the source, the callers and the tests, and brings the report back to the main session; review by scope or by requirement, and the report can be in Chinese or English. *Best for: a machine review pass before merging.*

#### Robots and Simulation (2)

- **`dsh-nonead-universal-robots`** · v0.8.6 · NONEAD — UR robot arm control. Drives Universal Robots collaborative arms in natural language, with pose reading, joint motion, drawing and I/O. *Best for: teaching and debugging without writing scripts.*
- **`dsh-nonead-ursim`** · v0.3.15 · NONEAD — UR offline simulation. Stages and validates Universal Robots motion in simulation without connecting a real robot; kinematic-level modelling. *Best for: getting trajectories and logic right first, then running them on the real robot.*

#### Connection and Automation (4)

- **`dsh-config-manager`** · v0.7.0 · community contributor — Configuration management. Backs up, restores, exports, imports, migrates and syncs DSH configuration in one click, covering settings, plugins, MCP, skills and workspaces, with scheduled backups too. *Best for: moving a whole environment to another machine.*
- **`dsh-mcp-connector`** · v0.2.97 · community contributor — MCP connector. A data marketplace with hundreds of connectors built in, unified authorisation management, cross-connection tool search and connection troubleshooting, supporting OAuth, API keys and HTTP/stdio. *Best for: hooking up enterprise, financial, legal, patent and research data.*
- **`dsh-nonead-prompt-recall`** · v0.8.7 · NONEAD — Input history. Press `↑` in an empty input box to recall the previous instruction, `↑` again to go further back and `↓` to come forward; history is saved per workspace and survives restarts. Next to the model selector there is also a rewrite button that improves a draft while keeping its `@` references. *Best for: reusing the same batch of instructions.*
- **`dsh-nonead-prompt-rewind`** · v0.5.4 · NONEAD — Prompt rewind. Rolls back in place to any earlier user message with one click, refilling the input box with it; it can also restore the files that write-type tools changed, without relying on git. *Best for: starting over cleanly after a wrong turn.*

### 9.4 Disabling, Uninstalling and Installing Again

- **Disable first, uninstall second**: disabling only stops it loading on the next start; the installed files and configuration remain, so you can turn it back on at any time. Uninstalling runs `dsh plugin remove` to delete the package, and the interface asks "Uninstalling removes the features it provides."
- **Uninstalling a preinstalled plugin frees very little space**: the original `.tgz` files stay in the program directory under `plugins/`; what you delete is the installed copy inside the profile. To really slim things down, use an installer without those packages rather than uninstalling them one by one.
- **Installing it back**: Settings → Desktop tools → **Setup wizard**, run to page 6 and click **Finish and start**; it installs whichever packages the profile is missing. You can also install by hand using the routes in 9.5.
- **Protected components cannot be touched**: the components the plugin manager itself needs (Host, the web service, file access and so on) are marked "Required by plugin management; cannot be disabled or uninstalled". Built-in base components such as `dsh-base` and `dsh-web-app` never enter the manageable list at all; you can only inspect their state under **Settings → Built-in plugins**.

### 9.5 Installing More Plugins Yourself: Three Routes

| Route | Best for | How to use |
| --- | --- | --- |
| Plugins page | Official and third-party plugins | **Plugins** on the left → **Add plugin** → **Install a third-party plugin**; enter an npm package name, a Git repository address or a local directory |
| Plugin marketplace | Community third-party plugins | First enable a marketplace on the Plugins page (or in step 2 of the wizard) and restart, then search and install there |
| DSH terminal | Known package names, batch operations | Tray → **Open DSH Terminal**, then run `dsh plugin add <package>` |

*Table 7 — The three ways to install a plugin.*

**The Plugins page** (**Plugins** on the left; its subtitle is "Install, enable, and configure plugins") does two jobs:

- **Installing something new**: click **Add plugin**, choose **Install a third-party plugin**, and enter an npm package name (such as `dsh-xxx` or `@author/plugin`), a GitHub repository address or a local directory. You can pick the registry during installation: the default registry, the official registry, the mainland China mirror, or a custom internal npm registry.
- **Managing what is installed**: in **Installed plugins** you can enable, disable, uninstall and check for updates, and see each plugin's version, source and running state.

**The plugin marketplace** has two options: `dsh-community-market` (the built-in open marketplace, with custom data sources, Beta) and `dsh-market` (a popular community marketplace drawing on awesome-dsh-plugin, shipped under the package name `dshmarket`). Only one can be enabled at a time; a marketplace is itself a plugin, so it can also be switched on and off on the Plugins page.

**The three terminal commands** (without `--profile` they act on the active profile):

```bash
dsh plugin add <package>      # install
dsh plugin remove <package>   # uninstall
dsh plugin update             # update installed plugins
```

### 9.6 Restart After Installing, Then Confirm

A newly installed plugin is only loaded after you **restart the app** — when installation finishes, the interface says "Installed; restart DSH to load it." To confirm it is really there:

1. Open the Plugins page and check that it appears under **Installed plugins** and is enabled.
2. Look in the sidebar for its entry point (a marketplace, a board, an expert-team page, a cost page and so on).
3. If you are still unsure, open **Settings → Logs**, raise the log level and restart once; a failed load usually leaves an explicit error.

### 9.7 What If a Plugin Breaks the App?

You do not need to reinstall the system or delete your data directory. Go through the Recovery Assistant in Section 10: first disable the one you installed most recently under **Plugin management**, then start again; if that is not enough, use **Roll back** to return to the last checkpoint that could start. Preinstalled plugins are no different — they behave exactly like the ones you install later.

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
- Browser access, LAN access, remote control, desktop notifications and other items that depend on persisted configuration are unavailable.
- A "Safe mode" banner stays at the top of the interface, reminding you that you are running in the temporary environment.

**Leaving**: tray → **Exit Safe Mode and Restart…**. The temporary environment is cleaned up on the next normal start, so it does not sit on disk taking up space.

### 10.2 The Recovery Assistant (Recovery Mode)

**When you land here:**

- You chose **Recovery Assistant…** from the tray yourself.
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

*Table 8 — The six tabs of the Recovery Assistant.*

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
  E --> F["Old instance exits automatically → files replaced"]
  F --> G["New version starts; profiles and plugins kept"]
```

*Figure 4 — The update flow.*

Five stages: **check → download → install → restart → confirm the version**. Four reusable actions:

- **Check manually**: tray → **Check for Updates…**, or Settings → Version and updates → **Check for Updates**.
- **Restart**: Settings → Version and updates → **Restart**; you can also click the update notice in the title bar.
- **Clear installation leftovers**: a failed update is usually an old instance holding the files. Quit from the tray and run the installer again; there is no need to delete directories by hand.
- **Go back**: if you only want the last state that could start, use **Roll back** in the Recovery Assistant. To move to the stable-channel installer instead, get the matching version from the download page and install over the top — profiles and plugins are kept either way.

> Updates do not touch your profiles, plugins or session data — they live in the data directory, and the installer only replaces the program itself. But **an updated installer brings a new list of preinstalled plugins**: plugins added to the new list are not installed automatically into an existing profile; use the wizard or install them by hand.

---

## 12. Troubleshooting

Match the symptom first, then decide whether the Recovery Assistant is needed.

| Symptom | First step | If that does not help |
| --- | --- | --- |
| Double-clicking the icon does nothing / a blank window | Quit from the tray and start again; check whether an instance is already running | Go to the Recovery Assistant from the tray and see which startup stage it stops at |
| Startup hangs or keeps restarting | Recovery Assistant → **Switch profile** to one that works | Recovery Assistant → **Plugin management** → disable the plugin you installed most recently |
| The first-run wizard installs plugins very slowly or stalls | 35 packages go in one at a time — let the progress finish; a single failure does not block startup | Look for `bundled plugin not installed` in **Settings → Logs** |
| The interface errors or panels return 4xx after installing a plugin | Disable that plugin on the Plugins page and restart | Uninstall it and install an alternative |
| A plugin is installed but nothing happens | Check on the Plugins page that it is enabled, then quit completely and start again | Look for a load error under **Settings → Logs** |
| The window is gone and the app cannot be found | Check the tray icon; the app does not quit by default | Tray → **Open Nonead DSH Desktop** |
| A task goes quiet halfway through | Check whether it was stopped for safety or is waiting for confirmation; check the log level | Export diagnostics and report it with the timestamp |
| The app will not open in a browser | Confirm browser access is on | Turn **Allow opening in a browser** back on in settings |
| A device on the LAN cannot connect | Confirm LAN access is on and the device trusts the certificate | Check the firewall and whether the machine's IP has changed |
| An update will not install | Quit the app from the tray and run the installer again | Export diagnostics and attach the installer error screenshot |
| The settings page is greyed out | You are most likely in safe mode — check the banner at the top | Exit safe mode and restart |

*Table 9 — Common symptoms and what to do.*

### Exporting Diagnostics

Tray → **Export Diagnostics…**, or the same item at the bottom of the settings page. The bundle contains local paths, logs, system information, and memory fragments from a crash. **Read it yourself before sharing**: paths and session fragments can contain private content.

---

## 13. Where Your Data Lives and Where to Get Help

| Content | Location |
| --- | --- |
| Application data (profiles, settings, sessions, plugins) | Windows: `%APPDATA%\Nonead DSH Desktop`; macOS: `~/Library/Application Support/Nonead DSH Desktop`; Linux: `~/.config/Nonead DSH Desktop` |
| The program itself | On Windows it installs into the current user's directory by default (changeable at install time; the example on this machine is `D:\Software\Nonead DSH Desktop`); on macOS, Applications; on Linux, wherever the AppImage lives or the package manager's install path |
| Original packages of the preinstalled plugins | `plugins/` under the program's resource directory (35 `.tgz` files and `manifest.json`) |
| Desktop logs | Switch them on under Settings → Desktop tools; they travel with the diagnostic bundle |
| Session files | The session store inside the data directory; Recovery Assistant → **Diagnostics** opens the profile directory directly |
| Your project files | The working directory you pick per session — **not** inside the application data, and not deleted on uninstall |

*Table 10 — Where your data lives. With a standalone install or a changed install directory, use the actual path.*

### More Documentation

- `README.md` / `README.zh.md`: installation, build, development environment.
- `docs/`: architecture notes, the release process, the plugin development guide.
- `Nonead-DSH-Desktop-User-Manual.en.md` in the same folder and the HTML editions in eight languages: corresponding content for side-by-side reference.
- `CHANGELOG.md`: the changes in each version; the 2.2.9 entry has a built-in plugin list (35) that matches this manual.

---

## Acknowledgements

This product stands on the upstream DeepSeek Harness and the open-source community: Electron, Node.js, pnpm, Python, and the Cordis plugin system with the official bundle ecosystem. Thanks to the upstream maintainers and to every contributor.

The 35 plugins distributed with the installer come from the following authors and teams (sorted by name; one author may contribute several):

- **a9i5k4**: automatic memory
- **changfenhuang**: generated UI
- **DeepSeek Harness Team**: subagent delegation, proactive agent prototype
- **DreamNum**: Univer Office integration
- **Eray114514**: plugin discovery
- **linxin666**: Git graph, Skills Centre, task board
- **MichengAI**: expert library, session archive, code review, skill management
- **ranxianglei**: context compression (billion-context)
- **shanliuling**: image generation
- **stardustlc**: Remotion video workbench
- **tt-a1i**: Archify architecture diagrams
- **weibaohui**: skill marketplace
- **wenaixi**: superpowers engineering skill pack
- **00080000**: durable project memory
- **bowenliang123**: context insight
- **NONEAD**: input history, prompt rewind, UR robot arm, UR offline simulation
- **community contributor**: better sidebar, auto-continue, configuration management, cost dashboard, Excel chat, document to Markdown, MCP connector, PPT generation, visual plugin marketplace, GitHub workflow skills

Each plugin's version, author and full description ship in `plugins/manifest.json` and are also visible in the detail view on the Plugins page.

---

*This manual is updated with each version. If you find something that no longer matches the version you are running, please open an issue on GitHub / GitCode.*
