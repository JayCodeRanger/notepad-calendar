# Notepad Calendar

A personal lined-notepad calendar and task tracker styled with italic typography, automatic task carry-forward, and task reminders.

## Features (v1.3)

- **Fixed-Width Monthly Calendar Grid:** Displays daily tasks, checkmarks, progress counts, and overdue highlights across a locked 7-column layout so long task titles never stretch or misalign columns.
- **Tasks, Descriptions & Reminders:** Add tasks with optional descriptions and reminder times, check them off with strike-through styling, edit, or delete.
- **Automatic Carry-Forward:** Unfinished tasks from past days carry forward onto Today with a pending day counter (`Pending for X days`) and remain visible/undoable when completed today.
- **Notification Reminders & Daily Check-In:** Supports optional per-task reminder times, a daily overdue check-in time in Settings, gentle chimes, in-app banners, and browser/service-worker notifications.
- **Multiple Tabs:** Organize separate lists or calendars with completion counters and sticky top tab navigation.
- **History & Backup:** Filter tasks by status (`All`, `Pending`, `Completed`) and export or import `.json` backups locally.
- **Offline Support (`sw.js`):** Caches app files via a service worker for faster loads and offline access.

## Storage & Privacy

All tasks, tabs, descriptions, reminder settings, and backups are stored locally in the browser using `localStorage` and local files.
