<div align="center">

<a href="https://git-atlas-project.vercel.app">
  <img src=".github/readme/hero.svg" width="100%" alt="GitAtlas — a field guide to Git and GitHub. 381 commands, 26 sections, 80 worked examples, 17 playbooks." />
</a>

<br/><br/>

<a href="https://git-atlas-project.vercel.app"><b>Open the Atlas&nbsp;↗</b></a>
&nbsp;&nbsp;·&nbsp;&nbsp;
<a href="#the-cli"><b>Use it from your terminal</b></a>
&nbsp;&nbsp;·&nbsp;&nbsp;
<a href="https://git-atlas-project.vercel.app/#wizard"><b>I just broke something</b></a>
&nbsp;&nbsp;·&nbsp;&nbsp;
<a href="https://github.com/arman080325/GitAtlas-Project/issues/new"><b>Request a command</b></a>

<br/><br/>

[![Live](https://img.shields.io/badge/live-git--atlas--project.vercel.app-2f81f7?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0d1117)](https://git-atlas-project.vercel.app)
[![Stars](https://img.shields.io/github/stars/arman080325/GitAtlas-Project?style=for-the-badge&logo=github&logoColor=white&label=stars&color=a371f7&labelColor=0d1117)](https://github.com/arman080325/GitAtlas-Project/stargazers)
[![License](https://img.shields.io/badge/license-MIT-3fb950?style=for-the-badge&labelColor=0d1117)](#license)
<br/>
[![Dependencies](https://img.shields.io/badge/runtime_deps-0-d29922?style=for-the-badge&labelColor=0d1117)](#how-it-is-built)
[![Build step](https://img.shields.io/badge/build_step-none-39c5cf?style=for-the-badge&labelColor=0d1117)](#quick-start)
[![Cookies](https://img.shields.io/badge/cookies-0-f85149?style=for-the-badge&labelColor=0d1117)](#privacy-first-analytics)

</div>

<br/>

> [!TIP]
> **`git: 'help-me-i-am-mid-rebase' is not a git command.`**
> GitAtlas is the next best thing. Every command comes with what it does in plain English, the moment you would reach for it, and a copy button. If a command can destroy work, the page says so before you run it.

<br/>

<details open>
<summary><b>&nbsp;<code>git log --oneline --graph</code> &nbsp;·&nbsp; table of contents</b></summary>
<br/>

<pre>
<b>*</b>   <a href="#why-gitatlas-exists">e3b0c44</a> <b>(HEAD → main)</b> why GitAtlas exists
<b>*</b>   <a href="#the-atlas-transit-map">9f86d08</a> map: 26 sections drawn as 10 transit lines
<b>|\</b>
<b>|</b> <b>*</b> <a href="#feature-tour">2c26b46</a> feat: wizard, visualizer, secret shield, studio, toolkit
<b>|</b> <b>*</b> <a href="#the-cli">fcde2b2</a> feat(cli): the atlas inside your terminal
<b>|/</b>
<b>*</b>   <a href="#quick-start">4e07408</a> chore: running locally in ten seconds
<b>*</b>   <a href="#how-it-is-built">d4735e3</a> arch: no framework, no bundler, no build step
<b>*</b>   <a href="#privacy-first-analytics">6b86b27</a> privacy: counters, not surveillance
<b>*</b>   <a href="#contributing">ef2d127</a> docs: add a command or a playbook
<b>*</b>   <a href="#design-language">e7f6c01</a> style: Primer palette, Manrope and IBM Plex
<b>*</b>   <a href="#deploy-your-own">7902699</a> ci: deploy your own copy
<b>*</b>   <a href="#license">2fca346</a> <b>(tag: v1.0.0)</b> license: MIT
</pre>

</details>

<img src=".github/readme/divider.svg" width="100%" alt="" />

## Why GitAtlas exists

Every developer has typed **"how do I undo a git commit"** into a search engine more times than they would admit. Usually mid-merge, often mid-rebase, sometimes at 2 AM with a hotfix waiting.

Most cheat sheets list the syntax and stop there. GitAtlas also tells you why you would run a command and when it is safe to.

<table>
<tr>
<th align="left" width="30%">The moment</th>
<th align="left" width="32%">Without GitAtlas</th>
<th align="left" width="38%">With GitAtlas</th>
</tr>
<tr>
<td><i>"I committed to the wrong branch."</i></td>
<td>Four tabs, two answers from 2013, and one of them says <code>--force</code>.</td>
<td>The <b>Recovery Wizard</b> asks two questions and opens the <code>wrong-branch</code> playbook. Every risky step has a read-only check to run first.</td>
</tr>
<tr>
<td><i><code>fatal: refusing to merge unrelated histories</code></i></td>
<td>Paste the error into a search engine and hope.</td>
<td>Paste it into the <b>Error Fix Assistant</b>. You get the cause, what to check, the fix, and a link to the right section.</td>
</tr>
<tr>
<td><i>"Did I just commit my <code>.env</code>?"</i></td>
<td>Panic.</td>
<td>The <b>Secret Shield</b> scans the file in your browser, then shows the right cleanup for unpushed, pushed or still-tracked secrets.</td>
</tr>
<tr>
<td><i>"Merge or rebase?"</i></td>
<td>A long thread in team chat.</td>
<td>Play both in the <b>Branch Visualizer</b> and watch what happens to the commit graph.</td>
</tr>
</table>

**Who it is for.** People in their first week with Git who need to see how a whole session fits together. People halfway through a rebase who need the right flag quickly. Reviewers who keep pasting the same three commands into pull request comments.

<img src=".github/readme/divider.svg" width="100%" alt="" />

## The Atlas Transit Map

<div align="center">
  <img src=".github/readme/transit-map.svg" width="100%" alt="The Atlas Transit Map: the 26 GitAtlas sections drawn as ten colour-coded transit lines branching off and merging back into a main trunk." />
</div>

<br/>

The whole atlas fits on one map. The trunk is `main`, running from `git init` to `git push`. Each coloured line branches off and merges back, the way a feature branch does, and each station is a section of the site. The filter pills above the command list use the same groups.

<details>
<summary><b>Every line and station, with links into the live site</b></summary>
<br/>

| Line | Stations | Commands |
|---|---|:-:|
| ![](https://img.shields.io/badge/-%20-a371f7?style=flat-square) **Setup & Config** | [Setup & identity](https://git-atlas-project.vercel.app/#setup) · [Aliases & shortcuts](https://git-atlas-project.vercel.app/#aliases) | 30 |
| ![](https://img.shields.io/badge/-%20-3fb950?style=flat-square) **Everyday Git** | [Starting a repository](https://git-atlas-project.vercel.app/#start) · [Staging](https://git-atlas-project.vercel.app/#staging) · [Committing](https://git-atlas-project.vercel.app/#commit) · [Ignoring & attributes](https://git-atlas-project.vercel.app/#ignore) | 52 |
| ![](https://img.shields.io/badge/-%20-39c5cf?style=flat-square) **History & Search** | [Reading history](https://git-atlas-project.vercel.app/#history) · [Inspecting & searching](https://git-atlas-project.vercel.app/#inspect) | 44 |
| ![](https://img.shields.io/badge/-%20-2f81f7?style=flat-square) **Branches & Merging** | [Branching](https://git-atlas-project.vercel.app/#branch) · [Merging & conflicts](https://git-atlas-project.vercel.app/#merge) · [Rebasing](https://git-atlas-project.vercel.app/#rebase) | 50 |
| ![](https://img.shields.io/badge/-%20-d29922?style=flat-square) **Remote & Sync** | [Remotes](https://git-atlas-project.vercel.app/#remotes) · [Push, pull & fetch](https://git-atlas-project.vercel.app/#sync) · [Forks & contributing](https://git-atlas-project.vercel.app/#fork) | 37 |
| ![](https://img.shields.io/badge/-%20-f85149?style=flat-square) **Undo & Fixes** | [Stashing](https://git-atlas-project.vercel.app/#stash) · [Undoing things](https://git-atlas-project.vercel.app/#undo) · [Cherry-pick & patches](https://git-atlas-project.vercel.app/#cherry) · [Common errors, fixed](https://git-atlas-project.vercel.app/#common-fixes) | 60 |
| ![](https://img.shields.io/badge/-%20-f0883e?style=flat-square) **Releases** | [Tags & releases](https://git-atlas-project.vercel.app/#tags) | 17 |
| ![](https://img.shields.io/badge/-%20-db61a2?style=flat-square) **Advanced Git** | [Worktrees, submodules & LFS](https://git-atlas-project.vercel.app/#advanced) | 15 |
| ![](https://img.shields.io/badge/-%20-79c0ff?style=flat-square) **Automation & Secrets** | [Hooks & automation](https://git-atlas-project.vercel.app/#hooks) · [Performance & maintenance](https://git-atlas-project.vercel.app/#maintenance) · [Security & secrets](https://git-atlas-project.vercel.app/#secrets) | 33 |
| ![](https://img.shields.io/badge/-%20-c9d1d9?style=flat-square) **GitHub CLI & PRs** | [GitHub CLI](https://git-atlas-project.vercel.app/#ghcli) · [GitHub Actions](https://git-atlas-project.vercel.app/#actions) · [Team workflows](https://git-atlas-project.vercel.app/#workflows) | 43 |
| | **26 stations** | **381** |

</details>

<img src=".github/readme/divider.svg" width="100%" alt="" />

## Feature tour

<table>
<tr>
<td width="50%" valign="top">

### Command Atlas
- **381 commands** in **26 sections**, with **80 worked examples** you can copy as a block
- Each command has a plain-English **description** and a real **use case**
- Instant search across the command, description, use case, example and section, with highlighted matches
- **Topic pills** filter to one area at a time, so the page never becomes an endless scroll
- A **branched section menu** stays pinned beside the content and tracks where you are
- Concepts and error messages show as headings, so nothing that isn't runnable gets a copy button

</td>
<td width="50%" valign="top">

### Risk badges that tag themselves
- Commands that can lose data are flagged **Destroys work**
- Commands that rewrite history are flagged **Rewrites history**
- One function, `riskOf()`, decides both. Nobody tags commands by hand, so new entries can't be missed
- The warning dot pulses so you notice it

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Recovery Wizard and 17 playbooks
- Answer **two questions** and the wizard opens the right playbook
- **11 rescue** and **6 everyday** playbooks, each as ordered steps
- Every risky step comes with a **read-only check** to run first
- Destructive steps say what you **can't recover** afterwards
- **Copy all commands** exports the playbook as a commented script
- Every playbook has its own link, `#play-<id>`

</td>
<td width="50%" valign="top">

### Error Fix Assistant
- Paste the error Git printed. It recognises **11 common failure patterns**: rejected pushes, unrelated histories, detached HEAD, `publickey` auth, missing upstream, merge conflicts, unknown author identity and more
- Each match explains the **cause**, lists **checks** to run, gives the **steps** and a copyable **command**, and links to the matching section

</td>
</tr>
</table>

<details>
<summary><b>All 17 playbooks, each with a direct link</b></summary>
<br/>

| 🛟 Rescue | 🧭 Everyday workflow |
|---|---|
| [Recover a lost commit or deleted branch](https://git-atlas-project.vercel.app/#play-lost-commit) | [Start a feature and open a pull request](https://git-atlas-project.vercel.app/#play-feature-pr) |
| [Undo a `reset --hard`](https://git-atlas-project.vercel.app/#play-hard-reset-oops) | [Update a fork from the original project](https://git-atlas-project.vercel.app/#play-update-fork) |
| [Uncommitted changes disappeared](https://git-atlas-project.vercel.app/#play-lost-uncommitted) | [Resolve a merge conflict](https://git-atlas-project.vercel.app/#play-resolve-conflict) |
| [Committed to the wrong branch](https://git-atlas-project.vercel.app/#play-wrong-branch) | [Move unfinished work to another branch](https://git-atlas-project.vercel.app/#play-move-work) |
| [Fix a bad commit message](https://git-atlas-project.vercel.app/#play-wrong-message) | [Cut and publish a release](https://git-atlas-project.vercel.app/#play-release-tag) |
| [Undo a merge that broke things](https://git-atlas-project.vercel.app/#play-bad-merge) | [Tidy a messy branch before review](https://git-atlas-project.vercel.app/#play-tidy-history) |
| [Get out of a stuck merge, rebase or cherry-pick](https://git-atlas-project.vercel.app/#play-conflict-abort) | |
| [Push rejected: the remote has work you don't](https://git-atlas-project.vercel.app/#play-push-rejected) | |
| [You are in detached HEAD state](https://git-atlas-project.vercel.app/#play-detached-head) | |
| [You pushed a secret](https://git-atlas-project.vercel.app/#play-pushed-secret) | |
| [A huge file is making the repository slow](https://git-atlas-project.vercel.app/#play-big-file) | |

</details>

<br/>

### Branch Visualizer: watch a command before you run it

<div align="center">
  <img src=".github/readme/merge-vs-rebase.svg" width="100%" alt="Merge versus rebase, animated side by side on the same starting graph." />
</div>

<br/>

An interactive **SVG commit-graph engine** with commit nodes, parent links, branch labels and a glowing `HEAD`. It walks through six guided scenarios step by step: **3-way merge**, **rebase**, **squash merge**, **cherry-pick**, **detached HEAD and reflog rescue**, and **`reset --soft / --mixed / --hard`**. It has autoplay, step dots and a copy button for each command. There is also a **sandbox**, where you can commit, branch, check out and reset on a live canvas.

<br/>

### Secret Shield: catch the key before it reaches a commit

<div align="center">
  <img src=".github/readme/secret-shield.svg" width="100%" alt="The Secret Shield scanning a .env file and flagging an AWS key, a database URL and a Stripe secret." />
</div>

<br/>

<table>
<tr>
<td width="50%" valign="top">

- **10 detector families**: AWS key ID and secret, GitHub tokens, Stripe, OpenAI and Anthropic, Google and Gemini, private SSH and RSA keys, database connection strings, Slack webhooks, and high-entropy `.env` values
- **The scan runs entirely in your browser.** Pasted code never leaves the page

</td>
<td width="50%" valign="top">

- **Purge playbooks** for unpushed commits, history-wide scrubs with `git-filter-repo`, and untracking a file you still need locally
- A **pre-commit hook generator** for plain `.git/hooks` or Husky
- A **7-step incident checklist** that saves your progress in `localStorage`

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

### Interactive Studio
- **`git log` builder**: graph, compact, stat, patch, author, date-range and path filters, with an explanation of each flag
- **Undo decision matrix**: tell it where the change is (working tree, staged, committed or pushed) and it picks `restore`, `reset` or `revert` and rates the risk
- **`.gitignore` and `.gitattributes` maker**: tick boxes for operating systems, editors, Node, Python, Rust, Go and secrets, then download the file
- **Commit and PR composer**: Conventional Commit messages, breaking-change `!` markers, and `gh pr create` commands

</td>
<td width="50%" valign="top">

### My Toolkit
- ⭐ **Star** the commands you use most and keep them on a shelf
- 📦 **Snippet vault** for team scripts and aliases, with JSON export and import
- 🕒 **Copy history** of this session, re-copied with one tap
- ⚙️ **`.gitconfig` exporter** for shortcuts like `git lg`, `git uncommit`, `git discard` and `git standup`
- All of it is stored in `localStorage`, with no account

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Motion with a purpose
- The wordmark rises one letter at a time, a slow wave crosses it, then a caret blinks
- A looping terminal demo runs **branch → commit → push → PR → squash merge → tag**, and the commit graph draws one step behind it
- **17 hand-built SVG scenes** act out what each section's commands do
- Animations pause when off screen, and everything stops at its final frame under `prefers-reduced-motion`

</td>
<td width="50%" valign="top">

### Care in the details
- **Theme**: follows your system by default. The button cycles System → Light → Dark, and the theme is set before the first paint so the page never flashes the wrong one
- **Accessibility**: skip link, visible focus, an `aria-live` copy announcement, and decorative SVG hidden from screen readers
- **Performance**: the active section comes from `IntersectionObserver`, the progress bar only animates `transform`, and smooth scrolling cancels the moment you scroll yourself
- **SEO and GEO**: JSON-LD, a sitemap, and an [`llms.txt`](llms.txt) so AI assistants can cite the site correctly

</td>
</tr>
</table>

<img src=".github/readme/divider.svg" width="100%" alt="" />

## The CLI

<div align="center">
  <img src=".github/readme/terminal.svg" width="100%" alt="Animated terminal: gitatlas reflog searches the atlas, gitatlas --flow detached-head walks a playbook, gitatlas --scan .env flags two leaked secrets." />
</div>

<br/>

The CLI reads the same `data.js` and `flows.js` as the website. It has no dependencies, works offline, and the scan never leaves your machine.

```bash
npm install -g github:arman080325/GitAtlas-Project
```

> [!IMPORTANT]
> Install from this repository, as shown above. The npm package called `gitatlas` is an **unrelated project by another author**, so `npx gitatlas` will not run this CLI.

| Command | What it does |
|---|---|
| `gitatlas <query>` | Searches all 381 commands. Shows the description, when to use it, the section, the risk level and the example |
| `gitatlas --flow <name>` &nbsp;(`-w`) | Walks a playbook step by step, including the pre-flight checks. Part of the id or title is enough (`--flow secret`, `--flow detached`). A name that matches nothing lists all 17 |
| `gitatlas --scan <file>` &nbsp;(`-s`) | Scans a file such as `.env` for leaked credentials, locally |
| `gitatlas --help` &nbsp;(`-h`) | Shows every option |

Make it a Git subcommand:

```bash
git config --global alias.atlas '!gitatlas'
```

```bash
git atlas stash pop
```

You can also skip installing and run it from a clone with `node bin/gitatlas.js <query>`.

<img src=".github/readme/divider.svg" width="100%" alt="" />

## Quick start

There is nothing to build, install or configure:

```bash
git clone https://github.com/arman080325/GitAtlas-Project.git
```

```bash
cd GitAtlas-Project
```

```bash
python3 server.py
```

Then open **http://localhost:3000**. `server.py` is a small static server that sends no-cache headers, so every reload shows your latest edit. Opening `index.html` directly also works, and so does any other static server (`python3 -m http.server 5173`). The clipboard API works best on `localhost`.

To run the `/api` analytics endpoints locally as well:

```bash
npx vercel dev
```

> [!NOTE]
> A plain static server has no `/api`, so the live "commands copied" counter stays hidden. That is expected: the site never depends on analytics.

<img src=".github/readme/divider.svg" width="100%" alt="" />

## How it is built

```mermaid
flowchart LR
    subgraph B["Browser: plain files, no build step"]
        D["data.js<br/>26 sections · 381 commands"] --> A["app.js<br/>search · copy · risk · rail · fix assistant"]
        F["flows.js<br/>17 playbooks · wizard tree"] --> A
        V["visualizer.js<br/>SVG commit-graph engine"]
        S["security.js<br/>Secret Shield"]
        T["tools.js<br/>Interactive Studio"]
        K["toolkit.js<br/>stars · vault · history"]
        A --> AN["analytics.js<br/>cookie-free events"]
    end
    AN -- "same-origin POST" --> TR["/api/track"]
    TR --> R[("Upstash Redis")]
    R --> ST["/api/stats"]
    ST -- "live hero counter" --> A
    D --> CLI["bin/gitatlas.js<br/>terminal CLI"]
    F --> CLI
```

```text
GitAtlas-Project/
├── index.html            page shell, metadata and JSON-LD, every section
├── styles.css            Primer palette in light and dark, motion, responsive rules
├── data.js               the atlas: 26 sections, 381 commands, 80 examples
├── flows.js              17 playbooks and the wizard decision tree
├── app.js                rendering, search, copy, risk badges, menu, hero demo, fix assistant
├── visualizer.js         commit-graph engine: 6 guided scenarios and a sandbox
├── security.js           Secret Shield: detectors, purge playbooks, hook generator, checklist
├── tools.js              Interactive Studio: log builder, undo matrix, ignore maker, composer
├── toolkit.js            My Toolkit: stars, snippet vault, copy history, .gitconfig export
├── analytics.js          anonymous, cookie-free event client
├── bin/gitatlas.js       the terminal CLI (reads data.js and flows.js directly)
├── api/
│   ├── track.js          POST: turns events into Redis counters (allowlisted, rate-limited)
│   ├── stats.js          GET: public totals for the live hero counter
│   └── _lib/             redis.js (fetch-based client) · commands.js (generated)
├── tools/
│   └── build-allowlist.js   regenerates api/_lib/commands.js from data.js and flows.js
├── server.py             no-cache dev server on :3000
├── vercel.json           clean URLs and security headers
├── llms.txt · sitemap.xml · robots.txt · site.webmanifest · og.png
└── .github/readme/       the animated SVGs in this README
```

There is no framework, bundler or runtime dependency. `package.json` exists only so the CLI can be installed. The API talks to Upstash with plain `fetch`.

<img src=".github/readme/divider.svg" width="100%" alt="" />

## Privacy-first analytics

The analytics count events and nothing else. Developers run ad blockers and care about tracking, so the design follows that.

- **No cookies, no accounts, no IP storage.** The only identifier is a random string in `sessionStorage`, gone when the tab closes.
- **Do Not Track and Global Privacy Control are respected.** Those visitors send nothing.
- You can **opt out permanently** from the footer link, or by running `GitAtlasAnalytics.optOut()` in the console.
- Requests go to the same origin, so ad blockers don't break the counters. If a request fails, it fails silently and the page is unaffected.
- **Abuse-resistant.** `/api/track` rejects any command that isn't in the generated allowlist. Search terms are reduced to `[a-z0-9 ._:/-]` and cut to 40 characters. Each hashed IP gets 120 requests a minute, each request carries at most 25 events, and each tab sends at most 300.

The most useful counter is **`search_no_results`**. Each entry is a command someone looked for and GitAtlas doesn't have yet, which makes it a to-do list written by the people using the site.

<details>
<summary><b>Setup, environment variables and the full event list</b></summary>
<br/>

1. In Vercel, add the **Upstash** integration from the Marketplace and create a Redis database. Connect it with **all three environments** ticked and the prefix left **empty**.
2. Add `TRACK_SALT`, set to any random string. It salts the hash used for rate limiting.
3. Optional: paste a PostHog key into `window.GITATLAS_ANALYTICS.posthogKey` in `index.html`. Vercel Web Analytics stays inactive until you enable it in the dashboard.
4. Redeploy. Functions only see environment variables from the deploy after you add them.

| Variable | Required | Purpose |
|---|:-:|---|
| `KV_REST_API_URL` *or* `UPSTASH_REDIS_REST_URL` | ✅ | Redis REST endpoint (`api/_lib/redis.js` reads either name) |
| `KV_REST_API_TOKEN` *or* `UPSTASH_REDIS_REST_TOKEN` | ✅ | Write token |
| `TRACK_SALT` | recommended | Salts the IP hash used for rate limiting |

| Event | Why it is recorded |
|---|---|
| `command_copied` | The main metric: which command was copied, its section and risk level, and whether it came from a search |
| `search_no_results` | Commands people expected to find and didn't |
| `search_performed` | The words people actually search with. A search for "delete branch" that only matches "remove" shows a wording problem |
| `section_viewed` | Which of the 26 sections people open, counted once per visit |
| `example_opened` / `example_copied` | Whether the worked examples get used |
| `playbook_opened` / `playbook_copied` | Which recovery paths people need, and which ones they trust enough to run |
| `wizard_answer` | How far people get through the wizard. Only a count is sent, never the answer text |
| `theme_changed` | How many people change the system theme |

```bash
curl "https://git-atlas-project.vercel.app/api/stats"
```

```bash
curl "https://git-atlas-project.vercel.app/api/stats?detail=1"
```

The first command returns totals. The second adds the top commands and the searches that found nothing.

</details>

<img src=".github/readme/divider.svg" width="100%" alt="" />

## Contributing

Found a command that's missing, wrong, or badly explained? Pull requests are welcome.

1. Fork the repo and add or edit an entry in `data.js`. Keep the description plain and the use case specific.
2. Run `node tools/build-allowlist.js`. This is required whenever `data.js` or `flows.js` changes, or the API will ignore the new entries.
3. Open the page and check that your entry renders, can be found by search, and copies correctly.
4. Open a PR with a short note on what changed and why.

<details>
<summary><b>Command format (<code>data.js</code>)</b></summary>

```js
{
  id: "stash",                    // becomes the URL anchor (#stash)
  label: "Stashing",              // heading and menu label
  tag: "rescue",                  // the transit line / topic pill it belongs to
  blurb: "One line under the heading.",
  commands: [
    {
      c: 'git stash',                        // the command (copied on click)
      d: 'What it does, in plain English.',  // description
      e: 'When you would reach for it.',     // use case
      x: 'optional\nmulti-line\nexample'     // optional, shown under "Example"
    }
  ]
}
```

Copy buttons, risk badges, search indexing and the section animation all work automatically. `riskOf()` decides the badge, and a new section without an entry in `SCENE_FOR` gets a default animation.

</details>

<details>
<summary><b>Playbook format (<code>flows.js</code>)</b></summary>

```js
{
  id: "lost-commit",              // also the deep link: #play-lost-commit
  kind: "rescue",                 // "rescue" or "workflow"
  title: "Recover a lost commit or deleted branch",
  goal: "One line on what this achieves.",
  when: "When someone should reach for it.",
  steps: [
    {
      do: "What this step achieves, in plain English.",
      cmd: "git reflog",
      check: { cmd: "git status", why: "Why to run this first." },  // optional
      warn: "What this cannot be undone from."                      // optional
    }
  ],
  after: "What to do once the playbook is finished.",
  related: ["undo", "branch"]     // section ids from data.js
}
```

To make a playbook reachable from the wizard, add a leaf to the `WIZARD` tree in the same file: `{ label: "I ran reset --hard", play: "hard-reset-oops" }`. A leaf can use `jump: "fix-assistant"` instead, to send people to a section rather than a playbook.

</details>

<img src=".github/readme/divider.svg" width="100%" alt="" />

## Design language

The colours follow GitHub's **Primer** palette, so the site feels familiar to anyone who lives on GitHub. The animated SVGs in this README use the same colours and fonts as the site, with the fonts embedded in each file.

| Role | Dark | Light |
|---|---|---|
| Background | ![](https://img.shields.io/badge/-%230d1117-0d1117?style=flat-square) | ![](https://img.shields.io/badge/-%23ffffff-ffffff?style=flat-square) |
| Surface | ![](https://img.shields.io/badge/-%23161b22-161b22?style=flat-square) | ![](https://img.shields.io/badge/-%23f6f8fa-f6f8fa?style=flat-square) |
| Accent | ![](https://img.shields.io/badge/-%232f81f7-2f81f7?style=flat-square) | ![](https://img.shields.io/badge/-%230969da-0969da?style=flat-square) |
| Safe | ![](https://img.shields.io/badge/-%233fb950-3fb950?style=flat-square) | ![](https://img.shields.io/badge/-%231a7f37-1a7f37?style=flat-square) |
| Caution | ![](https://img.shields.io/badge/-%23d29922-d29922?style=flat-square) | ![](https://img.shields.io/badge/-%239a6700-9a6700?style=flat-square) |
| Destructive | ![](https://img.shields.io/badge/-%23f85149-f85149?style=flat-square) | ![](https://img.shields.io/badge/-%23cf222e-cf222e?style=flat-square) |

| Role | Typeface |
|---|---|
| Wordmark and headings | **Manrope** 700 / 800 |
| Body | **IBM Plex Sans** |
| Commands and data | **IBM Plex Mono** |

**Keyboard:** <kbd>/</kbd> or <kbd>Ctrl</kbd>/<kbd>⌘</kbd> + <kbd>K</kbd> focuses search. <kbd>Esc</kbd> clears the search or closes the mobile section menu.

<img src=".github/readme/divider.svg" width="100%" alt="" />

## Deploy your own

<table>
<tr>
<td width="50%" valign="top">

**From Git (recommended)**

Push your fork, then go to **vercel.com → Add New → Project** and import it:

| Setting | Value |
|---|---|
| Framework preset | Other |
| Build command | *(empty)* |
| Output directory | *(root)* |
| Install command | *(empty)* |

Every push to `main` redeploys automatically.

</td>
<td width="50%" valign="top">

**From the Vercel CLI**

```bash
npm i -g vercel
```

```bash
vercel --prod
```

**Other hosts.** The site is fully static, so it runs on GitHub Pages, Netlify or S3. Only the two `/api` functions need serverless hosting. Without it they return 404, the tracker fails silently, and the counter stays hidden.

</td>
</tr>
</table>

> [!NOTE]
> If you move to a custom domain, update the absolute URLs in the `<head>` of `index.html` (`canonical`, `og:url`, `og:image`, `twitter:image`) and in `sitemap.xml`. Otherwise link previews will keep pointing at the old address.

<img src=".github/readme/divider.svg" width="100%" alt="" />

## License

Released under the **MIT License**, as declared in `package.json`. You're free to use it, fork it, and ship your own version.

<br/>

<div align="center">

<a href="https://github.com/arman080325/GitAtlas-Project/stargazers">
  <img src=".github/readme/footer.svg" width="100%" alt="git commit -m 'docs: thanks for reading'. If GitAtlas saved you a search, a star helps the next developer find it." />
</a>

<br/><br/>

Built and maintained by **[Arman Ahemad Khan](https://arman-portfolio.online)** · [Live site](https://git-atlas-project.vercel.app) · [Report an issue](https://github.com/arman080325/GitAtlas-Project/issues)

</div>
