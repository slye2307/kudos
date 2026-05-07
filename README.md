# Kudos App

An internal web app for giving kudos to colleagues.

## Features

- Select a colleague from a list to give kudos to.
- Write a short appreciation message.
- Submit the kudos.
- View recent kudos on the dashboard.

## Getting Started

First, run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the dashboard.

## API

- GET /api/users: Get list of users.
- GET /api/kudos: Get recent kudos.
- POST /api/kudos: Submit a new kudo (body: {from, to, message}).

## Tech Stack

- Next.js
- TypeScript
- Tailwind CSS
