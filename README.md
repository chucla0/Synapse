# Synapse

A collaborative calendar where each agenda follows its own rules. Work, education, personal and shared agendas live in one place.

**[Open the demo](https://synapse-eight-brown.vercel.app/)**

![Synapse month view with sample data](https://izandelacruz.dev.ar/shots/synapse.webp)

> **Personal demo project.** Use test data only, and expect data to be deleted without notice. The backend runs on a free tier, so the first request after a period of inactivity can take up to a minute. There are no guarantees of availability or privacy.

## What it does

- **Work**: team events with an approval flow between chiefs and employees.
- **Education**: views for professors and students to manage exams and assignments.
- **Personal**: routines and appointments.
- **Collaborative**: events shared with other people.
- Sign-in with Google, and Google Calendar import.
- Notifications and updates in real time.

## Stack

| Part | Built with | Hosted on |
|---|---|---|
| Frontend | React, Vite | Vercel |
| Backend | Node.js, Express, Prisma, Socket.io | Render |
| Database | PostgreSQL | Neon |

## A problem I had to solve

Importing a whole Google Calendar took so long that the server answered with a 502 error. The import now runs in the background and the page shows its progress.

## Documentation

- [Architecture and design](./docs/architecture/README.md)
- [Data models](./docs/architecture/models.md)
- [API endpoints](./docs/api/endpoints.md)
- [Testing and CI/CD](./docs/architecture/testing.md)
- [Run it locally](./docs/deployment/development.md)
- [Deployment](./docs/deployment/README.md)

## Author

Izan de la Cruz, junior full stack developer.
[Portfolio](https://izandelacruz.dev.ar) · [LinkedIn](https://www.linkedin.com/in/iizancruzz/)

Released under the [MIT license](./LICENSE).
