# TaskMaster: Productivity & Management App

A personal productivity app built with React. Plan tasks, focus with a Pomodoro timer, and set reminders, all in the browser.

**Live demo:** [productivit-management-app.vercel.app](https://productivit-management-app.vercel.app)

## Features

- **Tasks**: add tasks with a due date and priority (low / medium / high), mark them done, and see today's tasks.
- **Dashboard**: total, completed and pending tasks with a progress percentage.
- **Pomodoro timer**: 25-minute focus sessions with breaks and browser notifications.
- **Reminders**: timed reminders that trigger a desktop notification.
- **Pages**: home, services, blog, about, and a demo login / sign-up.

Data (tasks, reminders and the demo accounts) is saved in the browser's `localStorage`. There is no server, so the login is only a demo: don't use a real password.

## Tech stack

React 19 · Vite 6 · React Router 7 · Lucide icons · plain CSS

## Run locally

```bash
cd Productivit_Management_App
npm install
npm run dev
```

Then open the URL Vite prints (usually http://localhost:5173). Build for production with `npm run build`.

## License

MIT, see [LICENSE](LICENSE).
