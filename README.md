# Campus Desk

A simple student productivity app that keeps **attendance, spending and deadlines** in one place. It is a pure frontend project (HTML, CSS and vanilla JavaScript) with no backend. All data is saved in your browser using `localStorage`.

**Live demo:** _add your link here after deploying_

<!-- Add a screenshot: put an image in the repo, e.g. screenshot.png, then uncomment -->
<!-- ![Campus Desk screenshot](screenshot.png) -->

## Features

### Attendance and bunk manager
- Add subjects with their class days and a minimum attendance percentage
- Mark today's classes as present or absent with one click
- Log past classes you forgot to mark
- Shows your current percentage and tells you how many classes you can still skip, or how many you must attend in a row to get back to the minimum

### Expense tracker
- Log expenses with amount, category, date and an optional note
- Monthly total with a category-wise breakdown
- Pick any month to review past spending

### Task board
- Kanban board with three columns: To do, In progress, Done
- Deadlines, with overdue tasks highlighted
- Subtasks with checkboxes and a progress bar on each task

### Extras
- Light and dark theme (follows your device, with a manual toggle)
- Responsive layout that works on phones
- Accessible tabs and keyboard-friendly controls

## Tech stack

- HTML5
- CSS3 (custom properties for theming, Grid and Flexbox)
- Vanilla JavaScript (no frameworks or libraries)
- `localStorage` for data persistence
- Google Fonts (Bricolage Grotesque)

## Project structure

```
campus-desk/
├── index.html   # page structure and the three tabs
├── style.css    # theme colours, layout and component styles
└── script.js    # app logic, rendering and localStorage "database"
```

## Run locally

No install or build step is needed.

1. Clone the repo
   ```bash
   git clone https://github.com/aayusheechaudhary/campusdesk.git
   cd campusdesk
   ```
2. Open `index.html` in your browser, or use the **Live Server** extension in VS Code (right-click `index.html` → Open with Live Server).

## How data is stored

`script.js` has a small `api()` function that handles all reads and writes against `localStorage`. The rest of the code calls it like a normal API, so it could be pointed back at a real server later with minimal changes.

Because storage is local:
- Data stays on your own device and browser
- Clearing site data deletes it
- Data does not sync between devices

## History

Campus Desk started as a full-stack app (Express and SQLite). It was later converted into a static frontend app so it can be hosted for free and used without a server.

## Author

**Aayushee Chaudhary**
B.Tech CSE (AI), IIIT Lucknow