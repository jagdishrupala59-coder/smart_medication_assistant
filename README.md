# Smart Medication Assistant

A full-stack medication tracking web application with authentication, smart reminders, adherence analytics, emergency information, and a Gemini-powered assistant.

## Tech Stack

- Frontend: HTML, CSS, JavaScript
- Backend: Node.js + Express
- Database: MySQL
- Charts: Chart.js via CDN

## Features

- Secure registration and login with hashed passwords
- Session-based authentication
- Medication CRUD with recurring schedules
- Smart reminders with pending, taken, missed, and skipped statuses
- Dashboard cards and adherence charts
- Search and filter tools for medications
- Emergency contact profile details
- Light and dark mode toggle
- AI chat assistant with Gemini integration
- Responsive glassmorphism-inspired interface

## Folder Structure

```text
smart-medication-assistant/
├── client/
│   ├── app.js
│   ├── index.html
│   └── styles.css
├── database/
│   └── schema.sql
├── server/
│   ├── middleware/
│   │   └── auth.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── chat.js
│   │   ├── dashboard.js
│   │   ├── medications.js
│   │   └── profile.js
│   ├── services/
│   │   └── reminderService.js
│   ├── db.js
│   └── index.js
├── .env.example
├── package.json
└── README.md
```

## Setup

1. Create the database and tables:

```sql
SOURCE database/schema.sql;
```

2. Copy `.env.example` to `.env` and update the values.

3. Install dependencies:

```bash
npm install
```

4. Start the server:

```bash
npm start
```

5. Open [http://localhost:5000](http://localhost:5000)

## Demo Login

- Email: `demo@example.com`
- Password: `password123`

## Gemini Chat Setup

- Add your API key in `.env` as `GEMINI_API_KEY`
- Optionally change `GEMINI_MODEL`
- The chat endpoint includes a safety disclaimer in the prompt

## Notes

- `express-session` uses the default memory store here for simplicity.
- For production, switch to a persistent session store such as MySQL or Redis.
- Reminder generation currently creates the next 7 days of reminders.
- The AI assistant is informational only and should not replace a doctor or pharmacist.
