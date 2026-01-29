# Excalidraw Style Skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill for generating Excalidraw diagrams with professional, clean, and consistent styling.

## Installation

Copy the `SKILL.md` file into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/excalidraw-style
cp SKILL.md ~/.claude/skills/excalidraw-style/SKILL.md
```

## Usage

In Claude Code, invoke the skill with:

```
/excalidraw-style
```

Then describe the diagram you want to create. The skill will apply a consistent style including:

- **Semantic color system** - role-based and status-based colors
- **Font hierarchy** - 7 levels from 36px titles to 9px hints
- **Professional line styles** - clean (roughness 0) or hand-drawn (roughness 1)
- **Layout guidelines** - spacing, alignment, and sizing conventions

## Supported Diagram Types

| Type | Roughness | Best For |
|------|-----------|----------|
| Sequence Diagram | 0 (Professional) | System interactions, API call flows |
| Concept Diagram | 1 (Hand-drawn) | Technical concepts, algorithm explanations |
| Architecture Diagram | 0 (Professional) | System design, component relationships |

## Color Palette

### Role Colors

| Role | Stroke | Background |
|------|--------|------------|
| User / Client | `#1971c2` | `#a5d8ff` |
| Merchant / Receiver | `#2f9e44` | `#b2f2bb` |
| Operator | `#f08c00` | `#ffec99` |
| Crypto / Payment | `#9c36b5` | `#eebefa` |
| Smart Contract | `#099268` | `#96f2d7` |

### Semantic Colors

| Meaning | Stroke | Background |
|---------|--------|------------|
| Error / Warning | `#e03131` | `#ffc9c9` |
| Success / Safe | `#2f9e44` | `#d3f9d8` |
| Info | `#1971c2` | `#e7f5ff` |

## License

MIT
