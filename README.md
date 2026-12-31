# LOTRO Epic Quest Tracker

A lightweight, browser-based checklist for tracking your *Lord of the Rings Online* Epic Quest progress across multiple characters—with full support for branching starting paths (*Before the Shadow* vs. *Shadows of Angmar*) and automatic Epic Deed tracking.

**Live Tracker:** [https://dropped-packets.github.io/lotro-epic-trackr/](https://dropped-packets.github.io/lotro-epic-trackr/)

---

## Features

- **Multi-Character Tracking:** Add, switch between, and delete characters with independent progress saved locally in your browser (`localStorage`).
- **Branching Starter Paths:** Filter between *Before the Shadow*, *Shadows of Angmar*, *Shared / Main Only*, or *All (Both Starters)* for Volume I (Books I–III).
- **Automatic Epic Deeds:** Evaluates deed completion automatically, including OR-group support (completing *either* starter Book I–III counts toward *A Light from the Shadow*).
- **Quick Search & Wiki Links:** Filter volumes/chapters in real time and click any quest title to open its LOTRO-Wiki page.
- **Export / Import Backups:** Download your progress as JSON and restore it on another browser or device.
- **Data-Driven Design:** Quest data lives in `quest_data.json`, separate from the UI code in `index.html`.

---

## Documentation

- **[User Guide (`USER_GUIDE.md`)](USER_GUIDE.md)** — How to track quests, manage characters, filter starting paths, and back up your progress.
- **[Quest Data Maintenance Guide (`QUEST_DATA_GUIDE.md`)](QUEST_DATA_GUIDE.md)** — How to add or edit volumes, chapters, branches, notes, and Epic Deeds in `quest_data.json`.

---

## Repository Structure

```text
.
├── index.html            # Single-page web app (UI, filtering, localStorage state)
├── quest_data.json       # Externalized Volumes, Books/Chapters, notes, and Epic Deeds
├── USER_GUIDE.md         # End-user guide for the tracker
├── QUEST_DATA_GUIDE.md   # Maintainer guide for updating quest_data.json
├── Epic_Quests.md        # Source reference notes
└── README.md             # Project overview
```

---

## Running Locally

Because `index.html` fetches `./quest_data.json`, serve the folder over HTTP rather than opening the file directly via `file://`:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.