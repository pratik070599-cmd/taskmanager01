# TaskFlow Pro 2.0

Static HTML/CSS/JavaScript app. No dependencies, npm, or build required.

## Deploy
1. Create a GitHub repository (private is fine).
2. Extract the ZIP and upload its contents, including the public folder and vercel.json, to the repository root. Commit.
3. In Vercel, Add New Project, import the repository, leave root directory at repository root, select Other framework if prompted, and deploy. The configuration serves public/index.html.
4. Open the deployment URL.

## Features
- Task name, priority P1–P4, start date, due date, actual completion date, status, notes, reminders.
- Completion recorded automatically when marked Done; editable in task editor. Reopen clears completion. Start dates are manually assigned.
- Search, filtering, sorting, due and overdue dashboard, JSON backup and calendar export.
- Preloaded tasks from v1. Categories and percentage progress removed.

## Storage and reminders
Data is stored in browser localStorage, not GitHub or a server. Different devices, browsers and deployment URLs do not share data. Export a JSON backup from v1 and import it into v2 to transfer existing tasks. Old completion dates cannot be inferred and remain blank. Browser reminders require the app to be open and notification permission; calendar exports can be imported into a calendar for reminders when closed, subject to calendar settings.

## Local use
Open public/index.html or serve public with a local static web server.
