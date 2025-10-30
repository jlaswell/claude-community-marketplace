# Skill Builder Plugin

A comprehensive guide and toolset for creating effective Claude Code skills with specialized knowledge, workflows, and tool integrations.

## What This Plugin Does

This plugin provides a complete workflow for designing, implementing, and packaging Claude Code skills. It includes:

- **Skill Builder Skill**: Step-by-step guidance for building effective skills
- **Helper Scripts**: Tools to initialize, validate, and package skills
- **Templates and Examples**: Starter templates and reference documentation

## Features

- **Comprehensive Skill Creation Workflow**: From understanding requirements to packaging the final skill
- **Progressive Disclosure Design**: Guidance on organizing SKILL.md, scripts, references, and assets efficiently
- **Validation and Packaging Tools**: Python scripts to validate skill structure and create distributable packages
- **Best Practices**: Learn when to use scripts vs references vs assets

## Installation

### From Marketplace

```shell
/plugin marketplace add jlaswell/claude-community-marketplace
/plugin install skill-builder@jlaswell-community-marketplace
```

### Local Development

```shell
/plugin marketplace add /path/to/claude-community-marketplace
/plugin install skill-builder@local
```

## Usage

The skill-builder skill is automatically available to Claude when the plugin is installed. Claude will invoke it when users request help creating or improving skills.

### Invoking the Skill

Simply ask Claude to help create a skill:

```
User: Help me build a skill for managing my BigQuery database
Claude: *invokes skill-builder skill and guides you through the process*
```

### Using the Helper Scripts

The skill includes three helper scripts in the `scripts/` directory:

#### 1. Initialize a New Skill

```bash
python plugins/skill-builder/skills/skill-builder/scripts/init_skill.py my-skill-name --path ./my-skills
```

This creates a new skill directory with:
- Template SKILL.md with frontmatter and TODO placeholders
- Example `scripts/`, `references/`, and `assets/` directories
- Starter files demonstrating proper structure

#### 2. Validate a Skill

Validation runs automatically during packaging, but you can run it standalone:

```bash
python plugins/skill-builder/skills/skill-builder/scripts/quick_validate.py ./path/to/skill
```

Checks for:
- Valid YAML frontmatter format
- Required fields (name, description)
- Proper naming conventions (hyphen-case)
- Description quality

#### 3. Package a Skill

```bash
python plugins/skill-builder/skills/skill-builder/scripts/package_skill.py ./path/to/skill
```

Creates a distributable `.zip` file after validation passes. Optionally specify output directory:

```bash
python plugins/skill-builder/skills/skill-builder/scripts/package_skill.py ./path/to/skill ./dist
```

## Skill Creation Process

1. **Understand with Examples**: Gather concrete examples of how the skill will be used
2. **Plan Reusable Contents**: Identify scripts, references, and assets needed
3. **Initialize**: Use `init_skill.py` to create the skill structure
4. **Edit**: Customize SKILL.md and add bundled resources
5. **Package**: Use `package_skill.py` to validate and create distributable zip
6. **Iterate**: Test and refine based on real usage

## Progressive Disclosure Design

Skills use a three-level loading system:

1. **Metadata** (name + description) - Always in context (~100 words)
2. **SKILL.md body** - When skill triggers (<5k words)
3. **Bundled resources** - As needed by Claude (scripts may execute without loading)

## Examples

This plugin demonstrates best practices for skill organization. See the skill structure for reference:

```
skill-builder/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── skill-builder/
│       ├── SKILL.md
│       ├── scripts/
│       │   ├── init_skill.py
│       │   ├── quick_validate.py
│       │   └── package_skill.py
│       ├── references/
│       │   └── (documentation files)
│       └── assets/
│           └── (template files)
└── README.md
```

## Version

Current version: 1.1.0

## Author

jlaswell

## License

Apache 2.0 - See LICENSE.txt for details
