# Life OS Dashboard 2026 — Premium Interactive Web App

> Your all-in-one productivity system with a stunning dark-glass UI. Track tasks, habits, goals, finances, journal entries, meals, reading, and wellness — all in one beautiful dashboard.

## [Live Demo →](https://YOUR-USERNAME.github.io/life-os-dashboard/)

## Features

### Core Modules (9 interactive pages)
- **📋 Task Manager** — Add, complete, delete tasks with priorities, tags, and due dates
- **🎯 Goals & Vision** — Set targets, update progress, auto-calculating percentages with Chart.js bar charts
- **💪 Fitness Tracker** — Daily habit tracking with streaks, weekly completion chart, and 365-day heatmap
- **💰 Finance Hub** — Income/expense/savings tracking with donut chart and bar chart breakdowns
- **📝 Daily Journal** — Mood tracking (5 levels), daily prompts, highlights, mood trend line chart
- **🍽️ Meal Planner** — Plan meals by day with calorie tracking
- **📚 Reading List** — Track books/articles/courses with status and progress
- **💧 Water Tracker** — Daily intake with history log and streak tracking
- **🧘 Wellness Center** — Pomodoro timer, water tracker, mindfulness check-in

### Premium Features
- **🌙☀️ Light/Dark Mode** — Toggle between luxury dark glassmorphism and clean light theme
- **📊 Chart.js Visualizations** — 8 interactive charts across finance, goals, habits, journal, and review pages
- **📅 365-Day Streak Heatmap** — GitHub-style habit completion grid
- **📊 Weekly Review** — Auto-generated insights with radar chart life balance and smart contextual tips
- **💾 Data Export/Import** — Full JSON backup + CSV export for spreadsheets + one-click restore
- **📱 Responsive** — Works on desktop, tablet, and mobile
- **💾 LocalStorage** — All data persists between browser sessions

## Tech Stack

- Pure HTML + React (via CDN) — single file, zero build tools
- Chart.js 4.4 for all visualizations
- Google Fonts (Plus Jakarta Sans + DM Sans)
- CSS glassmorphism + CSS variables for theming
- LocalStorage for data persistence

## Setup

### Option A: GitHub Pages (free hosting)
1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Set source to **main** branch, root folder
4. Your site is live at `https://[username].github.io/life-os-dashboard/`

### Option B: Any web server
1. Upload `index.html` to any web hosting
2. That's it — it's a single file with zero dependencies

## Customization

Everything is in one `index.html` file. Edit:
- **Colors** — CSS variables in `:root` and `[data-theme="light"]`
- **Default data** — `defaultTasks`, `defaultGoals`, `defaultHabits`, etc.
- **Prompts** — Journal prompts array in `JournalPage` and `DashJournal`

## Bundle Pricing

| Tier | Contents | Price |
|------|----------|-------|
| Web App Only | This interactive HTML dashboard | $14–$24 |
| Notion Template Only | 7 databases, 10+ views | $19–$29 |
| **Premium Bundle** | **Both + source code** | **$29–$49** |

## License

Personal and commercial use permitted. Redistribution of source code is not permitted without modification.

---

Made with care • Life OS Dashboard 2026
