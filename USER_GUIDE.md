# LOTRO Epic Quest Tracker — User Guide

Welcome to the **LOTRO Epic Quest Tracker**. This lightweight web app helps you track your *Lord of the Rings Online* Epic Quest progress across multiple characters, directly in your browser.

---

## 1. Quick Start

1. Open the tracker URL in your browser (e.g., `https://dropped-packets.github.io/lotro-epic-trackr/`).
2. Your progress is automatically saved in your browser's **local storage**—no account or login is required.
3. Expand any **Volume** to see its Books/Chapters, then tick the checkbox next to each completed quest.

> **Tip:** Click any quest title to open its corresponding **LOTRO-Wiki** page in a new tab.

---

## 2. Managing Characters

Use the top toolbar to track as many alts as you like:

- **Switch Character:** Select a character from the dropdown menu.
- **Add Character (`+ Character`):** Enter a unique character name to create a fresh checklist.
- **Delete Character (`Delete`):** Removes the currently selected character and its saved progress (at least one character must remain).

Each character maintains an independent completion list.

---

## 3. Starting Paths & Filtering

LOTRO has two branching starting experiences for **Volume I (Books I–III)** before merging at **Book IV - Chasing Shadows**. Use the **Path** dropdown to tailor what you see:

| Filter Option | What It Shows |
| :--- | :--- |
| **Path: All (Both Starters)** | Shows *Before the Shadow*, *Shadows of Angmar*, and all shared/main quests. |
| **Before the Shadow** | Shows *Before the Shadow* (Books I–III) + all shared/main quests. |
| **Shadows of Angmar** | Shows *Shadows of Angmar* (Books I–III) + all shared/main quests. |
| **Shared / Main Only** | Hides both starter branches and shows only the converged main storyline. |

You can also use the **Filter books/chapters...** search box to quickly locate a specific volume, book, chapter, or keyword.

---

## 4. Tracking Progress & Epic Deeds

- **Overall Progress Bar:** Shows your completion count and percentage for the currently selected character and path filter.
- **Volume Counters:** Each volume header displays `Completed / Total` for that volume.
- **Epic Deeds Panel:** Automatically updates as you check off quests.
  - For **A Light from the Shadow**, completing *either* the *Before the Shadow* or *Shadows of Angmar* version of Books I–III counts toward completion.

---

## 5. Backing Up & Transferring Progress (Export / Import)

Because progress is stored locally in your browser, clearing site data or switching devices will not automatically carry your checklist over.

- **Export JSON:** Click **Export JSON** to download a backup file (`lotro-epic-progress.json`) containing all of your characters.
- **Import JSON:** Click **Import JSON** and select a previously exported `.json` file to restore your characters and progress.

---

## 6. Notes & Tips

- Some Volume I books display highlighted **notes** (for example, unlocking passage through *Rammas Deluon* or granting the key to *Carn Dûm*).
- If you see a **Failed to load `quest_data.json`** message, try a hard refresh (`Ctrl+Shift+R` / `Cmd+Shift+R`) or check that the site is being served over HTTP/HTTPS (not opened as a local `file://` path).