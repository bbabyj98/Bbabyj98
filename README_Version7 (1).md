# Hi — I'm KbabyJ98 👋

[![Status: WIP](https://img.shields.io/badge/status-WIP-yellow.svg)](https://github.com/bbabyj98/adhd-declutter-workbook)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)
[![Platform: Web / iOS](https://img.shields.io/badge/platform-Web%20%2F%20iOS-lightgrey.svg)](https://github.com/bbabyj98/adhd-declutter-workbook)

Hello — I'm KbabyJ98. I'm building a small, calm productivity app + printable workbook to support my ADHD decluttering journey. It helps break big tasks into tiny steps, uses timers and trackers for momentum, and exports printable workbooks so progress is easy to capture and share.

---

## Project name
My ADHD Decluttering Project

---

## Features (MVP)
- Checklists per project (rooms, categories, routines)
- Timers / focus sessions (Pomodoro-style)
- Trackers & simple progress metrics (completed tasks, streaks)
- Save and reuse templates for rooms/tasks
- Export sessions or full workbook as PDF / print-friendly view

---

## Demo / Screenshot
Add screenshots or short GIFs to help people see the flow. For now, the starter app includes a simple checklist + timer component to try locally.

---

## Quick start (web prototype)
1. Clone the repo and install:
   - node >= 16
   - npm or yarn
2. Install dependencies:
   - npm install
3. Start dev server:
   - npm run dev
4. Open http://localhost:5173

(See package.json for scripts and details.)

---

## Starter repo layout
- /index.html — app entry
- /package.json — scripts & deps
- /src
  - /main.jsx — mounts App
  - /App.jsx — basic routes / shell
  - /components/Checklist.jsx — simple checklist UI
  - /components/Timer.jsx — simple timer component
  - /index.css — minimal CSS
- /ios — (future) SwiftUI view(s) (ContentView.swift)
- README.md, LICENSE, ISSUES.md

---

## How to use this repo (dev notes)
- Early stage: localStorage is used for persistence so you can prototype without a backend.
- Exporting: the "Export" flow will provide a printer-friendly page or a generated PDF (via browser print-to-PDF).
- Mobile: start with a SwiftUI screen for iOS and consider React Native later for cross-platform parity.

---

## Design principles
- Minimal, calm UI with large touch targets (ADHD-friendly)
- Reduce decision fatigue: guided flows and templates
- Small wins and measurable progress (streaks / completed counts)
- Accessibility-first (contrast, keyboard navigation)

---

## Roadmap & issues
See ISSUES.md in the repo for a prioritized, actionable roadmap with small tasks you can open as issues.

---

## Collaboration
- Collaborators: maybe in the future — for now I'm focusing on learning & shipping the MVP.
- Want to help? Open an issue or make small PRs (UI tweaks, templates, accessibility fixes).

---

## Tech & learning goals
- Web frontend: React (Vite)
- Mobile: Swift (SwiftUI) for iOS; Java later for Android if needed
- Scripting / backend utilities: Python
- Optional: TypeScript when comfortable

---

## License
This project is licensed under the MIT License — see the LICENSE file. MIT is permissive and lets others reuse the code with minimal restrictions. It’s a common choice for personal projects and beginners.

---

## Contact
- GitHub: https://github.com/bbabyj98
- Email: keishawnnavanvalkenburg98@gmail.com

---

If you'd like, I can:
- Create the GitHub repo and push these files for you (tell me the repo owner/name).
- Scaffold a React Native starter instead of Swift if you prefer one codebase for mobile.
- Add GitHub Actions CI and a build badge.
- Generate the initial issues on GitHub for you.

I'm happy to update any wording, the project name, or the badges — tell me what you want changed and I’ll apply it.