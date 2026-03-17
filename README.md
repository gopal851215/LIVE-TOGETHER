# Student Housing & Intern Room Booking Platform

This repository contains a **MERN stack** application with separate **frontend** and **backend** folders.

## ✅ Features
- User registration & login (guest/host)
- Google OAuth login support
- Forgot password + reset password email flow
- Host can create and manage listings (rooms, flats, intern rooms)
- Guest can browse listings, filter by type/city, view details
- Guest can book full rooms or individual seats (combo room support)
- Host can accept/reject bookings and see confirmed bookings
- Image upload (Multer) for property photos

---

## Folder Structure
```
/ (project root)
  /backend
    /config
    /controllers
    /middleware
    /models
    /routes
    /uploads
    server.js
    .env.example
  /frontend
    /src
      /api
      /components
      /context
      /pages
      /pages/host
    index.html
    vite.config.js
    tailwind.config.js
    postcss.config.js
    .env
```

---

## 🛠️ Backend Setup
1. Install dependencies
   ```bash
   cd backend
   npm install
   ```

2. Create `.env` (you can copy from `.env.example`)

3. Run MongoDB locally (or set `MONGO_URI` to a hosted DB)

4. Start backend server
   ```bash
   npm run dev
   ```

---

## 🧩 Frontend Setup
1. Install dependencies
   ```bash
   cd frontend
   npm install
   ```

2. Create `.env` (see `.env` in repo)

3. Start frontend dev server
   ```bash
   npm run dev
   ```

---

## API Endpoints
- `POST /api/auth/register` — register (guest or host)
- `POST /api/auth/login` — login
- `POST /api/auth/google` — login with Google ID token
- `POST /api/auth/forgot-password` — request password reset email
- `POST /api/auth/reset-password` — reset password
- `GET /api/properties` — list available properties
- `GET /api/properties/:id` — property details
- `GET /api/properties/combo` — combo rooms
- `POST /api/properties` — create property (host only)
- `GET /api/properties/host` — host properties
- `POST /api/bookings` — create booking (guest only)
- `GET /api/bookings` — guest bookings
- `GET /api/bookings/host` — host bookings
- `PUT /api/bookings/:id/status` — host accept/reject booking

---

## Notes
- The backend uses JWT authentication.
- Uploaded images are served from `/uploads...`.
- Make sure to set `GOOGLE_CLIENT_ID` in both backend `.env` and frontend `.env`.

## 🧪 Test Accounts (for demo)
```
Host:
- Name: test host
- Email: hosttest2@example.com
- Password: Password123
```

Register additional guests as needed.

Enjoy building! 🚀










