# TechFest – Department Event Ticket Booking System

A full-stack React + Node.js web app for booking tickets for internal department events.

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- MongoDB running locally (`mongod`)

### 1. Install dependencies
```bash
npm install          # installs concurrently at root
npm run install:all  # installs both server and client deps
```

### 2. Configure environment
Edit `server/.env` with your settings (defaults work for local dev):
```
MONGO_URI=mongodb://127.0.0.1:27017/ticketdb
JWT_SECRET=supersecretjwtkey2024!
```

### 3. Seed the database
```bash
npm run seed
```
This creates:
| Role | Email | Password |
|------|-------|----------|
| Admin | admin@techfest.local | admin123 |
| Student | student@techfest.local | student123 |

And 6 sample events (TechFest, Seminar, Workshop, Cultural, Sports, Cybersecurity).

### 4. Run the app
```bash
npm run dev
```
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:5000/api

---

## 📁 Project Structure
```
2.2/
├── client/               # React (Vite) frontend
│   └── src/
│       ├── pages/        # Home, Events, EventDetail, Checkout, Confirmation, MyBookings, Login, Register, AdminDashboard
│       ├── components/   # Navbar, Footer, EventCard
│       ├── context/      # AuthContext
│       ├── routes/       # ProtectedRoute, AdminRoute
│       └── services/     # Axios API instance
├── server/               # Express backend
│   ├── models/           # User, Event, Booking
│   ├── routes/           # auth, events, bookings
│   ├── middleware/        # JWT auth, admin guard
│   ├── services/         # email, PDF ticket generator
│   ├── index.js          # Entry point
│   └── seed.js           # Database seeder
└── package.json          # Root workspace scripts
```

## ✨ Features
- 🔐 JWT Authentication (register / login / role-based access)
- 📅 Browse events with search & category filter
- 🪑 Time-slot selection per event
- 🎟️ One-click ticket booking with duplicate prevention
- 📩 Email confirmation (Ethereal test SMTP auto-configured)
- ⬇️ PDF ticket download with embedded QR code
- ❌ Booking cancellation
- ⚙️ Admin dashboard: event CRUD, booking list, registration reports
- 🌙 Dark glassmorphism UI with smooth animations
