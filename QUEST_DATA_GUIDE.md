# Updating `quest_data.json` — Maintainer Guide

All quest volumes, chapters, wiki links, notes, and Epic Deeds are stored in `quest_data.json`. Keeping this data separate from `index.html` makes updates easy without touching UI code.

---

## 1. File Structure Overview

`quest_data.json` has two top-level keys:

```json
{
  "volumes": [ ... ],
  "deeds": [ ... ]
}
```

---

## 2. Adding or Editing a Volume

Each entry inside `"volumes"` looks like this:

```json
{
  "id": "vol-1",
  "title": "Volume I - The Legacy of Angmar",
  "levels": "Levels 5–50",
  "quests": [
    {
      "id": "v1-b4",
      "branch": "shared",
      "title": "Book IV - Chasing Shadows",
      "url": "https://lotro-wiki.com/wiki/Category:Vol._I._Book_4_Quests",
      "desc": "From here the two starter experiences tie into each other.",
      "note": "Optional highlighted note shown beneath the description."
    }
  ]
}
```

### Field Reference
- **`id`** *(required, unique)*: Short identifier used internally by `localStorage` and Epic Deeds. **Never change an existing quest `id`**, or users will lose their checked state for that quest.
- **`branch`** *(optional)*:
  - `"bts"` — Exclusive to *Before the Shadow* starter path (shows a blue pill badge).
  - `"soa"` — Exclusive to *Shadows of Angmar* starter path (shows a purple pill badge).
  - `"shared"` *(default if omitted)* — Main/converged storyline shown under all starter filters.
- **`title`** *(required)*: Display title for the book/chapter.
- **`url`** *(required)*: Full link to the LOTRO-Wiki page.
- **`desc`** *(required)*: Short summary displayed under the title.
- **`note`** *(optional)*: Highlighted callout badge (e.g., gate keys, death walls, or special unlocks).

---

## 3. Adding or Editing Epic Deeds

Each entry inside `"deeds"` checks whether a character has completed every requirement token in `"req"`:

```json
{
  "name": "A Light from the Shadow",
  "req": [
    "v1-bts-b1|v1-soa-b1",
    "v1-bts-b2|v1-soa-b2",
    "v1-bts-b3|v1-soa-b3",
    "v1-b4"
  ]
}
```

### OR-Group Syntax (`|`)
Use a pipe (`|`) to allow **any one** of multiple quest IDs to satisfy a requirement slot. For example, `"v1-bts-b1|v1-soa-b1"` counts as complete if the player checks off either *Before the Shadow* Book I **or** *Shadows of Angmar* Book I.

---

## 4. Validate Before Committing

A single trailing comma or missing quote will break loading. Validate `quest_data.json` from the terminal before pushing:

```bash
# Option 1: jq (validates and pretty-prints check)
jq . quest_data.json > /dev/null

# Option 2: Python (built-in on most Linux systems)
python3 -m json.tool quest_data.json > /dev/null
```

If nothing prints (exit code `0`), your JSON is valid.

---

## 5. Recommended Workflow

1. Edit `quest_data.json` in an editor with JSON validation (e.g., VSCodium/VS Code, Kate, or `jq`).
2. Validate the file with one of the commands above.
3. Commit and push to GitHub:

```bash
git add quest_data.json
git commit -m "Update quest_data.json with new chapters"
git push
```