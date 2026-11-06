# Nonead DSH Desktop User Manual

![NONEAD AI · Harness](assets/nonead-ai-harness.png)

> **User Manual · English Edition**
> From installation to everyday use — how to work with it, where to look, and what to do when something goes wrong.

| Item | Details |
| --- | --- |
| Version | 2.2.7 (DSH runtime 0.2.2-alpha.3) |
| Platforms | Windows x64 · macOS Universal · Linux x64 |
| Publisher | Tuode Technology (NONEAD) |
| Date | November 2026 |
| Audience | First-time users of this product |
| Reading order | Read the chapters in order, or jump straight to the section you need |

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

## 10. What All 33 Installed Plugins Do

This section goes through the 33 plugins **actually installed** in your current `desktop` profile, one by one. They are grouped by purpose into seven groups; each group starts with a one-line overview, then explains what each plugin does and when you would reach for it.

*Figure 7 — Seven categories by purpose (plus 1 system-maintenance plugin: Config Backup, see item 33 at the end).*

| Group | Count | Plugins |
| --- | --- | --- |
| Memory and context | 5 | auto recall, project retrieval, context insight, prompt history, prompt rewind |
| Skills and experts | 8 | skills manager / marketplace / center, engineering skills pack, expert team, GitHub workflow, architecture diagrams, PPT |
| UI and efficiency | 7 | better sidebar, task board, Git graph, inline UI, voice notifications, cost meter, archive manager |
| Collaboration and development | 8 | subagent delegation, Claude Code / Codex subagents, code review, watch agent, plugin discovery, marketplace, MCP |
| Robot control | 2 | UR real-robot control, UR offline simulation (built in-house by NONEAD) |
| Documents and media | 2 | Remotion video workbench, Univer document preview |
| System maintenance | 1 | config backup |

They are not isolated. In practice they form a chain from "remember the context" to "deliver the result":

```mermaid
flowchart LR
  A["① Remember<br/>memory · context"] --> B["② Pick skills<br/>skills · expert team"] --> C["③ Do the work<br/>subagents · robots"] --> D["④ Deliver<br/>docs · video · images"] --> E["⑤ Review<br/>code review · cost"]
```

*Figure 8 — The typical collaboration chain. You do not wire it up manually: plugins connect to each other through DSH service injection.*

> **Three operations worth memorizing:** install with `dsh plugin add <plugin-name>`, uninstall with `remove`, upgrade with `update`. Restart the app after any change. Commands apply to the active profile by default; add `--profile <name>` to target another one.

### Group 1 · Memory and Context (5)

This group solves "it cannot remember what we discussed last time".

#### 1. Auto Memory `@a9i5k4/dsh-auto-memory` · 3.3.17

Proactive associative memory: relevant memories are recalled automatically before the model speaks, they are organized into three layers, and repeated procedures are crystallized into skills.

**How to use it**: no extra operation — it decides what to recall on its own. To have it tidy old memories, say "organize the recent experience".

#### 2. Project Memory `@yolk_vat-y/dsh-project-memory` · 0.6.10

Indexes documents (PDF / Markdown / text) and code symbols into a per-workspace searchable library, with source citations on recall.

**How to use it**: after opening a project, let it index once. Afterwards ask "how is XX implemented in this project?" and it answers with file references.

#### 3. Context Insight `dsh-context` · 0.82.0

Shows what the current context is made of and how much it occupies, so you can trim it and keep conversations from slowing down.

**How to use it**: when a conversation gets slow or the context-too-long warning appears, open its panel, look at the breakdown, and cut history you no longer need.

#### 4. Prompt History `dsh-nonead-prompt-recall` · 0.8.7

With an empty input box, press `↑` to recall the previous entry; press again to go further back, and `↓` to come forward. History is stored per session.

**How to use it**: to reuse that long prompt you just wrote, press `↑` in an empty input box instead of retyping it.

#### 5. Prompt Rewind `dsh-nonead-prompt-rewind` · 0.5.3

Rolls the conversation back to an earlier turn in the window, and can restore workspace files along with it.

**How to use it**: when you went the wrong direction and want to "go back three steps and redo it", this is less work than starting a new session.

### Group 2 · Skills and Experts (8)

This group solves "when a specific task comes up, how do I make it follow a professional procedure?"

#### 6. Skills Manager `@michengai/dsh-skills-manager` · 1.2.33

Loads and safely manages the machine's Agent Skills in one place, so skills from multiple sources do not overwrite each other.

**How to use it**: after installing a new skill, confirm here that it loaded correctly and that its source is clear, then decide which ones to enable.

#### 7. Skills Marketplace `@weibaohui/skills-management` · 0.9.3

One page for managing the skills of every coding assistant on the machine (Claude, Codex, ZCode and a dozen others), with one-click adoption into DSH; ships a 6,600+ skill marketplace and can sort by injection cost.

**How to use it**: when you need a ready-made skill for some capability, search here first. Before installing, check its token cost — do not install too many at once.

#### 8. Skill Center `@linxin666/dsh-client-ui-skill-explorer` · 0.4.15

Browses loaded skills by source (built-in / project / user / custom / runtime), and lets you enable, disable, create, and delete them.

**How to use it**: when you suspect a skill is not taking effect, check here first which layer it belongs to and whether it has been disabled.

#### 9. Engineering Skills Pack `@wenaixi/dsh-superpower` · 8.0.0

Bundles 15 obra/superpowers engineering skills (requirements clarification, TDD, systematic debugging, code review, and more), described in both Chinese and English, switchable one by one.

**How to use it**: for development tasks, let it drive this workflow first. Individual skills you do not need can be turned off to reduce noise.

#### 10. Expert Team `@michengai/dsh-agency-agents` · 1.2.26

331 summonable specialist agents across 22 domains — summon a single expert or assemble a team.

**How to use it**: for questions that need a professional perspective, just say "let the XX expert look at this". Complex tasks can be split across a team in parallel.

#### 11. GitHub Workflow Skills `dsh-github-skills` · 0.2.1

Ports OpenAI Codex's GitHub workflow semantics: read PRs, address review comments, investigate CI, publish, and so on.

**How to use it**: inside a repository, say "show me the review comments on this PR" or "why did CI fail" and it follows the corresponding workflow.

#### 12. Architecture Diagrams `@tt-a1i/archify-dsh` · 1.0.0

Turns requirements or code structure into interactive architecture, flow, and sequence diagrams as standalone HTML, with dark mode and export.

**How to use it**: say "diagram the architecture of this system". It reads the code before drawing rather than inventing a picture.

#### 13. PPT Master `dsh-ppt-master` · 6.1.0

AI-driven presentation workflow: generate editable PPTX, page snapshots, and fill native templates.

**How to use it**: give it a topic and key points, or have it work from an existing document. To change the layout, say "switch to a native template".

### Group 3 · UI and Efficiency (7)

This group improves "the interface you look at every day" and "what it costs".

#### 14. Better Sidebar `dsh-better-sidebar` · 0.30.1

Puts the file tree, editor, diff view, tasks, and side chat into a single column, with each session kept separate.

**How to use it**: when editing code, stop switching windows — view files, read diffs, and open a side chat directly on the right.

#### 15. Task Board `@linxin666/dsh-client-ui-task-board` · 0.4.15

A Host-authoritative task board: cards really execute, with cron scheduling and cross-platform sleep protection.

**How to use it**: break the work into cards on the board and let it run them in order or on a schedule.

#### 16. Git Graph `@linxin666/dsh-client-ui-git-graph` · 0.4.14

A branch selector for empty sessions plus a Git relationship graph, backed by real Host-side git operations and safety checks.

**How to use it**: before starting a new session, check the branch relationships on the graph so you do not act on the wrong branch.

#### 17. Inline Interactive UI `@changfenhuang/dsh-genui` · 0.15.0

Renders interactive components directly in replies: layouts, charts, function plots, forms, quizzes, and more.

**How to use it**: when you want a chart or a comparison table, just say "show me that as a table / chart" and it renders an operable panel.

#### 18. Voice Notifications `dsh-notify-say` · 0.5.3

Desktop notifications are actually spoken aloud: the built-in Windows TTS works out of the box, and VOICEVOX voices are optional.

**How to use it**: for long tasks, go do something else — it speaks up when the task finishes. The voice can be changed in settings.

#### 19. Cost Meter `dsh-cost-meter` · 1.9.58

Tracks session and daily cost, with built-in pricing for 170+ models matched automatically, plus quota queries for 16 Coding Plans.

**How to use it**: check today's spend before starting a long task, and compare unit prices when switching models — do not use an expensive model for cheap work.

#### 20. Archive Manager `@michengai/dsh-archive-manager` · 1.2.8

Archive, restore, favorite, and permanently delete sessions, and diagnose corrupted session logs.

**How to use it**: archive old sessions when the list gets long, and diagnose the log first when a session will not open.

### Group 4 · Collaboration and Development (8)

This group turns "one assistant" into "a team".

#### 21. Subagent Delegation `@deepseek-ai/dsh-tool-subagent` · 0.2.2-rc.1

A model-facing subagent delegation tool: hand an independent subtask to another agent without consuming the current conversation's context.

**How to use it**: when a task splits into independent parts, have it dispatch them in parallel — the main conversation only collects conclusions.

#### 22. Claude Code Subagent `@deepseek-ai/dsh-subagent-claude-code` · 0.2.2-rc.1

A one-shot Claude Code subagent built on the official Agent SDK: hand it the task, run it to completion, collect the result.

**How to use it**: when you need Claude Code's particular strengths (large-scale code changes, running tests), ask for it by name.

#### 23. Codex Subagent `@deepseek-ai/dsh-subagent-codex` · 0.2.2-rc.1

A one-shot Codex subagent built on the official app-server protocol.

**How to use it**: when you want a piece of implementation done independently by Codex. It coexists with the Claude Code subagent.

#### 24. Code Review `@michengai/dsh-code-review` · 1.0.8

Codex-style code review: an independent native subagent, selectable review scope, and reports in Chinese and English.

**How to use it**: before committing, ask "review my changes". It inspects the diff, related code, and uncommitted files as separate scopes.

#### 25. Repository Watch Agent `dsh-superagent` · 0.1.0

A proactive agent for a single GitHub repository: watches GitHub (optionally Feishu) and evaluates requests against rules.

**How to use it**: enable it when you want it watching issues / PRs for you. First confirm which repository it targets and what its trigger rules are.

#### 26. Plugin Discovery `dsh-find-plugins` · 0.3.0

Finds plugins across five community catalogs plus live GitHub / npm search, ranked by relevance × trust × freshness × popularity.

**How to use it**: when you want to add a capability, first ask "is there a plugin for this" — it is more accurate than browsing the marketplace.

#### 27. Plugin Marketplace `dshmarket` · 1.73.12

A visual plugin marketplace inside the UI: browse, search, one-click install.

**How to use it**: open the marketplace from the settings page, search, and click install. Restart before it takes effect.

#### 28. MCP Connector `dsh-mcp-connector` · 0.2.94

Connects to an MCP marketplace of enterprise, financial, legal, patent, and research data sources, and manages authorization, search, and calls.

**How to use it**: when you need external data, find a connector here and authorize it first. Before calling, check exactly what permissions it asks for.

### Group 5 · Robot Control (2, built in-house by NONEAD)

This group lets DSH drive Universal Robots arms in natural language.

#### 29. UR Real-Robot Control `dsh-nonead-universal-robots` · 0.8.6

Controls UR arms in natural language: read state, move joints, move in straight lines, force control, I/O and registers, conveyor tracking, and more — sharing the logic of the in-house nUR MCP Server.

**How to use it**: say "connect to 192.168.x.x" first, then issue motions. Motion commands are gated by approval by default and must be confirmed one by one.

#### 30. UR Offline Simulation `dsh-nonead-ursim` · 0.3.14

The offline simulation edition of the same logic: drive a virtual UR arm to validate trajectories without a real robot.

**How to use it**: get motions working and collision-free in simulation before going to the real robot. Simulation is kinematics-only — force control and I/O have no semantics there.

### Group 6 · Documents and Media (2)

This group turns results into something you can hand over directly.

#### 31. Remotion Video Workbench `dsh-remotion` · 0.10.5

The official Remotion skill plus project search, templates, asset ordering, Studio preview, and MP4 export.

**How to use it**: enable it when making a video or title sequence. Start from a template and modify it — faster than writing components from scratch.

#### 32. Univer Document Preview `dsh-univer-office` · 0.4.0

DSH integration with Univer: inline document preview, floating Worktree windows, and review actions at the end of a session.

**How to use it**: when it produces a spreadsheet / document / deck, the result previews right in the panel instead of requiring a download.

### Group 7 · System Maintenance (1)

#### 33. Config Backup `dsh-config-manager` · 0.4.2

Backs up, restores, exports, imports, migrates, and syncs the entire DSH configuration: settings, plugins, MCP, skills, agent presets, and more.

**How to use it**: export once before a big configuration change, and use import when moving machines — much faster than reconfiguring item by item.

> **Do not just enable everything.** The more plugins you have, the higher the context and startup cost. The Skills Marketplace mentioned earlier shows each skill's injection cost — estimate before installing, and disable what you do not need for now.

---

## 11. Updates

The app checks for new versions quietly in the background without bothering you. When a new version is found, it only notifies through the tray; it never pops up on its own.

```mermaid
flowchart LR
  A["Check for updates"] --> B["New version found<br/>tray notification"] --> C["Download"] --> D["Install"] --> E["Restart and done"]
```

*Figure 6 — The five stages of an update; if any step fails, the current version is kept. A failed update never affects the running version: the tray offers Retry Install, and the downloaded package is kept, so it does not need to be downloaded again.*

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

- FAQ (platform differences, usage boundaries) — `docs/faq.md`
- Why a desktop edition — `docs/why-desktop.md`
- Architecture — `docs/architecture.md`
- Plugin development and ecosystem — `docs/plugin-development.md`, `docs/plugin-ecosystem.md`

> **One last suggestion:** treat this manual as a map, not a rulebook. In daily use there are only three things to remember — state your request clearly in the input box, glance at the confirmation dialog before anything that writes, and check the tray when the window disappears.

