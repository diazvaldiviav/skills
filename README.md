> **Note:** This repository contains Anthropic's implementation of skills for Claude. For information about the Agent Skills standard, see [agentskills.io](http://agentskills.io).

[![skills.sh](https://skills.sh/b/anthropics/skills)](https://skills.sh/anthropics/skills)

# Skills
Skills are folders of instructions, scripts, and resources that Claude loads dynamically to improve performance on specialized tasks. Skills teach Claude how to complete specific tasks in a repeatable way, whether that's creating documents with your company's brand guidelines, analyzing data using your organization's specific workflows, or automating personal tasks.

For more information, check out:
- [What are skills?](https://support.claude.com/en/articles/12512176-what-are-skills)
- [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [Equipping agents for the real world with Agent Skills](https://anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)

# About This Repository

This repository contains skills that demonstrate what's possible with Claude's skills system. These skills range from creative applications (art, music, design) to technical tasks (testing web apps, MCP server generation) to enterprise workflows (communications, branding, etc.).

Each skill is self-contained in its own folder with a `SKILL.md` file containing the instructions and metadata that Claude uses. Browse through these skills to get inspiration for your own skills or to understand different patterns and approaches.

This is a fork of [anthropics/skills](https://github.com/anthropics/skills). It keeps Anthropic's Apache 2.0 example skills and adds sixteen of my own, also Apache 2.0:

- **Flutter architecture** (14 skills, prefixed `flutter-`): feature-first structure, clean architecture layering, Bloc/Cubit and Riverpod state, repository and dependency injection patterns, Freezed immutable models, navigation, theming, responsive layout, typed local persistence, and dashboard / admin-portal UX.
- **Engineering roles** (2 skills): `scrum-master-planner` turns ideas, PRDs, or existing repositories into executable sprint plans with file-anchored tasks. `dotnet-software-architect` designs, structures, and reviews C#/.NET solutions.

Anthropic's document skills (`docx`, `pdf`, `pptx`, `xlsx`) are **not** included here. They are source-available rather than open source, so they are not redistributed from this fork — get them from [the upstream repository](https://github.com/anthropics/skills).

## Disclaimer

**These skills are provided for demonstration and educational purposes only.** While some of these capabilities may be available in Claude, the implementations and behaviors you receive from Claude may differ from what is shown in these skills. These skills are meant to illustrate patterns and possibilities. Always test skills thoroughly in your own environment before relying on them for critical tasks.

# Skill Sets
- [./skills](./skills): Skill examples for Creative & Design, Development & Technical, and Enterprise & Communication, plus the Flutter architecture and engineering role skills
- [./spec](./spec): The Agent Skills specification
- [./template](./template): Skill template

# Try in Claude Code, Claude.ai, and the API

## Claude Code
You can register this repository as a Claude Code Plugin marketplace by running the following command in Claude Code:
```
/plugin marketplace add diazvaldiviav/skills
```

Then, to install a specific set of skills:
1. Select `Browse and install plugins`
2. Select `diazvaldiviav-skills`
3. Select the plugin you want
4. Select `Install now`

Alternatively, directly install a Plugin via:
```
/plugin install flutter-architecture-skills@diazvaldiviav-skills
/plugin install engineering-role-skills@diazvaldiviav-skills
/plugin install example-skills@diazvaldiviav-skills
```

After installing the plugin, you can use the skill by just mentioning it. For instance, if you install the `engineering-role-skills` plugin, you can ask Claude Code to do something like: "Design the solution structure for a .NET invoicing system."

## Claude.ai

These example skills are all already available to paid plans in Claude.ai. 

To use any skill from this repository or upload custom skills, follow the instructions in [Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude#h_a4222fa77b).

## Claude API

You can use Anthropic's pre-built skills, and upload custom skills, via the Claude API. See the [Skills API Quickstart](https://docs.claude.com/en/api/skills-guide#creating-a-skill) for more.

# Creating a Basic Skill

Skills are simple to create - just a folder with a `SKILL.md` file containing YAML frontmatter and instructions. You can use the **template-skill** in this repository as a starting point:

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---

# My Skill Name

[Add your instructions here that Claude will follow when this skill is active]

## Examples
- Example usage 1
- Example usage 2

## Guidelines
- Guideline 1
- Guideline 2
```

The frontmatter requires only two fields:
- `name` - A unique identifier for your skill (lowercase, hyphens for spaces)
- `description` - A complete description of what the skill does and when to use it

The markdown content below contains the instructions, examples, and guidelines that Claude will follow. For more details, see [How to create custom skills](https://support.claude.com/en/articles/12512198-creating-custom-skills).

# Partner Skills

Skills are a great way to teach Claude how to get better at using specific pieces of software. As we see awesome example skills from partners, we may highlight some of them here:

- **Notion** - [Notion Skills for Claude](https://www.notion.so/notiondevs/Notion-Skills-for-Claude-28da4445d27180c7af1df7d8615723d0)
