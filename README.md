# ocmui-ai-skills

AI agent skills for the **OCM UI** team (console.redhat.com/openshift / uhc-portal).

Harness-agnostic [Agent Skills](https://agentskills.io) (`SKILL.md`). Works with
**Cursor**, Claude Code, Codex, and other agents that load the open skills format.

| Skill | What it does |
| --- | --- |
| **ocmui-refinement** | Feature refinement + DDR drafting + implementation stories (bundles DDR/Jira templates) |
| **code-review** | Multi-pass PR review against uhc-portal guidelines + CodeRabbit |

---

## Install

```bash
npx skills add dtaylor113/ocmui-ai-skills -g -a cursor -y
```

That installs into `~/.cursor/skills/` (available in all Cursor projects).

Update later:

```bash
npx skills update -g
```

In chat, use `/ocmui-refinement` or `/code-review`, or ask in natural language
(e.g. “help me refine OCMUI-1234”, “review PR 511”).

> **Note:** If you already have folders named `ocmui-refinement` or `code-review`
> under `~/.cursor/skills/`, this install **replaces** them with the versions from
> this repo (same skill name = overwrite). Rename or back up any personal copies
> first (e.g. `ocmui-refinement_original`).

---

## Repo layout

```text
ocmui-ai-skills/
├── README.md
├── LICENSE
├── .cursor-plugin/
│   ├── marketplace.json
│   └── plugin.json
└── skills/
    ├── ocmui-refinement/
    │   ├── SKILL.md
    │   └── templates/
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
4. Teammates: `npx skills update -g`.

**uhc-portal:** skills are **not** maintained inside the product repo. If you still see
`docs/ai/skills/` there, treat this GitHub repo as the source of truth.

---

## License

MIT — see [LICENSE](./LICENSE).
