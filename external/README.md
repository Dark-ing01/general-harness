# External Skills

This folder holds metadata for **external skills** that live in other GitHub repositories and are not authored or maintained inside this harness repo.

Unlike the internal skills under `skills/`, each external skill here is a single JSON file with only enough information to identify and fetch it when an agent needs it:

- `name` — skill identifier
- `description` — routing description so an agent can decide when to load it
- `github` — GitHub URL used to download the skill (typically its `SKILL.md` folder)
- `install` — instructions for enabling the skill (may reference an INSTALL.md in the source repo)

## Format

```json
{
  "name": "impeccable",
  "description": "Short routing description ...",
  "github": "https://github.com/pbakaus/impeccable"
}
```

## How it works

When a task matches an external skill's description, an agent can:

1. Read the matching JSON here (e.g. `external/impeccable.json`).
2. Download/clone from the `github` URL into a temporary or per-project location.
3. Load the skill's `SKILL.md` from that downloaded copy.
4. Use it for the current task, then discard or cache it locally.

This keeps `external/` tiny and avoids bundling third-party skill source code directly into this repo.

## Adding a new external skill

1. Create `external/<skill-name>.json` with `name`, `description`, and `github`.
2. Keep the description short and action-oriented (e.g. "Use when reviewing UI components").
3. Commit and push — any agent with access to this repo can then discover and fetch it.

## Existing external skills

- `impeccable.json` — UI/design quality skill by pbakaus
- `superpowers.json` — agentic skills framework & software development methodology by obra
- `karpathy.json` — behavioral guidelines to reduce common LLM coding mistakes by Andrej Karpathy (multica-ai)
- `i-have-adhd.json` — ADHD-friendly output shaping skill by ayghri

## Enabling a skill

For any external skill, **do not clone the entire repository** unless the skill's `install` field or its upstream `INSTALL.md` instructs otherwise. Instead, fetch only the specific skill file referenced in the `github` field, or follow the per-agent installation instructions.

### karpathy

Download only the single `SKILL.md` file (do not clone the full `andrej-karpathy-skills` repo):

```
https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/main/skills/karpathy-guidelines/SKILL.md
```

### i-have-adhd

This skill includes a comprehensive `INSTALL.md` in its repository with per-agent installation instructions. Agents should **review the INSTALL.md** and follow the section matching their harness:

- INSTALL.md: https://github.com/ayghri/i-have-adhd/blob/main/INSTALL.md
- For Pi: `pi install https://github.com/ayghri/i-have-adhd`, then `/i-have-adhd` to toggle