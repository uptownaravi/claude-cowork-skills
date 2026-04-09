# screenshot-to-knowledge

A [Claude Cowork](https://claude.ai) skill that turns any folder of screenshots into a structured knowledge file.

You tell it where the screenshots are and where to save the output. It handles the rest.

---

## What it does

- Works with **any screenshot content** — meeting notes, research, competitor pricing, recipes, tutorials, UI mockups, social media posts, code snippets, documentation
- Reads all image files (`.jpg`, `.jpeg`, `.png`, `.webp`) from a folder you specify
- Extracts whatever is relevant from each image (text, structure, data, steps)
- Builds a well-organised Markdown file, or extends an existing one
- Follows the existing file's formatting conventions if updating
- Deduplicates — skips content already captured
- Reports what was extracted, what was skipped, and any unreadable images

---

## Setup

Download [`screenshot-to-knowledge.skill`](./screenshot-to-knowledge.skill) and install it in Claude Cowork by dragging the `.skill` file into the app, or via **Settings → Skills → Install from file**.

---

## Usage

Trigger it by telling Claude where your screenshots are and where you want the output:

> *"I have a folder of screenshots from our product research session — turn them into notes at ~/research/notes.md"*

> *"Process the screenshots in /downloads/meeting-jan-15/ and save a summary to meeting-notes.md"*

> *"I screenshotted competitor pricing pages — extract the data into a comparison doc"*

> *"I saved whiteboard photos from our planning session — build a structured doc from them"*

You can also give extraction hints:

> *"...focus on the pricing data"*

> *"...these are step-by-step tutorials, extract the steps"*

> *"...just pull out the action items"*

---

## What gets extracted

The skill adapts to whatever's in the screenshots:

| Content type | What gets extracted |
|---|---|
| Social media posts | Creator, date, full post text, key ideas |
| Meeting / whiteboard | Topic, decisions, action items |
| Tutorial / how-to | Steps, tool names, commands, tips |
| Product / competitor | Features, pricing, positioning |
| Recipes | Ingredients, quantities, steps |
| Code / terminal | Language, exact code, context |
| Research / article | Source, key facts, quotes, data |
| UI mockups | Screen name, elements, flows, annotations |
| Documents / forms | Fields, values, structure |

---

## Output format

If the output file **already exists**, the skill:
- Reads the existing structure and follows its formatting conventions exactly
- Inserts new content into the most appropriate sections
- Only adds new sections for genuinely distinct content
- Updates the last-updated line if one is present

If the output file **doesn't exist yet**, the skill creates:
```markdown
# [Title based on content theme]

[One-line description]

## Section One

### Item Title
Content...

## Sources
| Source | Notes |
|---|---|

*Last updated: [Date] — [N] screenshots processed.*
```

---

## Companion skill

If you specifically want to manage an **AI prompt library** from Instagram screenshots, the more specialised skill handles that workflow end-to-end:

**[prompt-library-updater](../prompt-library-updater/)** — knows Instagram carousel format, prompt categorisation, the Sources table convention, and creator attribution.

---

## Files

```
screenshot-to-knowledge/
├── SKILL.md                        # Skill instructions (the core logic)
├── screenshot-to-knowledge.skill   # Installable skill package
├── evals.json                      # Correctness eval test cases
├── trigger_evals.json              # Trigger accuracy eval queries
└── README.md                       # This file
```

---

## Built by

[Harish Aravindan](https://uptownlabs.in) — building in public from India.

---

## License

MIT — use it, modify it, build on it.
