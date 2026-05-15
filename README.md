# Claude Skill Helper Marketplace

A plugin marketplace for Claude Code that provides tools for creating and publishing skills and plugins.

## Available Plugins

### marketplace-generator

Generates `marketplace.json` files for publishing skills and plugins to the Claude Code marketplace.

**Skill invocation:** `/marketplace-generator`

**What it does:**
1. Reads a `SKILL.md` file and extracts metadata
2. Determines the plugin structure
3. Generates a properly structured `marketplace.json` following the official marketplace specification

**Key rule:** The `source` field in marketplace.json must point to the **plugin root directory** (containing `.claude-plugin/plugin.json`), not to a skill subdirectory.

## Using This Marketplace

Add the marketplace to Claude Code:

```
/plugin marketplace add owner/repo
```

Install a plugin:

```
/plugin install marketplace-generator@claude-skill-helper
```

## Testing Plugins Locally

Test a plugin directly from a local path:

```bash
claude --plugin-dir ./plugins/marketplace-generator
```

Reload plugins after making changes:

```
/reload-plugins
```

## Marketplace Structure

```
claude-skill-helper/
├── .claude-plugin/
│   └── marketplace.json       # Marketplace manifest
├── doc/                       # Claude Code documentation
└── plugins/
    └── marketplace-generator/ # The plugin
        ├── .claude/
        │   └── plugin.json    # Plugin manifest
        └── skills/
            └── marketplace-generator/
                └── SKILL.md   # Skill instructions
```

## Documentation

- [Plugin Creation Guide](doc/plugins.md)
- [Plugin Technical Reference](doc/plugins-reference.md)
- [Creating Marketplaces](doc/plugin-marketplaces.md)
- [CLI Reference](doc/cli-reference.md)