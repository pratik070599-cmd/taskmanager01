# TaskFlow Pro 3.0

Static HTML/CSS/JavaScript app. No dependencies, npm, or build required.

## Update existing deployment
Replace public/index.html in your existing GitHub repository and commit. Vercel will redeploy if connected. The localStorage key remains unchanged, preserving tasks on the same browser and website URL. Export a backup first. Existing calendar events must be removed separately if no longer needed.

## Deploy
1. Create a GitHub repository (private is fine).
2. Extract the ZIP and upload its contents, including the public folder and vercel.json, to the repository root. Commit.
3. In Vercel, Add New Project, import the repository, leave root directory at repository root, select Other framework if prompted, and deploy. The configuration serves public/index.html.
4. Open the deployment URL.

## Features
- Task name, priority P1–P4, start date, due date, actual completion date, status, notes, reminders.
- Completion date is not shown in the editor. New tasks default to Not started. Click Complete in the task table to record the local current date automatically. Reopen clears completion. Editing completed tasks preserves their completion date. Start dates are manually assigned.
- Search, filtering, sorting, due and overdue dashboard, JSON backup and calendar export.
- Preloaded tasks from v1. Categories and percentage progress removed.

## Storage and reminders
Data is stored in browser localStorage, not GitHub or a server. Different devices, browsers and deployment URLs do not share data. Export a JSON backup from v1 and import it into v2 to transfer existing tasks. Old completion dates cannot be inferred and remain blank. Browser reminders require the app to be open and notification permission; calendar exports can be imported into a calendar for reminders when closed, subject to calendar settings.

## Local use
Open public/index.html or serve public with a local static web server.

## Version 4
- Done opens a completion date dialog defaulting to today; past dates are allowed from the start date onward. Cancel leaves the task unchanged.
- Download task list exports Excel-compatible UTF-8 CSV with inclusive From/To dates, selectable date basis and status. Any date is the default; undated tasks are excluded. Existing JSON backup remains available.
- Same localStorage key as V2/V3. Back up before replacing public/index.html.
