# MERN To-Do (Simple)

## What you got
- `backend/` - Express + Mongoose API
- `frontend/` - React app (plain CSS, simple UI)

## Setup

1. Install and run MongoDB (local) or use a cloud MongoDB URI.

### Backend
```bash
cd backend
cp .env.example .env
# edit .env if needed (MONGO_URI)
npm install
npm start
```
Backend will run on port 5000 by default.

### Frontend
```bash
cd frontend
npm install
npm start
```
Frontend runs on port 3000 and talks to backend at http://localhost:5000

## Notes
- This is a minimal starter. Run `npm install` in both folders before starting.
- If you prefer using `nodemon` for backend dev, install it globally or run `npm i -D nodemon`.
