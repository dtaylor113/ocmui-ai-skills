# ocmui-ai-skills

AI agent skills for the **OCM UI** team (console.redhat.com/openshift / uhc-portal).

Harness-agnostic [Agent Skills](https://agentskills.io) (`SKILL.md`). Works with
**Cursor**, Claude Code, Codex, and other agents that load the open skills format.

| Skill | What it does |
| --- | --- |
| **ocmui-refinement** | Feature refinement + DDR drafting + implementation stories (bundles DDR/Jira templates) |
| **code-review** | Multi-pass PR review against uhc-portal guidelines + CodeRabbit |

> **Not included (yet):** `code-creation`, personal weekly-status skills.

---

## Install (pick one)

### Option A — Cursor (recommended for the team)

One-time: add this repo as a marketplace, then install the **ocmui-ai** plugin.

1. Open **Cursor → Customize** (or **Dashboard → Plugins & MCPs** on Teams).
2. **Import marketplace from GitHub:**  
   `https://github.com/dtaylor113/ocmui-ai-skills`
3. Install the **ocmui-ai** plugin (user or project scope).
4. Confirm skills appear under Customize → Skills (`ocmui-refinement`, `code-review`).
5. In chat, invoke with `/ocmui-refinement` or `/code-review`, or ask in natural language
   (e.g. “help me refine OCMUI-1234”, “review PR 511”).

**Teams/Enterprise:** a team admin can import this public repo as a **team marketplace**
so everyone sees the same plugins. Individuals can still import the marketplace themselves
depending on plan settings.

**Local smoke-test (optional):**

```bash
mkdir -p ~/.cursor/plugins/local
ln -sfn /path/to/ocmui-ai-skills ~/.cursor/plugins/local/ocmui-ai-skills
# Developer: Reload Window → Customize → confirm ocmui-ai skills
```

### Option B — `npx skills` (any supported agent)

Installs skills into the agent folders Cursor / Claude / Codex expect:

```bash
# From any directory (Node.js 22.20+)
npx skills add dtaylor113/ocmui-ai-skills

# Or pin specific skills
npx skills add dtaylor113/ocmui-ai-skills --skill ocmui-refinement
npx skills add dtaylor113/ocmui-ai-skills --skill code-review

# User-global (all projects)
npx skills add dtaylor113/ocmui-ai-skills -g
```

Update later:

```bash
npx skills update
```

### Option C — Symlink / clone

```bash
git clone https://github.com/dtaylor113/ocmui-ai-skills.git
mkdir -p ~/.cursor/skills ~/.agents/skills

ln -sfn "$(pwd)/ocmui-ai-skills/skills/ocmui-refinement" ~/.cursor/skills/ocmui-refinement
ln -sfn "$(pwd)/ocmui-ai-skills/skills/code-review" ~/.cursor/skills/code-review
# Optional mirrors:
# ln -sfn ... ~/.agents/skills/ocmui-refinement
```

---

## After install — what else you need

| Need | Notes |
| --- | --- |
| **uhc-portal checkout** | Required for refinement Phase 3 (read `src/`) and for code-review (reads `AGENTS.md`, `docs/*`) |
| **Jira** | `$JIRA_EMAIL` + `$JIRA_TOKEN`, **or** Atlassian MCP in Cursor |
| **GitHub CLI** | `gh` authenticated — PR review + optional API model lookups |
| **Draft output dir** | For refinement: a folder **outside** uhc-portal for notes/DDR drafts |

No tokens or secrets belong in this repo. Never commit API tokens.

---

## Repo layout

```text
ocmui-ai-skills/
├── README.md
├── LICENSE
├── .cursor-plugin/
│   ├── marketplace.json    # Cursor team / import marketplace
│   └── plugin.json         # Single "ocmui-ai" plugin (both skills)
└── skills/
    ├── ocmui-refinement/
    │   ├── SKILL.md
    │   └── templates/      # DDR + Jira templates (SoT for refinement)
    └── code-review/
        └── SKILL.md
```

---

## Using the skills

### ocmui-refinement

Trigger examples: “refine OCMUI-…”, “help me draft a DDR”, “break this epic into stories”.

- Opens with a roadmap gate; waits for your `draft_ddr_dir`.
- Uses **bundled** `skills/ocmui-refinement/templates/` (not uhc-portal).
- Still needs a **uhc-portal** workspace open for codebase analysis.

### code-review

Trigger examples: “review PR 123”, “code review this PR”.

- Reads the **target repo’s** `AGENTS.md` and docs (typically uhc-portal).
- Fetches CodeRabbit comments; multi-pass review; **shows** GitHub comment text
  and waits for approval before posting.

---

## Updating / contributing

1. Clone this repo and edit under `skills/`.
2. Keep templates next to `ocmui-refinement` in sync when the team DDR process changes.
3. Open a PR against `main` (or push if you have write access).
4. Teammates: refresh the Cursor marketplace / run `npx skills update`.

**uhc-portal:** skills are **not** maintained inside the product repo. If you still see
`docs/ai/skills/` there, treat this GitHub repo as the source of truth.

---

## License

MIT — see [LICENSE](./LICENSE).
