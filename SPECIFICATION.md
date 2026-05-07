# Kudos Feature Specification

## Overview

The Kudos feature allows users in the internal web app to give appreciation to their colleagues by submitting short messages of recognition. These kudos are displayed on a public feed on the main dashboard.

## Requirements

### Functional Requirements

1. **User Selection**: Users can select a recipient from a predefined list of colleagues.
2. **Message Input**: Users can write a short message of appreciation (e.g., up to 500 characters).
3. **Submission**: Users can submit the kudos, which saves it to the system.
4. **Public Feed**: The main dashboard displays a list of recently submitted kudos, showing the sender, recipient, message, and timestamp.
5. **Data Persistence**: Kudos are stored persistently (e.g., in a database or file).

### Non-Functional Requirements

- Responsive design for web.
- Simple, intuitive UI.
- No authentication required for this feature (assume users are internal).

## Design

### Architecture

- Frontend: Next.js with React, TypeScript, Tailwind CSS.
- Backend: Next.js API routes for data handling.
- Data Storage: JSON files for simplicity (kudos.json, users.json).

### Components

- **KudosForm**: Form with select for recipient, textarea for message, submit button.
- **KudosFeed**: List component displaying recent kudos.
- **Dashboard**: Main page combining form and feed.

### API Endpoints

- GET /api/users: Returns list of users.
- GET /api/kudos: Returns recent kudos (last 10).
- POST /api/kudos: Accepts {from, to, message}, adds to storage.

### UI Description

- **Dashboard Page**: 
  - Top section: Form to give kudos (select from, select to, textarea for message, submit button).
  - Bottom section: Feed of recent kudos, each showing "From gave kudos to To: Message" with timestamp.

### Data Models

- **User**: string (name)
- **Kudo**: { from: string, to: string, message: string, date: string }