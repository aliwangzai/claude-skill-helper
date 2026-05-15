---
name: marketplace-generator
description: Generate a marketplace.json file for publishing skills and plugins to the Claude Code marketplace. Use this skill whenever the user wants to publish a skill or plugin, create a marketplace entry, generate a marketplace.json, or prepare something for distribution via /plugin. This skill takes a SKILL.md file (or plugin directory) and produces a properly structured marketplace.json following the official marketplace specification. Make sure to use this skill when the user mentions publishing, marketplace, plugin distribution, or preparing skills for sharing — even if they don't explicitly ask for a 'marketplace.json'.
---

# Marketplace Generator

Generate a `marketplace.json` file from a `SKILL.md` file for publishing to the Claude Code marketplace.

## How it works

1. **Read the SKILL.md** - Extract name, description, and other metadata from the frontmatter
2. **Determine the plugin structure** - Check if it's a standalone skill or part of a plugin
3. **Generate marketplace.json** - Create the proper structure following the [marketplace schema](https://code.claude.com/docs/llms.txt)

## Critical: Source path must point to PLUGIN ROOT

**The most important thing**: The `source` field in marketplace.json must point to the **plugin root directory** — the directory that contains `.claude-plugin/plugin.json`. It must NOT point to a skill subdirectory inside a plugin.

```
✅ CORRECT: "source": "./my-plugin"
   where ./my-plugin/ contains .claude-plugin/plugin.json

❌ WRONG: "source": "./my-plugin/skills/pdf"
   This points inside the plugin structure and will fail to find the skill
```

Claude Code discovers skills inside plugins by scanning the `<plugin-root>/skills/` subdirectory. The marketplace.json only needs to point to the plugin root.

## Output structure

The generated `marketplace.json` will have this structure:

```json
{
  "name": "your-marketplace-name",
  "owner": {
    "name": "Your Name or Organization"
  },
  "plugins": [
    {
      "name": "plugin-name",
      "source": "./plugins/plugin-name",
      "description": "Plugin description from SKILL.md",
      "version": "1.0.0",
      "author": {
        "name": "Author Name"
      }
    }
  ]
}
```

Note: Do NOT include a top-level `skills` array in marketplace.json. Skills are discovered automatically by Claude Code from the `<plugin-root>/skills/` directory.

## Steps to generate

### Step 1: Locate the SKILL.md

Find the SKILL.md file you want to publish. It should be at:
- `<skill-name>/SKILL.md` for a standalone skill 
- `<plugin-name>/skills/<skill-name>/SKILL.md` for a skill in a plugin

### Step 2: Read and extract metadata

Extract from the SKILL.md frontmatter:
- `name` (from folder name or frontmatter)
- `description` (from frontmatter `description` field)
- Any existing `version`, `author`, or other metadata

### Step 3: Determine marketplace name

Choose a marketplace name (kebab-case, no spaces):
- Personal: `yourname-plugins`, `personal-tools`
- Organization: `acme-tools`, `company-skillset`
- **Reserved names cannot be used**: `claude-code-marketplace`, `claude-code-plugins`, `claude-plugins-official`, `anthropic-marketplace`, `anthropic-plugins`, `agent-skills`, `knowledge-work-plugins`, `life-sciences`

### Step 4: Create the directory structure

If publishing a single plugin, create this structure:

```
your-marketplace/
└── .claude-plugin/
    └── marketplace.json
```

If your skill is already in a plugin structure:

```
your-plugin/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── your-skill/
│       └── SKILL.md
└── .claude-plugin/marketplace.json  (create this at marketplace root)
```

The marketplace.json goes at the **marketplace root** (same level as `.claude-plugin/`), not inside the plugin directory.

### Step 5: Generate marketplace.json

Create the file at marketplace root (e.g., `.claude-plugin/marketplace.json`):

```json
{
  "name": "marketplace-name",
  "owner": {
    "name": "Owner Name"
  },
  "plugins": [
    {
      "name": "plugin-name",
      "source": "./path-to-plugin",
      "description": "Description of what this plugin does"
    }
  ]
}
```

**Important**: The `source` must be the path to the **plugin root directory** (containing `.claude-plugin/plugin.json`), NOT the path to a skill inside the plugin. For example, if your plugin is at `./my-plugin`, the source should be `./my-plugin`, not `./my-plugin/skills/pdf`.

## Plugin source types

Depending on how you want to distribute:

### Local relative path (for same repository)
```json
"source": "./plugins/my-plugin"
```

### GitHub repository
```json
"source": {
  "source": "github",
  "repo": "owner/repo",
  "ref": "main"
}
```

### Git subdirectory (for monorepos)
```json
"source": {
  "source": "git-subdir",
  "url": "https://github.com/owner/monorepo.git",
  "path": "path/to/plugin",
  "ref": "main"
}
```

## Optional metadata

Add these to the marketplace.json for better discoverability:

```json
{
  "metadata": {
    "description": "A brief description of your marketplace",
    "version": "1.0.0",
    "pluginRoot": "./plugins"
  },
  "plugins": [
    {
      "name": "my-plugin",
      "source": "./my-plugin",
      "description": "What this plugin does",
      "version": "1.0.0",
      "author": {
        "name": "Your Name",
        "email": "you@example.com"
      },
      "homepage": "https://your-docs-site.com",
      "repository": "https://github.com/you/repo",
      "license": "MIT",
      "keywords": ["productivity", "coding", "utilities"],
      "category": "productivity"
    }
  ]
}
```

**Note**: Do NOT add a `skills` array to the plugin or marketplace.json. Skills are discovered automatically from the `<plugin-root>/skills/` subdirectory.

## Validate your marketplace

Run this command to validate the marketplace.json:

```bash
claude plugin validate /path/to/marketplace
```

Or inside Claude Code:
```
/plugin validate /path/to/marketplace
```

## Publishing workflow

1. Generate `marketplace.json` with this skill
2. Validate with `claude plugin validate`
3. Push to a GitHub repository
4. Share the repo with users who can add it with:
   ```
   /plugin marketplace add owner/repo
   ```
5. Install plugins with:
   ```
   /plugin install plugin-name@marketplace-name
   ```

## Example

If you have a skill at `./my-skill/SKILL.md` and it's part of a plugin at `./my-plugin` (with `./my-plugin/.claude-plugin/plugin.json`):

**Input SKILL.md frontmatter:**
```yaml
---
description: Generate unit tests for your code
---
```

**Generated marketplace.json:**
```json
{
  "name": "my-plugins",
  "owner": {
    "name": "Your Name"
  },
  "plugins": [
    {
      "name": "my-plugin",
      "source": "./my-plugin",
      "description": "Generate unit tests for your code"
    }
  ]
}
```

**Key insight**: The `source` is `./my-plugin` (the plugin root), NOT `./my-skill` or `./my-plugin/skills/my-skill`. Claude Code will find the skill at `./my-plugin/skills/my-skill/SKILL.md` automatically.