# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Structure

This is a **Claude Code plugin marketplace** repository. The marketplace definition is at `.claude-plugin/marketplace.json` and contains one plugin:

- **marketplace-generator** (`plugins/marketplace-generator/`) - A skill that generates `marketplace.json` files for publishing plugins to the Claude Code marketplace

```
claude-skill-helper/
├── .claude-plugin/
│   └── marketplace.json       # Marketplace manifest
├── doc/                       # Claude Code documentation
│   ├── plugins.md             # Plugin creation guide
│   ├── plugins-reference.md   # Full plugin technical reference
│   ├── hooks.md               # Hooks system documentation
│   └── ...
└── plugins/
    └── marketplace-generator/
        ├── .claude/
        │   └── plugin.json    # Plugin manifest
        └── skills/
            └── marketplace-generator/
                └── SKILL.md  # The skill instructions
```

## Key Concept: Source Path in marketplace.json

The `source` field in marketplace.json must point to the **plugin root directory** (containing `.claude-plugin/plugin.json`), NOT to a skill subdirectory. Claude Code discovers skills by scanning `<plugin-root>/skills/`.

```
✅ CORRECT: "source": "./plugins/marketplace-generator"
❌ WRONG:   "source": "./plugins/marketplace-generator/skills/marketplace-generator"
```

## Testing Plugins

Test a local plugin with the `--plugin-dir` flag:
```bash
claude --plugin-dir ./plugins/marketplace-generator
```

Then invoke the skill:
```
/marketplace-generator
```

Reload plugins to pick up changes without restarting:
```
/reload-plugins
```

## Validating a Marketplace

Validate the marketplace.json structure:
```bash
claude plugin validate /path/to/marketplace
```

## Relevant Documentation

- [Plugins](doc/plugins.md) - Creating and distributing plugins
- [Plugin reference](doc/plugins-reference.md) - Complete technical specification
- [Plugin marketplaces](doc/plugin-marketplaces.md) - Marketplace creation and distribution