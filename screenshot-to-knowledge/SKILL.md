---
name: screenshot-to-knowledge
description: "Extracts content from screenshot images and builds or updates a structured knowledge file. ALWAYS use this skill when the user says they have screenshots they want turned into notes, a knowledge base, a reference file, or any structured document — and they specify (a) where the screenshots are and (b) where the output should go. Trigger phrases: 'turn my screenshots into notes', 'extract content from screenshots into a file', 'build a reference from my screenshots', 'I have screenshots of X, create a knowledge doc', 'process screenshots and save to', 'screenshots to markdown', 'catalogue my screenshots'. This skill handles ANY screenshot content: meeting notes, research, product comparisons, recipes, tutorials, competitor analysis, social media posts, documentation, code snippets, UI mockups, and more. It figures out what's in the screenshots, infers the right structure, and writes a well-organized output file."
---

# Screenshot to Knowledge

This skill processes a folder of screenshots and builds or updates a structured knowledge file. It works for any content type — the user tells you where the screenshots are and where to save the output.

## Step 1 — Understand the task

Before reading any screenshots, confirm you have two things:

1. **Screenshots path** — the folder containing the images (`.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`)
2. **Output file path** — the target file to create or update (typically `.md`, but could be `.txt` or other plain text format)

If the user hasn't specified either, ask before proceeding. If they've only given one, infer the other sensibly (e.g. if given the screenshots folder, suggest creating an output file in the same parent directory with a descriptive name).

Also note any **extraction hints** the user gave — e.g. "these are meeting notes", "focus on the prompts", "extract just the pricing data". If no hint was given, infer from the screenshot content itself.

## Step 2 — Check the output file

If the output file already exists, read it before processing any screenshots:

- What **sections or structure** does it use?
- What **formatting conventions** are in place (headers, bullet points, tables, code blocks)?
- What content is already there? (to avoid duplicates)
- Does it have a **count or last-updated line** to update?

If the output file doesn't exist yet, you'll create it fresh with a structure that fits the content.

## Step 3 — Scan the screenshots folder

List all image files in the folder. Note:
- Total count
- Any obvious groupings (filename prefixes, date ranges, numbered sequences)
- Whether files look like a batch (e.g. `batch-1-001.jpg`) or a mixed collection

## Step 4 — Read and extract from each screenshot

Read each image file. For each one, extract whatever is relevant based on the content type:

| Content signal | What to extract |
|---|---|
| Social media post | Creator handle, date, full post text, key ideas |
| Meeting / whiteboard | Topic, decisions, action items, attendees if visible |
| Tutorial / how-to | Steps, tool names, commands, tips |
| Product / competitor | Product name, features, pricing, positioning |
| Recipe | Ingredients, quantities, steps |
| Code / terminal | Language, exact code, context |
| Research / article | Source, key facts, quotes, data points |
| UI / mockup | Screen name, elements, flows, annotations |
| Document / form | Field names and values, structure |
| Mixed / unclear | Describe what's visible; extract anything useful |

**Deduplication:** If the output file already exists, skip content that's already captured there. Flag skipped items in your summary.

**Unreadable images:** If a screenshot is too blurry, cropped, or otherwise unextractable, note it in your summary — don't silently skip it.

## Step 5 — Determine structure

Choose the right output structure for the extracted content:

- **If the output file exists** — follow its existing structure exactly. Insert new content into the most appropriate existing sections. Only add new sections if the content is clearly distinct from anything already there.
- **If creating a new file** — design a clean structure based on the content:
  - Use `## Section Title` for top-level groupings
  - Use `### Item Title` for individual entries
  - Use tables for comparative data (products, pricing, features)
  - Use numbered lists for steps/sequences
  - Use code blocks for code, commands, or structured data
  - Add a `## Sources` section at the end if attributable sources exist
  - Add a metadata line at the very end: `*Last updated: [Date] — [N] screenshots processed.*`

## Step 6 — Write the output

Write the complete updated file to the output path.

When inserting into an existing file:
- Preserve all existing content exactly
- Add new sections at the end (before Sources/metadata if present)
- Update the last-updated line and screenshot count if one exists
- Don't reformat or reorganize existing content

When creating a new file:
- Start with a `# Title` based on the content theme
- Add a one-line description of what this file contains
- Build the section structure from your extraction
- End with Sources and the metadata line

## Step 7 — Report to the user

Before or while writing, tell the user:

- How many screenshots were processed
- How many new items were extracted (and how many were duplicates/skipped)
- Which sections were created or updated
- Any screenshots that were unclear, unreadable, or skipped with a reason
- The output file path

Keep this summary concise — one short paragraph or a few lines.
