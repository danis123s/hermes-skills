# hermes-skills

Personal Hermes Agent skills. Install with Hermes's native skill manager, or add the repo as a tap.

## Install one skill

```bash
hermes skills install https://github.com/danis123s/hermes-skills/tree/main/vps-tuneup
```

## Add the whole repo as a tap

```bash
hermes skills tap add danis123s/hermes-skills
hermes skills search vps --source tap
hermes skills install vps-tuneup
```

## Skills

| Skill | What it does |
|---|---|
| [vps-tuneup](vps-tuneup/SKILL.md) | Measures a VPS, disables hardware services a VM does not need, adds swap, and reports real freed memory separately from cosmetic page-cache drops. |

## Layout

Each top-level directory is one skill and must contain a `SKILL.md` with valid frontmatter (`name`, `description`). Extra material lives in `references/`.

## License

MIT