# research-writer (Claude Code / Cursor Skill)

Interactive workflow for **data analysis**, supplemental **figure generation**, and **academic writing** from user-provided data directories: asset inventory → research narrative → analysis plan → execution → paper (Word) or slide report (PowerPoint).

**GitHub**: [https://github.com/xuyf-web/SKILL_research-writer](https://github.com/xuyf-web/SKILL_research-writer)

## Features

- Deep directory scan (tabular, NetCDF, images, notes, code) with explicit pause rules for ambiguity.
- Statistical analysis and plotting patterns (pandas, scipy, xarray, matplotlib) with checkpointed progression.
- Deliverables: `.docx` manuscript **or** `.pptx` report, plus `./output/figures/` and `./output/analysis.py`.

## Installation

Copy or symlink so that `SKILL.md` is on your skills path, for example:

```bash
ln -s "$(pwd)/SKILL.md" ~/.claude/skills/research-writer/SKILL.md
```

## Dependencies

| Skill | Role |
|--------|------|
| `scientific-visualization` | Figure quality review before finalizing plots |
| `scientific-writing` | Prose quality for the paper branch |
| `docx` | Word export (paper branch) |
| `pptx` | PowerPoint export (report branch) |

If a skill is unavailable, adapt manually using the structures in `SKILL.md`.

## File layout

| File | Description |
|------|-------------|
| `SKILL.md` | Full skill instructions (frontmatter + workflow) |

## License

MIT License — see [LICENSE](LICENSE).
