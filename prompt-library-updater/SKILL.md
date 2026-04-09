---
name: prompt-library-updater
description: "Updates a Markdown prompt library file from Instagram screenshot images. ALWAYS use this skill when the user wants to add AI prompt screenshots to their library — any phrasing like 'update my prompt library', 'add these screenshots to the library', 'catalogue my AI prompt screenshots', 'process my new screenshots', 'update promtpLibrary.md', or 'I saved some Instagram screenshots of prompts'. Also trigger when the user mentions having a folder of social media screenshots from creators like @godofprompt, @artificialzone, @getintoai, or similar and wants them organized into a reference document. Do NOT wait for the user to explicitly say 'use the prompt library skill' — if they have saved AI prompt screenshots and want them added to any kind of prompt collection file, this skill handles it. The workflow: read image files, extract creator handles and prompt content, categorize into sections, deduplicate, and write the updated Markdown file."
---

# Prompt Library Updater

This skill processes Instagram screenshot images of AI prompts and updates a Markdown prompt library file. It handles the entire workflow from reading images to writing the updated file.

## Locate the files

**Prompt library file:** Look in the user's workspace for a Markdown file that serves as a prompt library. Common names: `promtpLibrary.md`, `promptLibrary.md`, `prompt-library.md`, or any `.md` file mentioning "prompt" or "library". If the user specifies a path, use that.

**Screenshots folder:** Look for a `screenshots/` subfolder in the workspace. The user may also specify a path explicitly. Find all image files (`.jpg`, `.jpeg`, `.png`, `.webp`).

If you can't find either file, ask the user to confirm the paths before proceeding.

## Read the existing library

Before processing any screenshots, read the full prompt library to understand:

- The **sections** that exist (numbered `## 1.`, `## 2.`, etc.) and what topics they cover
- The **creators already credited** in the Sources table at the bottom
- The **screenshot count and last-updated date** in the final line
- The **formatting conventions** in use throughout

This context is essential for placing new content correctly and avoiding duplicates.

## Read and extract from each screenshot

Read each screenshot image file. For each one, extract:

| Field | What to look for |
|---|---|
| **Creator handle** | Instagram username in the post header (e.g., `@godofprompt`) |
| **Post date** | Timestamp in the Instagram UI ("14 hours ago", "5 days ago", etc.) — convert relative dates to approximate calendar dates based on today |
| **Slide position** | Indicator like "2/6" or "4/10" in the corner — important for understanding series |
| **Prompt title** | Bold heading or numbered item in the slide content |
| **Full prompt text** | The complete prompt, including all bullet points and placeholders like `[YOUR BRAND]` |
| **Topic/category** | What area of AI usage this prompt covers |

Some screenshots will have multiple prompts (e.g., a reference guide or list post). Extract all of them.

**Deduplication:** Before adding any prompt, check whether its title or distinctive phrasing already exists in the library. Skip anything already present.

## Map content to sections

Match each extracted prompt to the most appropriate existing section. When the library already has well-established sections, strongly prefer fitting content into one of them over creating a new section. Only create a new section if the topic is clearly distinct from all existing ones.

Use the existing section titles as your guide — topics covered in the current version include: advanced prompting techniques, persona engineering, side hustle & business, business strategy & finance, SEO & local marketing, content & social media, YouTube & video, AI image generation, web design & Figma, design & branding, Claude Code & agentic AI, productivity & personal development, frontend & React development, agentic AI architecture, flight & travel hacking, and Claude Cowork brand building.

When a screenshot contains a mix of content from different topics (e.g., a reference guide covering many areas), add it to the section whose content is most prominent or where it adds the most unique value.

## Formatting conventions

Maintain the exact formatting patterns used throughout the file:

**Section header + source attribution:**
```markdown
## N. Section Title

*Source: @handle, @handle2 — Month Day & Day, Year*
```

**Individual prompt entry:**
```markdown
### Descriptive Title
*"Full prompt text. Use [PLACEHOLDERS] for customizable parts just as they appear in the screenshot."*
```

**Numbered prompts within a section:**
```markdown
### 1. First Prompt Title
*"Prompt text..."*

### 2. Second Prompt Title
*"Prompt text..."*
```

**Multi-paragraph prompts** (when the prompt has distinct sections like Brand Information, Task, Output):
Break across paragraphs using blank lines within the italic block, or use a prose description followed by the key prompt structure. Look at existing multi-paragraph entries in the file for the pattern.

**Preserve placeholders exactly** as they appear: `[YOUR BRAND NAME]`, `{{URL}}`, `[LIST 3]`, etc.

## Update the library

After categorizing all new prompts:

1. **Insert** new prompts into their target sections. Place them after existing prompts in that section, keeping related content grouped.

2. **Add a new section** at the end (before the Sources table) if genuinely needed, with a new sequential number. Update the Table of Contents to include it.

3. **Update the Sources table** — add any new creator handles not already listed:
```markdown
| New Creator Name | @handle | Brief focus description |
```

4. **Update the last line** with today's date and the new total screenshot count (increment by the number of screenshots processed):
```
*Last updated: Month Day, Year — N screenshots catalogued.*
```

## Communicate clearly

Before writing the file, briefly tell the user:

- How many screenshots were processed
- How many new prompts were found (and how many were duplicates/skipped)
- Which sections were updated
- Any screenshots that were unclear or couldn't be fully extracted

Then write the updated file.
