# SkillsHub

My private Claude Code plugin marketplace of favorite agent skills.

## Install

```
/plugin marketplace add elm1nst3r/SkillsHub
/plugin install hairline@skillshub
/plugin install archify@skillshub
/plugin install diagram-design@skillshub
```

Every plugin in the table below installs the same way: `/plugin install <plugin>@skillshub`.

Private repo: make sure `gh auth login` (or a `GITHUB_TOKEN`) works in the environment so Claude Code can clone it.

## Plugins

| Plugin | Skills | Upstream | License |
|---|---|---|---|
| `hairline` | `hairline-create`, `hairline-adopt` | [lucasmarkes/hairline](https://github.com/lucasmarkes/hairline) | MIT |
| `archify` | `archify`, `archify-pr` | [tt-a1i/archify](https://github.com/tt-a1i/archify) | Apache-2.0 |
| `diagram-design` | `diagram-design` (+ import/export commands) | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | MIT |
| `modern-web-guidance` | `modern-web-guidance`, `chrome-extensions` | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | Apache-2.0 |
| `obsidian` | `obsidian-markdown`, `obsidian-bases`, `obsidian-cli`, `obsidian-headless`, `json-canvas`, `defuddle`, `knap` | [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | MIT |
| `hallmark` | `hallmark` | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | MIT |
| `xlsx-artifacts` | `xlsx`, `web-artifacts-builder` | [anthropics/skills](https://github.com/anthropics/skills) | Apache-2.0 |
| `instagram-agent` | 13 `ig-*` skills | [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) | MIT |
| `impeccable` | `impeccable` (+ agents and hooks) | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Apache-2.0 |
| `emil` | 22 skills: `animate`, `gestures`, `review-animations`, `break-ui`, `prototype`, `write-swift`, … | [emilkowalski/skills](https://github.com/emilkowalski/skills) | MIT |

Skills are vendored (copied) so they keep working if upstream changes or disappears. Pinned commits are in `UPSTREAM.json`; each plugin folder keeps its upstream license.

## Update from upstream

```
scripts/sync-upstream.sh            # all
scripts/sync-upstream.sh archify    # one
```

## Browse and search

Open `site/index.html` in a browser (no server needed), or the [SkillsHub artifact](https://claude.ai/artifact/SfR4xrQcGHQMMuurbGQLvJ) on claude.ai. `node scripts/build-catalog.mjs` also writes `site/artifact.html`, the artifact's copy of the page. Search by name, summary, tags or full description, and filter by plugin and tag.

Short descriptions, categories and tags live in `catalog/skills.json` (kept separate so upstream syncs never overwrite them). After editing it, rebuild the page data:

```
node scripts/build-catalog.mjs
```

CI runs `node scripts/build-catalog.mjs --check`, which fails if a skill has no summary/tags, uses a tag outside `tagGroups`, or `site/catalog.js` is stale.

## Tools

The **Tools** tab lists services to build on, grouped by category (hosting, compute, database, storage, auth, email, observability and more), with each one's free tier, what to use it for, when to avoid it, and alternatives. It's guidance for architecture choices, not something to install. Link straight to it with `#tools`.

Tools live in `catalog/tools.json`. To add one, append to `tools`:

```json
{
  "name": "Cloudflare R2", "vendor": "Cloudflare", "category": "Storage",
  "url": "https://…", "pricingUrl": "https://…",
  "summary": "One sentence on what it is.",
  "freeTier": "What the free tier includes.",
  "useFor": ["…"], "avoidWhen": ["…"], "alternatives": ["Backblaze B2"],
  "tags": ["free-tier", "s3-compatible", "cloudflare"]
}
```

`category` must be in `categories`, every tag in a `tagGroups` group, and every alternative the name of another tool. Then run `node scripts/build-catalog.mjs`. Free tiers change, so check the pricing pages now and then.

## Submit a skill

Use **Submit a skill** in the [SkillsHub artifact](https://claude.ai/artifact/SfR4xrQcGHQMMuurbGQLvJ): paste a GitHub link, optionally with a plugin name, category, description and tags. Submissions are saved in the artifact. A scheduled Claude task processes them once a day following [`catalog/PROCESSING.md`](catalog/PROCESSING.md): it copies the skill in, updates `UPSTREAM.json`, the marketplace and the catalog, pushes to `main`, republishes the artifact and marks each submission added or rejected. To process sooner, ask Claude to "process SkillsHub submissions".

## Add a new skill by hand

1. Create `plugins/<name>/.claude-plugin/plugin.json` and `plugins/<name>/skills/<skill>/SKILL.md`.
2. Add an entry to `.claude-plugin/marketplace.json`.
3. Add the skill's `category`, `summary` and `tags` to `catalog/skills.json` (add new tags to a `tagGroups` group), then run `node scripts/build-catalog.mjs`.
