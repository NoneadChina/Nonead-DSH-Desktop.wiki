# Nonead DSH Desktop User Manual

![NONEAD AI · Harness](https://www.nonead.com/software/ndsh-desktop/Nonead-DSH-Desktop-User-Manual/assets/nonead-ai-harness.png)

> **User Manual · English Edition**
> From installation to everyday use — how to work with it, where to look, and what to do when something goes wrong.

| Item | Details |
| --- | --- |
| Version | 2.2.8 (DSH runtime 0.2.2-rc.1) |
| Platforms | Windows x64 · macOS Universal · Linux x64 |
| Publisher | Tuode Technology (NONEAD) |
| Date | November 2026 |
| Plugin list | Measured on this machine · snapshot 2026-11-08 |
| Audience | First-time users of this product |
| Reading order | Read the chapters in order, or jump straight to the section you need |
| Links | GitHub · GitCode · Website · Download (auto-detects your OS) |
| Languages | 中文 · English · Deutsch · Español · Français · 日本語 · Português · Русский (switchable in the HTML edition) |

---

## About This Manual

This is an operating manual for ordinary users. It does not require you to write code, and you do not need Node.js, pnpm, or any other development tool installed beforehand — the installer bundles the entire runtime, so it works as soon as installation finishes.

> Note: figure numbers in this document match the HTML edition in the same folder exactly, so you can compare the two versions side by side.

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

*Figure 1 — Three layers; your day-to-day work only touches the top one.*

> **How is this different from the web version?** The web version can only chat. The desktop version gives it your whole computer: read your files, run commands, install plugins, connect to your working directories — all locally, on your machine. Your data does not leave the machine.

---

## 2. Installation

Get the installer for your platform from the product download page and double-click it. The installer already includes Electron, Node.js, pnpm, and a pinned version of the DSH runtime, so **you do not need to install any environment separately**.

| Platform | Download | How to install |
| --- | --- | --- |
| Windows x64 | `.exe` installer | Double-click and follow the prompts |
| macOS (Intel / Apple Silicon universal) | `.dmg` disk image | Open it, then drag the icon into Applications |
| Linux x64 | `.AppImage` | Run `chmod +x` to make it executable, then double-click or run from the command line |

*Table 1 — Installation on the three platforms. On Linux, if FUSE is missing, run it with `--appimage-extract-and-run` instead.*

Note: Windows ARM64 is currently an experimental build. The bundled Python / Node runtimes are still x64 payloads, and it has not been fully validated on ARM devices. Regular users should use the x64 build.

---

## 3. First Launch

On first start, the app prepares a default configuration and starts the local UI service. You will see a short wizard:

1. **Welcome page** — what the product is.
2. **Plugin marketplace** — whether to enable the community plugin marketplace. Choosing "do not enable" is remembered, and you will not be asked again.
3. **Remote control** — whether to allow phones and other devices to connect to this desktop.
4. **Computer Use** — whether it may operate your mouse and keyboard.
5. **Recovery mode** — how the "safety net" works when something goes wrong.

> **Closing the window does not quit the app.** Clicking the close button hides the window to the system tray, and the app keeps running. To really quit, right-click the tray icon and choose **Quit**.

---

## 4. Main Window at a Glance

The main window is simple: four areas, top to bottom and left to right — ① desktop frame, ② sidebar, ③ conversation area, ④ input box.

*Figure 2 — The four areas of the main window: ① desktop frame ② sidebar ③ conversation area ④ input box.*

| Area | What it does |
| --- | --- |
| Desktop frame | The 36-pixel dark bar at the top. Drag the empty part to move the window; the icons on it are clickable. |
| Sidebar | Session list, workspace and file entry points, plugin entry points. Switch sessions at any time — history is kept. |
| Conversation area | Your messages, its replies, and tool execution results all appear here. |
| Input box | Where you describe what you want. The more specific you are, the closer the result. |

*Table 2 — What each of the four areas does.*

---

## 5. Your First Conversation

1. Describe what you want in plain language in the input box, for example: "Convert every png in this folder to webp, keeping the original dimensions."
2. Press Enter. It first understands, then plans, and calls tools when needed.
3. For risky operations — **writing, deleting, running commands** — a native confirmation dialog appears and you approve or reject it.
4. Results appear in the conversation. If you are not satisfied, just say "change it to…". You do not have to start over.

> **A tip for writing requests:** say what to operate on, to what standard, and what must not be touched. That works far better than only saying what to do. It cannot see context you have not stated.

---

## 6. The Tray Menu

Most system-level operations live behind the tray icon. Right-click it and you will see these entries:

*Figure 3 — The six tray entries. The three you will use most are Settings, Check for Updates, and Recovery Assistant.*

- **Settings** — open the desktop settings page.
- **Check for Updates** — check manually; you get a result even when you are already on the latest version.
- **Switch Profile** — move between configuration profiles (see Section 8).
- **Recovery Assistant** — roll back to the most recent configuration that worked when startup fails.
- **Open DSH Terminal** — open a terminal with the environment variables already configured.
- **Quit** — actually close the app.

---

## 7. Settings

The settings page is organized into five sections, left to right: General · Profile · Tools · Recovery · Permissions.

*Figure 4 — The five sections of the settings page.*

| Section | What you can do here |
| --- | --- |
| General | Launch at login, UI language, local Web port, update card (including release notes and a manual check). |
| Profile | View and create profiles, and switch the active one. |
| Tools | Open the DSH terminal, restart normally, restart in recovery mode. |
| Recovery | List health snapshots and roll back. Before each rollback, a snapshot of the current state is saved first. |
| Permissions | Manage system permissions such as Computer Use. |

*Table 3 — What each of the five sections is for.*

> **Small tip:** if you pin the local Web port, settings saved in the UI (such as some plugin preferences) can only be read again after a restart. Unless you have a specific need, leave it at the default and let the system assign a port.

---

## 8. Profiles: Multiple Configurations

A profile is "a self-contained configuration set": a different plugin combination, a different set of patches, different settings. You can keep several of them and switch by scenario without any of them interfering with the others.

```mermaid
flowchart LR
  A["Current profile<br/>e.g. desktop"] --> B["Tray → Switch Profile<br/>pick a profile"] --> C["Ordered restart<br/>a few seconds"]
  C -.->|startup failed| D["Automatically returns to the last working configuration<br/>or roll back manually with Recovery Assistant"]
```

*Figure 5 — Switching profiles: select → ordered restart → automatic fallback on failure.*

Three things to remember:

- Switching profiles **restarts the app**. That is by design, not a hang.
- Plugins are **not** copied between profiles. If another profile needs a plugin, install it there explicitly from the terminal.
- In most cases all profiles share the same sessions and settings data, so your history is still there after switching.

---

## 9. Plugins and the Plugin Marketplace

Plugins are how you add capabilities: new models, new tools, UI panels, automation flows. Official plugins install directly, and several can be active at the same time.

Two ways to install:

- **Plugin marketplace** — browse, search by name, and click install inside the UI. The marketplace and the desktop app share one bundle and do not conflict.
- **Command line** — in the DSH terminal opened from the tray, run `dsh plugin add <plugin-name>`; use `remove` to uninstall and `update` to upgrade.

> **Restart after installing.** The app must be restarted after any plugin change before the new plugin is loaded. If it seems to do nothing, first confirm the command ran against the profile you are actually using, then restart again.

---

## 10. What All 35 Installed Plugins Do

This section goes through the 35 plugins **actually installed** in your current `desktop` profile, one by one — names and versions measured on this machine (snapshot 2026-11-08). They are grouped by purpose into seven groups; each group starts with a one-line overview, then explains what each plugin does and when you would reach for it.

*Figure 6 — Seven categories by purpose (plus 1 system-maintenance plugin: Config Backup, see item 35 at the end).*

| Group | Count | Plugins |
| --- | --- | --- |
| Memory and context | 5 | auto recall, project retrieval, context insight, prompt history, prompt rewind |
| Skills and experts | 8 | skills manager / marketplace / center, engineering skills pack, expert team, GitHub workflow, architecture diagrams, PPT |
| UI and efficiency | 8 | auto-continue, better sidebar, task board, Git graph, inline UI, voice notifications, cost meter, archive manager |
| Collaboration and development | 8 | subagent delegation, Claude Code / Codex subagents, code review, watch agent, plugin discovery, marketplace, MCP |
| Robot control | 2 | UR real-robot control, UR offline simulation (built in-house by NONEAD) |
| Images and media | 3 | image generation workbench, Remotion video workbench, Univer document preview |
| System maintenance | 1 | config backup |

They are not isolated. In practice they form a chain from "remember the context" to "deliver the result":

```mermaid
flowchart LR
  A["① Remember<br/>memory · context"] --> B["② Pick skills<br/>skills · expert team"] --> C["③ Do the work<br/>subagents · robots"] --> D["④ Deliver<br/>docs · video · images"] --> E["⑤ Review<br/>code review · cost"]
```

*Figure 7 — The typical collaboration chain. You do not wire it up manually: plugins connect to each other through DSH service injection.*

> **Three operations worth memorizing:** install with `dsh plugin add <plugin-name>`, uninstall with `remove`, upgrade with `update`. Restart the app after any change. Commands apply to the active profile by default; add `--profile <name>` to target another one.

### Category 1 · Memory and context (5)

> This category solves the problem of "it can't remember what was said last time".

#### 1. Auto memory `@a9i5k4/dsh-auto-memory` · 3.3.17

Proactive associative memory: relevant memories are recalled automatically before the model speaks, organized across three layers on its own, and repeated workflows can be distilled into skills.

**How to use**: no extra steps — it decides what to recall by itself; to have it tidy old memories, say "organize my recent experience".

#### 2. Project memory `@yolk_vat-y/dsh-project-memory` · 0.6.11

Indexes documents (PDF / Markdown / plain text) and code symbols into a per-workspace, searchable library; recall comes with source citations.

**How to use**: when you enter a project, have it index once; afterwards ask "how is XX implemented in this project" and it answers with file citations.

#### 3. Context insight `dsh-context` · 0.82.1

Shows what the current context is made of and how much it takes, and trims it accordingly so conversations do not get slower as they grow.

**How to use**: when the conversation slows down or the context is reported as too long, open its panel to see the composition and drop history you no longer need.

#### 4. Input history `dsh-nonead-prompt-recall` · 0.8.7

With an empty input box, press ↑ to bring back the previous input, and press it again to walk further back; press ↓ to come forward. History is stored per workspace and survives restarts. Next to the model selector there is also a rewrite button: it rewrites your half-written prompt with the current model, and `@` references are preserved.

**How to use**: to reuse that long prompt from a moment ago without retyping it, press ↑ in an empty input box.

#### 5. Conversation rewind `dsh-nonead-prompt-rewind` · 0.5.4

Rewinds the conversation to an earlier turn inside the window, and can restore the workspace files at the same time.

**How to use**: use it when you went in the wrong direction and want to "go back three steps and start again" — cheaper than opening a new session.

### Category 2 · Skills and experts (8)

> This category solves "when a concrete task comes up, how to make it follow a professional playbook".

#### 6. Skills manager `@michengai/dsh-skills-manager` · 1.2.35

Loads and safely manages local Agent Skills in one place, so skills from several sources do not overwrite each other.

**How to use**: after installing a new skill, confirm here that it loaded correctly and its origin is clear, then decide which ones to enable.

#### 7. Skills market `@weibaohui/skills-management` · 0.9.3

One page that manages the skills of every coding assistant on this machine (Claude, Codex, ZCode, and more than ten others), with one-click consolidation into DSH; includes a marketplace of 6600+ skills, sortable by injection cost.

**How to use**: search here first when you want an off-the-shelf skill for a capability; check its token cost before installing, and don't install too many at once.

#### 8. Skills hub `@linxin666/dsh-client-ui-skill-explorer` · 0.4.15

Browse loaded skills by origin (built-in / project / user / custom / runtime); enable, disable, create, and delete them.

**How to use**: when you suspect a skill is not taking effect, check here which layer it belongs to and whether it was disabled.

#### 9. Engineering skill set `@wenaixi/dsh-superpower` · 8.0.0

Packages 15 obra/superpowers engineering skills (requirement clarification, TDD, systematic debugging, code review, and more) with bilingual descriptions, individually switchable.

**How to use**: let development tasks go through this flow first; switch off individual skills you don't need to reduce interference.

#### 10. Expert teams `@michengai/dsh-agency-agents` · 1.2.26

331 summonable specialist agents across 22 divisions; summon a single expert on demand or assemble a team.

**How to use**: for a question that needs a specialist's eye, just say "have XX expert look at this"; complex tasks can be handled by a parallel team.

#### 11. GitHub workflow skills `dsh-github-skills` · 0.2.1

Ports the GitHub workflow semantics from OpenAI Codex: reviewing PRs, handling review comments, checking CI, publishing, and more.

**How to use**: inside a repository, say "look at the review comments on this PR" or "why did CI fail", and it follows the matching workflow.

#### 12. Architecture diagrams `@tt-a1i/archify-dsh` · 1.0.0

Turns requirements or code structure into interactive architecture, workflow, sequence, and lifecycle diagrams as standalone HTML, with dark and light themes and export.

**How to use**: say "draw the architecture of this system" — it reads the code before drawing, rather than inventing a layout.

#### 13. PPT master `dsh-ppt-master` · 6.1.0

An AI-driven presentation workflow: generate editable PPTX decks, reconstruct page visuals, and fill native templates.

**How to use**: give it a topic and key points, or have it build from an existing document; to change the layout say "switch to a native template".

### Category 3 · Interface and efficiency (8)

> This category improves "the interface you see every day" and "how much it costs".

#### 14. Better sidebar `dsh-better-sidebar` · 0.30.1

Pulls the file tree, editor, changes, tasks, and side chats into one column, isolated per session. It also exposes a service so other plugins can mount their own tabs and file viewers into this sidebar — the "right-hand panel keeps reporting 4xx" case in Section 12 is a plugin that never got that service.

**How to use**: while editing code you don't need to switch windows back and forth — view files, see diffs, and open a side chat directly on the right.

#### 15. Task board `@linxin666/dsh-client-ui-task-board` · 0.4.15

A Host-authoritative task board: cards can actually execute, with cron scheduling and cross-platform sleep protection.

**How to use**: break the work into cards on the board and let it run them in order or on schedule.

#### 16. Git graph `@linxin666/dsh-client-ui-git-graph` · 0.4.14

A branch picker plus a Git relationship graph for empty sessions, with real Host-side git operations and safety checks.

**How to use**: before starting a new session, read the branch relationships on the graph so you don't start work on the wrong branch.

#### 17. Inline interactive UI `@changfenhuang/dsh-genui` · 0.15.0

Renders interactive components directly in replies: layout, charts, function plots, forms, quizzes, and more.

**How to use**: when you want a chart or a comparison, just say "show me as a table/chart" and it renders as an operable panel.

#### 18. Voice notifications `dsh-notify-say` · 0.5.3

Desktop notifications are actually spoken aloud: Windows built-in TTS works out of the box (nothing to download), VOICEVOX voices are optional, and it can fall back to system sounds. It also waits until every subagent you dispatched has finished before announcing "this round is done".

**How to use**: let a long task run while you do something else; it makes a sound when it completes. You can switch voices in Settings.

#### 19. Cost meter `dsh-cost-meter` · 1.9.58

Tracks this session's and today's cost, with a built-in catalogue of 170+ model prices matched automatically; it also queries subscription quotas across 16 Coding Plans, and custom-provider balances (any HTTP endpoint), shown as progress bars.

**How to use**: glance at today's spend before a long task; compare unit prices when switching models so you don't use an expensive model for cheap work.

#### 20. Session archive `@michengai/dsh-archive-manager` · 1.2.8

Archive, restore, pin, and permanently delete sessions, and diagnose corrupted session logs.

**How to use**: archive the old ones when the session list gets too long; if a session won't open, diagnose its log with this first.

#### 21. Auto-continue `dsh-client-auto-continue` · 0.17.4

When a session stops for a reason that isn't yours — a network error, for example — it sends a continuation prompt on your behalf and picks the conversation back up; the engine runs inside the host process, so it keeps working even after you close the browser tab. By default it only recovers from interruptions; the autonomous loop that keeps going after a task finishes has to be turned on explicitly in Settings.

**How to use**: turn it on when your network is unreliable or when you're running a long task, and the conversation is already picked up when you come back; if you want it to keep working round after round on its own, enable the autonomous loop separately.

### Category 4 · Collaboration and development (8)

> This category turns "one assistant" into "one team".

#### 22. Subagent delegation `@deepseek-ai/dsh-tool-subagent` · 0.2.2-rc.1

A model-facing subagent delegation tool: hand a self-contained subtask to another agent to do, without consuming the current conversation's context.

**How to use**: when a task splits into pieces that don't depend on each other, have it dispatch them in parallel and keep only the conclusions in the main conversation.

#### 23. Claude Code subagent `@deepseek-ai/dsh-subagent-claude-code` · 0.2.2-rc.1

A one-shot Claude Code subagent built on the official Agent SDK: give it a task and collect the result once it finishes.

**How to use**: name it explicitly when you need Claude Code's capabilities (large-scale code changes, running tests).

#### 24. Codex subagent `@deepseek-ai/dsh-subagent-codex` · 0.2.2-rc.1

A one-shot Codex subagent built on the official app-server protocol.

**How to use**: use it when you want a piece of implementation completed independently by Codex; it can coexist with the Claude Code subagent.

#### 25. Code review `@michengai/dsh-code-review` · 1.0.8

Codex-style code review: an independent native sub-agent, selectable review scope, reports in English or Chinese.

**How to use**: before committing, ask "review my changes this time" — it checks by scope across the diff, related code, and uncommitted files.

#### 26. Repository watcher agent `dsh-superagent` · 0.1.0

A proactive agent for a single GitHub repository: watches GitHub (optionally Feishu/Lark) and evaluates incoming requests against rules.

**How to use**: enable it when you want it to watch issues / PRs for you; first confirm which repository it applies to and its trigger rules.

#### 27. Plugin discovery `dsh-find-plugins` · 0.3.0

Finds plugins across five community catalogues plus live GitHub / npm search, ranked by relevance × trust × freshness × popularity.

**How to use**: before adding a capability, ask "is there a plugin for this" — more accurate than rummaging through the marketplace directly.

#### 28. Plugin marketplace `dshmarket` · 1.73.14

A visual plugin marketplace inside the interface: browse, search, one-click install.

**How to use**: open the marketplace from the settings page, and click Install when you find what you want; it takes effect only after a restart.

#### 29. MCP connectors `dsh-mcp-connector` · 0.2.94

An MCP marketplace for enterprise, financial, legal, patent, and research data sources, managing authorization, search, and invocation.

**How to use**: when you need external data, find the connector here and authorize it first; check what permissions a call requires before invoking it.

### Category 5 · Robot control (2, built in-house by NONEAD)

> This category lets DSH drive Universal Robots arms directly in natural language.

#### 30. UR real-robot control `dsh-nonead-universal-robots` · 0.8.6

Control UR robot arms in natural language: read state, move joints, move linearly, force mode, I/O and registers, conveyor tracking, and more, built on the same logic as the in-house nUR MCP Server.

**How to use**: say "connect 192.168.x.x" first, then issue actions. Motion commands are subject to an approval gate by default and need your confirmation one by one.

#### 31. UR offline simulation `dsh-nonead-ursim` · 0.3.14

The offline-simulation variant of the same logic: drive a virtual UR arm to validate trajectories when no real robot is present.

**How to use**: get the motion working in simulation and confirm nothing collides before going on the real arm; simulation models kinematics only — force mode and I/O have no semantics.

### Category 6 · Images and media (3)

> This category turns results into things you can deliver directly: images, video, documents.

#### 32. Image generation workbench `dsh-image-gen` · 0.10.3

Brings ChatGPT-style image generation into DSH: Gemini, OpenAI, Seedream, and DashScope are supported, and local ComfyUI workflows can be used too; it comes with a canvas where you can sketch and pick reference images.

**How to use**: say "draw a ..." and it produces the image attached straight to the conversation; to change an existing image say "change this one to ...". Switching provider or model has to be stated explicitly — by default it uses the one configured in Settings.

#### 33. React video workbench `dsh-remotion` · 0.10.5

Official Remotion skills plus project retrieval, templates, asset ordering, Studio preview, and MP4 export.

**How to use**: enable it when you need a video or a title card; look at templates before editing — faster than writing components from scratch. Preparing the environment the first time downloads dependencies, so it needs network access.

#### 34. Univer document preview `dsh-univer-office` · 0.4.0

DSH × Univer integration: inline document preview, floating worktree windows, and review actions at session end.

**How to use**: when it produces spreadsheets / documents / slide decks, the result previews right in the panel — no need to download and open it.

### Category 7 · System maintenance (1)


#### 35. Configuration backup `dsh-config-manager` · 0.4.3

Backs up, restores, exports, imports, migrates, and syncs a whole DSH configuration: settings, plugins, MCP, skills, agent presets, and more.

**How to use**: export once before a major configuration change; when moving to another machine, restore with import — far faster than reconfiguring item by item.

## 11. Updates

The app checks for new versions quietly in the background without bothering you. When a new version is found, it only notifies through the tray; it never pops up on its own.

```mermaid
flowchart LR
  A["Check for updates"] --> B["New version found<br/>tray notification"] --> C["Download"] --> D["Install"] --> E["Restart and done"]
```

*Figure 8 — The five stages of an update; if any step fails, the current version is kept. A failed update never affects the running version: the tray offers Retry Install, and the downloaded package is kept, so it does not need to be downloaded again.*

Useful switches:

| Action | Effect |
| --- | --- |
| Skip this version | Stop being notified about this version; the choice survives a restart |
| Stop skipping | Clear the skip record so the version is offered again |
| Retry install | Reuse the downloaded package instead of downloading again |
| Install and restart | Install and restart as soon as it is ready |

*Table 4 — The four update-related actions.*

---

## 12. Troubleshooting

Check the table first — the vast majority of problems can be solved on your own.

| Symptom | What to do |
| --- | --- |
| The window is gone | Check the system tray. Closing the window only hides it, it does not quit. |
| Clicking does nothing / it spins forever | Wait a while. If it is still unresponsive, restart from the tray menu, or "restart in recovery mode". |
| It crashes on startup | Use Recovery Assistant to roll back to the last working configuration. A snapshot of the current state is saved automatically before rolling back, so a rollback can itself be rolled back. |
| A plugin installed but does nothing | Confirm the command ran against the correct profile, then restart the app. |
| It asks for an image and nothing comes out | Image generation needs an image provider configured first (API credentials or a signed-in subscription account). Until that is set up, it can only tell you that no provider is available. |
| The command is not found in the terminal | Open a new "DSH Terminal" from the tray. The desktop app does not modify your system PATH. |
| Panels on the right keep returning 4xx | Usually a plugin stuck waiting for a missing dependency service. Search `logs/` in the data directory for `pending (waiting for service:`, disable that plugin, and restart. |
| No update notification | Background checks are silent. Run Check for Updates from the tray or settings to see the result manually. |

*Table 5 — Common symptoms and what to do about them.*

### Exporting Diagnostics

If a problem needs to be reported to the maintainers, right-click the tray icon to export a diagnostic bundle. It collects recent logs; **identifiable credentials in the logs are masked**, but local paths, workspace names, and session IDs may remain — review the contents yourself before uploading it publicly.

---

## 13. Where Your Data Lives and Where to Get Help

| Content | Location |
| --- | --- |
| Data directory (sessions / settings / logs) | `~/.dsh` by default; on Windows, `%USERPROFILE%\.dsh` |
| Logs | `logs/` inside the data directory |
| Window position and size | `window-state.json` in the app data directory |
| Desktop settings (including port) | `desktop-preferences.json` in the data directory |
| Environment variable overrides | `.env` in the app data directory (strict `KEY=VALUE`, does not override real environment variables) |

*Table 6 — Where common files live.*

### More Documentation

- A shorter getting-started guide — `docs/user-guide.md`
- FAQ (platform differences, usage boundaries) — `docs/faq.md`
- Why a desktop edition — `docs/why-desktop.md`
- Architecture — `docs/architecture.md`
- Plugin development and ecosystem — `docs/plugin-development.md`, `docs/plugin-ecosystem.md`

> **One last suggestion:** treat this manual as a map, not a rulebook. In daily use there are only three things to remember — state your request clearly in the input box, glance at the confirmation dialog before anything that writes, and check the tray when the window disappears.

---

## Acknowledgements

This manual exists because of other people's work.

**DeepSeek and the DeepSeek Harness upstream team** — the product is built on unmodified upstream: the agent loop, tool calls, plugin host and web UI all come from it, and its public code and documentation are the technical basis of this manual.

**The authors of the 35 plugins** — most of them are independent community projects. Grouped by repository ownership, these are the GitHub accounts and organisations:

`Aik358` · `omdsh-dev` · `zhu1090093659` · `MichengAI` · `Wenaixi` · `weibaohui` · `tt-a1i` · `00080000` · `HsiangNianian` · `xiajiajun516` · `bowenliang123` · `Han-1413141` · `Eray114514` · `Starfie1d1272` · `shanliuling` · `duhu2000` · `unifilitence` · `pn1024` · `STARDUSTLC666` · `DreamNum / Univer` · `dsh-market` · `DeepSeek Harness Team` · `NoneadChina`

The installer also stands on open-source projects: Electron, electron-builder, pnpm, the Node.js and Python runtimes, and many authors in the upstream dependency tree. If a name is missing or wrong, please open an issue in the repository.

> **About the publisher:** This manual and the product are published by Nonead Technology. **Nonead Technology (Suzhou Nonead Robot Technology Co., Ltd.) has no affiliation, association or connection with DeepSeek or its affiliates** — the product is developed and maintained independently, does not represent DeepSeek's positions or views, and is not authorised, endorsed or approved by DeepSeek.
>
> - Legal name: Suzhou Nonead Robot Technology Co., Ltd.
> - Address: Room 9-10, 4F, Building B, Tengfei Xinsu Fang, No. 5 Xinghan Street, Suzhou Industrial Park, Jiangsu, China
> - Website: https://www.nonead.com
> - Tel: 0086-0512-67263000
> - Email: service@nonead.com

