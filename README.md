# MEETFIT

A social fitness web application that connects fitness enthusiasts for collaborative workouts. Users can create and discover fitness activities, join workout sessions, chat in real time, and get reminders — all in one place.

## Features

- **Activity Management** — create, discover, and join fitness activities with location-based discovery
- **Real-Time Chat** — persistent group chat and temporary chats powered by Socket.IO
- **Authentication & Security** — JWT-based auth with bcrypt password hashing and role-based access
- **User Profiles** — profile photos, activity history, and participant management
- **Notifications & Reminders** — scheduled activity reminders via node-schedule and email notifications via Nodemailer
- **AI Assistant** — chatbot for fitness-related queries
- **Maps Integration** — location picker and map views for activity locations

## Tech Stack

**Frontend** — React 19, Vite, React Router, Axios, Socket.IO Client
**Backend** — Node.js, Express.js, Socket.IO, JWT, bcryptjs
**Database** — MongoDB (Mongoose)
**Other** — Multer (image uploads), node-schedule, Nodemailer

## Project Structure

```
client/          # React frontend (Vite)
  src/components/  # Activities, chat, auth, profile, maps components
server/          # Express + Socket.IO backend
  models/          # User, Activity, Chat, TempChat (Mongoose)
  controllers/     # Request handlers
  routes/          # API + Socket endpoints
  middleware/      # Auth, file upload
```

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB (local or Atlas)

### Backend

```bash
cd server
npm install
cp .env.example .env   # or create .env manually
npm run dev            # starts with nodemon
```

### Frontend

```bash
cd client
npm install
npm run dev            # starts Vite dev server
```

## Environment Variables

**server/.env**

```
MONGODB_URI=mongodb://localhost:27017/meetfit
JWT_SECRET=your-secret-key
CLIENT_URL=http://localhost:5173
PORT=5000
```

**client/.env**

```
VITE_API_URL=http://localhost:5000
```

## Scripts

| Location | Command        | Description              |
|----------|----------------|--------------------------|
| client   | `npm run dev`  | Start Vite dev server    |
| client   | `npm run build`| Production build         |
| server   | `npm run dev`  | Start with nodemon       |
| server   | `npm start`    | Start production server  |
