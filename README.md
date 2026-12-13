# Taskflow — Simple Task Manager

A small, responsive task manager built with plain HTML, CSS, and JavaScript.

## Features
- Create, edit, and delete tasks
- Mark tasks complete or reopen them
- Set low, medium, or high priority
- Optional due dates and overdue indicators
- Search, filter by status/priority, and sort
- Summary counts
- Saves tasks in the browser using `localStorage`

## Project structure

There are **no subdirectories**:

- `index.html` — the complete application (HTML, CSS, and JavaScript)
- `README.md` — setup and deployment instructions

## Run locally
Open `index.html` in a modern browser. No build step or package installation is needed.

## Deploy with GitHub and Vercel
1. Create a new repository on GitHub.
2. Upload `index.html` and `README.md` to the repository root (not inside a folder).
3. In Vercel, choose **Add New → Project** and import that GitHub repository.
4. Keep the project at the repository root. No framework preset or build command is required for this static HTML app. If Vercel asks for an output directory, use `.`.
5. Click **Deploy**. Vercel will provide a public URL.
6. Future commits pushed to the connected GitHub branch will trigger automatic deployments.

## Important data note
This starter app stores tasks in the current browser's `localStorage`. Data is local to that browser and device; it does not sync between devices or users. Clearing browser site data can remove saved tasks. For multi-device accounts and shared tasks, add a backend and database in a later version.
