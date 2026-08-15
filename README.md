# Study Flow

Build a polished, professional Student Task Manager web app — a portfolio-quality productivity dashboard for college students to manage academic and personal tasks.

## Design Direction

Modern academic productivity dashboard. Clean, spacious, professional — not a generic AI-app template. Reference feel: Linear meets Notion.

Colors:

- Primary: #2563EB (blue), secondary accent #4F46E5 (indigo)

- Background: #F8FAFC, Surface/cards: #FFFFFF

- Text: #111827, Muted text: #64748B

- Success: #16A34A, Warning: #D97706, Danger: #DC2626

Typography: Inter or similar clean sans-serif. Use only 2-3 font weights (regular, medium, semibold).

Style rules: rounded-xl cards, subtle shadows (no heavy drop shadows), no gradients, no oversized hero elements. Small, purposeful micro-interactions on hover/click (button presses, card hover lift, smooth transitions ~150-200ms). Generous whitespace over dense layouts.

## Layout

- Desktop: fixed left sidebar (nav) + top header + main content area

- Mobile (down to 360px): sidebar collapses into a slide-out drawer, triggered by a hamburger icon in the header

- Header: app logo/name (left), search input (center, filters tasks live as you type), theme toggle (light/dark), and a primary "Add Task" button (right)

- Sidebar: nav links — Dashboard, All Tasks, Pending, Completed, Categories. Active route must have a clear visual state (background fill or left border accent)

## Dashboard Page

- 4 stat cards in a row (stack on mobile): Total Tasks, Pending, Completed, Overdue — each with an icon and count

- Completion progress bar or ring showing % of tasks completed

- "Upcoming / Overdue" section highlighting tasks due soon or overdue (overdue = dueDate before today AND status ≠ Completed), overdue items styled with the danger color

- Main task list below, using the Task Card component

## Task Card Component

Each card shows: title, short description (truncated), category badge, priority badge (color-coded: LOW=muted, MEDIUM=warning, HIGH=danger), due date, a completion checkbox/toggle, an edit icon button, and a delete icon button. Completed tasks show a strikethrough title and muted styling.

## Create / Edit Task

Open in a side drawer (slide in from the right), not a full modal takeover. Fields: Title (required, 3-100 chars), Description (optional, textarea), Category (dropdown, editable/creatable), Priority (LOW/MEDIUM/HIGH select), Status (TODO/IN_PROGRESS/COMPLETED select), Due Date (date picker). Disable the Save button while submitting and show a loading spinner on it. Show inline validation errors under each invalid field.

## Search & Filters

- Search bar filters by title/description, live, no page reload

- Filter controls for Status, Priority, and Category — combinable with search and each other

- Show an active filter count/chips row with a "clear all" option

## Empty States

When there are no tasks (or no results after filtering), show a clean centered icon + message + a call-to-action button ("Create your first task" / "Clear filters").

## Feedback & States

- Toast notifications (top-right, auto-dismiss) for create/update/delete/complete success and for errors

- Confirmation dialog before deleting a task

- Loading skeletons for the task list and stat cards on initial load

- Graceful error state if data fetching fails, with a retry button

## Data Model (use this exact shape in your mock/local state)

```ts

interface Task {

  id: string;

  title: string;

  description: string;

  category: string;

  priority: "LOW" | "MEDIUM" | "HIGH";

  status: "TODO" | "IN_PROGRESS" | "COMPLETED";

  dueDate: string; // ISO date

  createdAt: string;

  updatedAt: string;

}

```

## Initial State

Seed the app with 5 realistic demo tasks on load (mixed priorities, statuses, and due dates — include at least one overdue task) so the dashboard never looks empty.

## Architecture Notes for Lovable

- Keep all data access in a single `lib/api.ts` file with functions like `getTasks()`, `createTask()`, `updateTask()`, `deleteTask()`, `completeTask()`, `getStats()` — implement these against local React state for now, structured so they can later be swapped for real fetch calls to a REST backend at endpoints like `/api/tasks`, `/api/tasks/{id}`, `/api/tasks/{id}/complete`, `/api/tasks/stats`

- Keep task list state, filters, and search text in a shared state layer (Context or a simple store) so Dashboard, All Tasks, Pending, and Completed pages all read from the same source

- Fully responsive from 360px mobile width up through desktop

- Accessible: proper labels on all form inputs, visible keyboard focus states, semantic HTML

Priority order: get the full create → view → edit → complete → delete loop working end-to-end first, then polish (theme toggle, animations, empty states) — don't leave any screen half-built.  and i gave you there pdf alredy how to make just gave me proper appliation

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/81d2251a-a2ad-4333-baf0-83306e76fc85).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
