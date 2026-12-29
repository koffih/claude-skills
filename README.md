# koffih's Claude Code skills

Catalog of [Claude Code](https://claude.com/claude-code) skills published by koffih. Each skill lives in its own repository, installs on its own and is invoked on its own. This repository only lists them and installs them by name.

## Skills

| Skill | Invoke | What it does | Repository |
|---|---|---|---|
| autonomous-mode | `/autonomous-mode` | Extended autonomous work mode: inspects the project, then implements, tests and commits for hours, stopping only for irreversible decisions. | [claude-skill-autonomous-mode](https://github.com/koffih/claude-skill-autonomous-mode) |
| web-to-mobile-app | `/web-to-mobile-app` | Turns a React + PostgreSQL web app into a premium Expo iOS/Android app (audit, design system, exams, server guards, APK, stores), then keeps building it in autonomous mode. | [claude-skill-web-to-mobile-app](https://github.com/koffih/claude-skill-web-to-mobile-app) |
| page-redesign | `/page-redesign` | Redesigns one existing page for the best UX: captures it, keeps a contract of what it must still do, rebuilds it in your stack, checks the real render at three widths. | [claude-skill-page-redesign](https://github.com/koffih/claude-skill-page-redesign) |
| blog-image-finder | `/blog-image-finder` | Finds a free, legally usable image for a blog article across Pexels, Pixabay, Unsplash, Openverse and Wikimedia, downloads it as WebP with its credit line, never reuses one; CLI and HTTP API for pipelines. | [claude-skill-blog-image-finder](https://github.com/koffih/claude-skill-blog-image-finder) |
| image-studio | `/image-studio` | Generates diverse, art-directed, high-end images for a brand with fal.ai models, checks them, has the agent review every candidate, exports WebP and compares before and after, under a hard budget cap. |
| barbacane | `/barbacane` | Shields an nginx server from distributed scrapers: reads the logs, finds the networks a bot rotates its addresses through, closes them at Cloudflare; never a search engine or an access provider. | [claude-skill-barbacane](https://github.com/koffih/claude-skill-barbacane) |
| autonomous-relaunch | `/autonomous-relaunch` | Keeps a project moving across several sessions, e.g. every night: relaunches autonomous-mode from a plan.md in its own worktree and branch, judges each session itself (commits, plan untouched, no deleted test, clean tree, check still green), never pushes or merges. | [claude-skill-autonomous-relaunch](https://github.com/koffih/claude-skill-autonomous-relaunch) |
| arpenteur | `/arpenteur` | Writes the complete, sourced global strategy of a business, one chapter per unattended session, each held by a machine-checked floor (words, sources, research files), read-only on servers and nothing sent outside, then assembles a book with the decisions left to people. | [claude-skill-arpenteur](https://github.com/koffih/claude-skill-arpenteur) |
| veritas | `/veritas` | Gives every product one in-house lawyer: firm legal decisions with the article cited from the official text, risk and confidence levels, a lawyer-required flag, an append-only decision register with review dates and supersession, a corpus of official texts and capped sourced research. Agents propose, a named human validates. | [claude-skill-veritas](https://github.com/koffih/claude-skill-veritas) |
| sourced-guide | `/sourced-guide` | Writes a series of long reference pages (trades, cities, procedures) where every legal or number claim points to a primary source, written per item never from a template, held by a deterministic floor check. | [claude-skill-sourced-guide](https://github.com/koffih/claude-skill-sourced-guide) |
| dossier | `/dossier` | Produces client-ready Word and PDF documents (reports, proposals, specifications, audits, roadmaps) from a Markdown source: cover, paged contents, key figures, styled tables, themed figures, page-by-page review before delivery. | [claude-skill-dossier](https://github.com/koffih/claude-skill-dossier) |
| disk-cleanup | `/disk-cleanup` | Keeps a Linux server's disk under control without ever touching data: nightly, hourly emergency and weekly aggressive passes for Docker, Supabase, PM2, Node and Python, spares cache entries live processes use, proves every pass with a dated witness; as root or from an account without root. | [claude-skill-disk-cleanup](https://github.com/koffih/claude-skill-disk-cleanup) |
| proof-of-done | `/proof-of-done` | Stops false completion: acceptance contract frozen before the code, proofs recorded as receipts by a script (exit code, output, working-tree fingerprint), stale or gamed proofs caught, independent checker, computed verdict DONE / NOT DONE / BLOCKED; optional Stop hook refuses an unproven "done". | [claude-skill-proof-of-done](https://github.com/koffih/claude-skill-proof-of-done) |
| espresso-design-system | `/espresso-design-system` | Gives a web app the Espresso look (frappe-ui, ERPNext): drop-in kit for Next.js + Tailwind 4 + shadcn on Base UI with tokens, 40 components, sidebar shell, style guide page, an apply script that never overwrites silently, a brand contrast check and a build self-test; tokens and rules for other stacks. | [claude-skill-espresso-design-system](https://github.com/koffih/claude-skill-espresso-design-system) |
| chemin-de-ronde | `/chemin-de-ronde` | Walks a periodic, read-only security round on a Linux server: 40 native checks (SSH, exposed databases, Docker bypassing UFW, secrets in clear, root jobs another account can modify, patches, backups) plus Lynis, Trivy and Gitleaks when present; scored report with one fix per finding and the delta since the last round; never changes the server. | [claude-skill-chemin-de-ronde](https://github.com/koffih/claude-skill-chemin-de-ronde) |
| heraut-seo | `/heraut-seo` | Deep read-only SEO investigation of a site and its server: Search Console with stratified URL Inspection, GA4, DNS-verified Googlebot in the logs, on-page and content reading, real SERPs, rankings and backlinks (DataForSEO), sourced research (Perplexity), then a cause tree, a phased plan and the owner decisions; paid APIs behind a hard budget. | [claude-skill-heraut-seo](https://github.com/koffih/claude-skill-heraut-seo) |
| tribune | `/tribune` | Self-hosted customer feedback and feature voting (Canny or Fider style), one instance for many sites: one-line widget, users signed in by a token from the site's server, similar ideas while typing, one vote each, reversible merge, status changes that notify author and voters, public roadmap and changelog, votes on behalf of customers from support tickets, backlog ranked by weighted votes × impact × confidence ÷ effort with people, accounts and revenue shown apart. | [claude-skill-tribune](https://github.com/koffih/claude-skill-tribune) |
| enlumineur | `/enlumineur` | End-to-end user guide of a running web app: inventory of screens from the code, scripted walkthroughs in headless Chrome with a temporary demo account and every write blocked, real screenshots with the element to click framed and numbered (desktop and phone), one Markdown page per screen ready for the app's own documentation module. | [claude-skill-enlumineur](https://github.com/koffih/claude-skill-enlumineur) |
| bpmn-process | `/bpmn-process` | BPMN 2.0 process models from what really happens (code, database, transcripts): computed swimlane layout, data stores and external participants, .bpmn files that import into bpmn-js with zero warnings, SVG and PNG, a Markdown document with activity tables, RACI and data store matrices, and a CSV for the analyst's template. | [claude-skill-bpmn-process](https://github.com/koffih/claude-skill-bpmn-process) |
| proof-of-progress | `/proof-of-progress` | Shows, on every turn and without being asked, how many tasks a job has, how many are done and proven, the active time spent, the time left as a range learned from past works, what was added and what waits on you; computed by a script, displayed by a Stop hook, silent in headless runs. | [claude-skill-proof-of-progress](https://github.com/koffih/claude-skill-proof-of-progress) |
| tocsin | `/tocsin` | Rings the tab of a Claude Code session that finished or waits for you, through SSH and tmux: tab title (working, done, needs you), progress ring, bell, desktop toast that brings you back to the tab, phone push only when you are away from every terminal; hooks, not the model, so it never forgets. | [claude-skill-tocsin](https://github.com/koffih/claude-skill-tocsin) |
| boussole | `/boussole` | Makes Claude Code end every turn with a recommendation or a clear "done", automatically: a Stop hook checks the last message and sends Claude back for one short closing block (best next move first, with the fact behind it) when it is missing; loop-safe (stop_hook_active, one block per prompt), mutable with one file. | [claude-skill-boussole](https://github.com/koffih/claude-skill-boussole) |
| trouvere | `/trouvere` | Brings back the best of what exists for the feature being built: Perplexity and GitHub research, shortlist, read-only clones, real code dissected, gap matrix with licences, then the best implemented in the current project. | [claude-skill-trouvere](https://github.com/koffih/claude-skill-trouvere) |
| logo-fit | `/logo-fit` | Makes every uploaded logo land well in a fixed slot (invoice header, PDF, signature, card), desktop and phone: cropper with a live preview of the real slot, server normalization with sharp (white or transparent margins removed, empty, unreadable or tiny files refused, bounded transparent PNG, never SVG), audit and fix of logos already uploaded, unit tests, mutation check and a real browser run. | [claude-skill-logo-fit](https://github.com/koffih/claude-skill-logo-fit) |
| soufflet | `/soufflet` | Folds the groups of a side menu into panels, one open at a time (the group of the current page, otherwise the first), desktop and phone drawer: rules, React component, dependency-free vanilla version and a browser check that rejects a menu which does not follow them. | [claude-skill-soufflet](https://github.com/koffih/claude-skill-soufflet) |
| screen-copilot | `/screen-copilot` | Adds an in-app help copilot (Ctrl+J) to an admin or back office: it explains the open screen from cards written from the code, cites screens as links, reads no data and performs no action. |
| herse | `/herse` | Keeps API keys, tokens and passwords off GitHub: a gate in git's own transport program reads every object about to be pushed and refuses secrets, --no-verify included; knows key formats and your real .env values (kept as keyed hashes), never prints one, guards agents, and re-reads each night what reached your repositories from elsewhere. Debian and Ubuntu. | [claude-skill-herse](https://github.com/koffih/claude-skill-herse) |

All skill repositories are also findable through the [`claude-code-skill` topic](https://github.com/search?q=user%3Akoffih+topic%3Aclaude-code-skill&type=repositories).

## Install

One skill, straight from its own repository:

```bash
curl -fsSL https://raw.githubusercontent.com/koffih/claude-skill-<name>/main/install.sh | bash
```

Or by name through this catalog:

```bash
curl -fsSL https://raw.githubusercontent.com/koffih/claude-skills/main/install.sh | bash -s -- autonomous-mode
```

Catalog commands:

```bash
CAT=https://raw.githubusercontent.com/koffih/claude-skills/main/install.sh

curl -fsSL $CAT | bash -s -- --list                 # what is available
curl -fsSL $CAT | bash -s -- name-a name-b          # install or update some
curl -fsSL $CAT | bash -s -- --all                  # install or update all
curl -fsSL $CAT | bash -s -- --update               # update the ones already installed
curl -fsSL $CAT | bash -s -- name-a --project       # into ./.claude/skills
curl -fsSL $CAT | bash -s -- name-a --uninstall     # remove
curl -fsSL $CAT | bash -s -- --cron                 # install all, then update daily
curl -fsSL $CAT | bash -s -- --no-cron              # stop the daily update
```

## Keeping a server up to date

Skills are per user: Claude Code reads `~/.claude/skills` of the account that runs it, so a skill installed as `root` is invisible to `dev`, and the other way round. Run this once in **each account** where you use Claude Code, whatever its name (`root`, `dev`, `eracoach`, `webapp`...):

```bash
curl -fsSL https://raw.githubusercontent.com/koffih/claude-skills/main/install.sh | bash -s -- --cron
```

It installs every catalog skill now, then adds one line to that user's crontab that runs `--all` every day at 05:xx (random minute, to spread servers). New skills arrive on their own, existing ones fast-forward. The last run is logged in `~/.claude/koffih-skills-update.log`. Other crontab entries are left untouched, and running `--cron` again replaces the line instead of adding a second one.

Nothing is pushed to the servers and no credentials are stored on them: each account pulls public repositories.

Shared folders are handled: when several accounts use the same Claude folder (for example `~/.claude` of both `root` and `dev` pointing to `/opt/<project>/.claude`), the account that owns the folder owns the skills. Root installs and updates there as that account, never running git itself in a folder another user can write to, and hands back any skill it created there before. Other accounts see the skill as `managed` and leave it alone.

Skills are git clones in `~/.claude/skills/<name>` (or `$SKILLS_DIR`), so updating is a fast-forward pull. Installers refuse to overwrite or delete a folder that is not a clone of the expected repository, and refuse to update a clone with local changes.

Requirements: `bash`, `git`, `curl`.

## Conventions for a new skill

Every skill follows the same shape, so any of them can be installed, found and maintained the same way.

- **Repository:** `koffih/claude-skill-<name>`, public, MIT, topics `claude-code-skill` and `agent-skill`.
- **Name:** `<name>` is lowercase kebab-case, identical in the repository suffix, the `name:` frontmatter field, the install folder and the slash command.
- **Language:** English.
- **Layout:**

  ```
  SKILL.md          frontmatter (name, description, optional argument-hint,
                    disable-model-invocation) and the instructions
  references/       detailed material Claude reads only when needed
  assets/           templates and files the skill produces or copies
  install.sh        install, update, --project, --uninstall; verifies after install
  README.md         what it does, install, use; links back to this catalog
  LICENSE
  ```

- **Description:** says what the skill does and when to use it; it is what decides whether Claude picks the skill.
- **`disable-model-invocation: true`** for any skill that grants broad permissions or has side effects, so it only runs when explicitly invoked.
- **No secrets**, ever: a skill names where a key lives, never its value.
- **Registering:** add a line to `skills.tsv` (`name<TAB>description`) and a row to the table above.

## License

MIT
