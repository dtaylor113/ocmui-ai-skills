# ocmui-ai-skills

AI agent skills for the **OCM UI** team (console.redhat.com/openshift / uhc-portal).

Harness-agnostic [Agent Skills](https://agentskills.io) (`SKILL.md`). Works with
**Cursor**, Claude Code, Codex, and other agents that load the open skills format.

| Skill | What it does |
| --- | --- |
| **ocmui-refinement** | Feature refinement + DDR drafting + implementation stories (bundles DDR/Jira templates) |
| **code-review** | Multi-pass PR review against uhc-portal guidelines + CodeRabbit |

---

## Install (pick one)

### Option A — Cursor marketplace

1. Open **Cursor → Customize**.
2. **Import marketplace from GitHub:**  
   `https://github.com/dtaylor113/ocmui-ai-skills`
3. Install the **ocmui-ai** plugin (user or project scope).
4. Confirm skills appear under Customize → Skills (`ocmui-refinement`, `code-review`).
5. In chat, use `/ocmui-refinement` or `/code-review`, or ask in natural language
   (e.g. “help me refine OCMUI-1234”, “review PR 511”).

### Option B — `npx skills` (any supported agent)

```bash
# Global install for Cursor (recommended)
npx skills add dtaylor113/ocmui-ai-skills -g -a cursor -y

# Or install both skills into the current project only
npx skills add dtaylor113/ocmui-ai-skills -a cursor -y
```

`-g` puts skills in `~/.cursor/skills/` (all projects). Without `-g`, they land in
the **current directory’s** project skill folders.

Update later:

```bash
npx skills update -g
```

### Option C — Symlink / clone

```bash
git clone https://github.com/dtaylor113/ocmui-ai-skills.git
mkdir -p ~/.cursor/skills

ln -sfn "$(pwd)/ocmui-ai-skills/skills/ocmui-refinement" ~/.cursor/skills/ocmui-refinement
ln -sfn "$(pwd)/ocmui-ai-skills/skills/code-review" ~/.cursor/skills/code-review
```

---

## Repo layout

```text
ocmui-ai-skills/
├── README.md
├── LICENSE
├── .cursor-plugin/
│   ├── marketplace.json    # Cursor import marketplace
│   └── plugin.json         # Single "ocmui-ai" plugin (both skills)
└── skills/
    ├── ocmui-refinement/
    │   ├── SKILL.md
    │   └── templates/      # DDR + Jira templates
    └── code-review/
        └── SKILL.md
```

---

## Using the skills

### ocmui-refinement

Trigger examples: “refine OCMUI-…”, “help me draft a DDR”, “break this epic into stories”.

- Opens with a roadmap gate; prompts for `draft_ddr_dir` and Jira access as needed.
- Uses **bundled** `templates/` next to the skill.

### code-review

Trigger examples: “review PR 123”, “code review this PR”.

- Multi-pass review; shows GitHub comment text and waits for approval before posting.

---

## Updating / contributing

1. Clone this repo and edit under `skills/`.
2. Keep templates next to `ocmui-refinement` in sync when the team DDR process changes.
3. Open a PR against `main` (or push if you have write access).
4. Teammates: refresh the Cursor marketplace / run `npx skills update -g`.

**uhc-portal:** skills are **not** maintained inside the product repo. If you still see
`docs/ai/skills/` there, treat this GitHub repo as the source of truth.

---

## License

MIT — see [LICENSE](./LICENSE).
