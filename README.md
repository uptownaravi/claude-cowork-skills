# cowork-skills

A collection of skills for [Claude Cowork](https://claude.ai) — Anthropic's desktop tool for automating file and task management.

Skills are installable `.skill` packages that give Claude specialised capabilities and domain knowledge for specific workflows.

---

## Skills

### [prompt-library-updater](./prompt-library-updater/)

Reads Instagram screenshot images of AI prompts and updates a structured Markdown prompt library — automatically. Extracts creator, date, prompt text, and placeholders. Categorises into sections. Deduplicates. Updates the Sources table.

**Install:** [`prompt-library-updater.skill`](./prompt-library-updater/prompt-library-updater.skill)

---

### [screenshot-to-knowledge](./screenshot-to-knowledge/)

Turns any folder of screenshots into a structured knowledge file. Works with meeting notes, research, competitor analysis, recipes, tutorials, UI mockups — anything. You specify where the screenshots are and where the output goes.

**Install:** [`screenshot-to-knowledge.skill`](./screenshot-to-knowledge/screenshot-to-knowledge.skill)

---

## Installing a skill

1. Download the `.skill` file for the skill you want
2. Open Claude Cowork
3. Drag the `.skill` file into the app — or go to **Settings → Skills → Install from file**
4. The skill will appear in Claude's available skills list
5. Trigger it naturally in conversation — no special syntax needed

---

## Building your own skills

Each skill is a folder with a `SKILL.md` file. The SKILL.md has:

```
---
name: your-skill-name
description: "When to trigger this skill. Be explicit — Claude uses this to decide whether to invoke the skill."
---

# Skill Title

Instructions for what Claude should do when this skill is activated...
```

Package it into a `.skill` file using the skill-creator skill (available in Cowork), or zip the folder and rename to `.skill`.

---

## Built by

[Harish Aravindan](https://uptownlabs.in) — building in public from India. Follow the build on [LinkedIn](https://linkedin.com/in/harisharavindan).
