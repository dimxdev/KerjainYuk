**English** | [Bahasa Indonesia](README.id.md)

# KerjainYuk

KerjainYuk is a lightweight task manager that runs in the browser. It is meant for people such as university students, school students, and workers who want to write a task down quickly and not miss its deadline. Active tasks are sorted automatically by the nearest deadline, so the most urgent one is always at the top.

There is no backend and no account: all data is stored in the browser's `localStorage`. The interface is in Indonesian. The app is also an installable PWA.

## Screenshots

<p align="center">
  <img src="docs/screenshots/kerjainyuk-1.webp" width="100%" alt="KerjainYuk" />
</p>
<p align="center">
  <img src="docs/screenshots/kerjainyuk-2.webp" width="49%" alt="KerjainYuk" />
  <img src="docs/screenshots/kerjainyuk-3.webp" width="49%" alt="KerjainYuk" />
</p>

## Features

- Dashboard of active tasks sorted by nearest deadline, with a countdown and a status badge (overdue, under 24 hours, under 3 days, normal).
- Add a task with a title, a category, and a deadline. The time is optional and defaults to 23:59.
- Edit, delete, and mark tasks as done.
- Automatic "missed" status: every time the app opens, tasks that are past their deadline are moved to the history as missed.
- History page that lists completed and missed tasks.
- Custom categories that can be added, renamed, and deleted (default categories: Kuliah and Keseharian). Each category gets its own color.
- Short statistics: number of active, completed, and missed tasks.
- A random motivational sentence on the dashboard.
- Light and dark theme, remembered between visits.
- Export and import of all data as a JSON file, and a "delete all data" action with confirmation.
- Responsive layout with a bottom navigation bar on small screens.
- PWA with offline caching and an update prompt, plus a "what's new" list per version.

## Tech stack

- React 19 and TypeScript
- Tailwind CSS 4
- React Router DOM 7
- React Context and custom hooks for state (no state library)
- `localStorage` for storage (keys prefixed with `kerjainyuk:`)
- Vite 8 with vite-plugin-pwa
- ESLint

## Project structure

```
src/
  components/   task, category, motivation, statistics, settings, shared
  contexts/     TasksContext, CategoriesContext, ThemeContext
  hooks/        useTasks, useCategories, useTheme, useMotivation
  pages/        Dashboard, AddTask, EditTask, Categories, History, Settings
  router/       route configuration
  services/     localStorageService
  types/        TypeScript types (Task, HistoryTask, Category, AppData)
  utils/        deadline, formatter, categoryColor, exportImport, motivation
  data/         changelog (app version and what's new)
```

## Getting started

Prerequisites: Node.js and npm.

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # type-check and production build
npm run preview   # preview the build
npm run lint      # ESLint
```

No automated tests are included.

## Context

A personal project, also made as a frontend portfolio piece.
