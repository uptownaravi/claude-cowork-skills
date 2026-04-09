# prompt-library-updater

A [Claude Cowork](https://claude.ai) skill that reads Instagram screenshot images of AI prompts and updates a structured Markdown prompt library — automatically.

Drop in a batch of screenshots. The skill reads them, extracts prompts, categorises them into the right sections, deduplicates against what's already in your library, and writes the updated file.

---

## What it does

- Reads `.jpg`, `.jpeg`, `.png`, `.webp` image files from a screenshots folder
- Extracts creator handle, post date, prompt title, and full prompt text from each screenshot
- Maps each prompt to the most appropriate section in your existing library
- Creates new sections when content is genuinely distinct from anything already there
- Skips duplicates — won't add the same prompt twice
- Updates the Sources table and last-updated metadata line
- Reports what was added, what was skipped, and any images it couldn't parse

---

## Setup

### 1. Install the skill

Download [`prompt-library-updater.skill`](./prompt-library-updater.skill) and install it in Claude Cowork by dragging the `.skill` file into the app, or via **Settings → Skills → Install from file**.

### 2. Create your prompt library

The skill expects a Markdown file structured like this:

```markdown
# My Prompt Library

## Table of Contents
1. [Section One](#1-section-one)
2. [Section Two](#2-section-two)

---

## 1. Section One

*Source: @handle — Month Day, Year*

### Prompt Title
*"Full prompt text here. Use [PLACEHOLDERS] for customizable parts."*

---

## Sources

| Creator | Handle | Focus |
|---|---|---|
| Creator Name | @handle | What they post about |

*Last updated: Month Day, Year — N screenshots catalogued.*
```

You can start with an empty file and let the skill build the structure, or use an existing library and let it extend it.

### 3. Create a screenshots folder

Put your Instagram screenshot images in a folder. The skill looks for a `screenshots/` folder in the same directory as your library file by default, but you can point it anywhere.

---

## Usage

Once the skill is installed, trigger it naturally:

> *"Update my prompt library from the screenshots in my screenshots folder"*

> *"Add the new screenshots to promtpLibrary.md"*

> *"Process the screenshots in /path/to/folder and update my library"*

Claude will find the screenshots, extract the prompts, and update your file.

---

## Prompt library format conventions

The skill follows these formatting rules when writing content:

**Section header:**
```markdown
## N. Section Title

*Source: @handle — Month Day, Year*
```

**Individual prompt:**
```markdown
### Prompt Title
*"Full prompt text with [PLACEHOLDERS] preserved exactly."*
```

**Multiple prompts in a section (numbered):**
```markdown
### 1. First Prompt
*"..."*

### 2. Second Prompt
*"..."*
```

---

## What kinds of screenshots work

The skill is designed for Instagram carousel posts from AI prompt creators. It handles:

- Single-slide posts with one prompt
- Multi-slide carousels (tracks slide position like "3/8")
- Reference guides with multiple prompts per slide
- Posts with placeholders like `[YOUR BRAND]`, `{{URL}}`, `[LIST 3]`

It skips screenshots that aren't AI prompts (font showcases, receipts, app news, etc.) and notes them in the summary.

---

## Want a more general version?

If you want to extract content from screenshots into *any* knowledge file — not just an AI prompt library — check out the companion skill:

**[screenshot-to-knowledge](../screenshot-to-knowledge/)** — works with meeting notes, research, competitor analysis, recipes, tutorials, or any screenshot content. You specify the screenshots folder and the output file; the skill figures out the structure.

---

## Files

```
prompt-library-updater/
├── SKILL.md                    # Skill instructions (the core logic)
├── prompt-library-updater.skill # Installable skill package
├── evals/
│   ├── evals.json              # Correctness eval test cases
│   └── trigger_evals.json      # Trigger accuracy eval queries
└── README.md                   # This file
```

---

## Built by

[Harish Aravindan](https://uptownlabs.in) — building in public from India.

The prompt library this skill manages has grown to 21 sections and 170+ screenshots catalogued from creators including @godofprompt, @artificialzone, @getintoai, @kekoamac, and more.

---

## License

MIT — use it, modify it, build on it.
