<div align="center">

# videoConf

**Real-Time Video Conferencing & Collaboration Platform**

[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-5.x-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8-010101?logo=socket.io&logoColor=white)](https://socket.io/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Material UI](https://img.shields.io/badge/Material%20UI-7.x-007FFF?logo=mui&logoColor=white)](https://mui.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%208-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)

A full-stack, real-time video conferencing web application built with **React 19**, **Material UI**, **Express 5**, **Socket.IO**, and **MongoDB**, supporting instant meeting rooms, peer-to-peer WebRTC signaling, user authentication, and meeting history tracking.

</div>

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Security Note](#security-note)
- [Contributing](#contributing)

---

## Architecture Overview

```text
┌──────────────────────────────────┐
│        Frontend (React 19)       │
│  Vite 7 • Material UI • Router   │
└───────────┬────────────┬─────────┘
            │            │
   REST API │            │ WebSockets (Socket.IO)
            ▼            ▼
┌──────────────────────────────────┐
│      Backend (Express 5)         │
│  • /api/v1/users (Auth/History)  │
│  • Socket.IO Signaling Server    │
└─────────────────┬────────────────┘
                  │
                  ▼
┌──────────────────────────────────┐
│       MongoDB (Mongoose 8)       │
│     Users & Meeting History      │
└──────────────────────────────────┘
```

---

## Key Features

- **Instant Video Meeting Rooms (`/:url`)**: Join or host real-time video meetings via shareable room URLs (`VideoMeet`).
- **Real-Time Signaling**: Powered by `socket.io` and `socket.io-client` (`v4.8.1`) for low-latency room coordination.
- **User Authentication (`/auth`)**: Secure registration and login backed by `bcrypt` password hashing and `AuthContext` state management.
- **Meeting History (`/history`)**: Track previously joined meetings and sessions.
- **Modern UI**: Built with Material UI (`@mui/material` & `@mui/icons-material` v7) and responsive layouts.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 7, React Router 7, Material UI 7, Axios, Socket.IO Client |
| **Backend** | Node.js, Express 5, Socket.IO 4.8, Mongoose 8, bcrypt, CORS |
| **Database** | MongoDB |

---

## Repository Structure

```text
videoConf/
├── Backend/
│   ├── src/
│   │   ├── app.js              # Express & Socket.IO server entry point
│   │   ├── controllers/        # Route handlers
│   │   ├── models/             # Mongoose schemas
│   │   └── routes/             # API routes (/api/v1/users)
│   └── package.json
└── Frontend/
    ├── public/                 # Static assets
    ├── src/
    │   ├── contexts/           # AuthContext
    │   ├── pages/              # Landing, auth, Home, History, VideoMeet
    │   ├── styles/             # Stylesheets
    │   ├── utils/              # Client utilities
    │   ├── App.jsx             # Router configuration
    │   └── main.jsx
    ├── vite.config.js
    └── package.json
```

---

## Prerequisites

- **Node.js** `v18.0.0` or higher
- **npm** `v9+` (or **Bun** for Frontend)
- **MongoDB** connection string

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/AnuragSingh0604/videoConf.git
   cd videoConf
   ```

2. **Start the Backend**
   ```bash
   cd Backend
   npm install
   npm run dev
   ```
   > Server listens on port `8000` by default (`process.env.PORT || 8000`).

3. **Start the Frontend**
   ```bash
   cd Frontend
   npm install
   npm run dev
   ```

---

## Available Scripts

### Backend (`Backend/`)
| Command | Description |
| :--- | :--- |
| `npm run dev` | Start server with `nodemon` |
| `npm start` | Start server with `node src/app.js` |
| `npm run prod` | Start server with `pm2` |

### Frontend (`Frontend/`)
| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Vite development server |
| `npm run build` | Build production bundle |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |

---

## Security Note

Move any hardcoded database connection strings in `Backend/src/app.js` into environment variables (`process.env.MONGODB_URI`) before deploying to production.

---

## Contributing

1. Fork the repository and create a feature branch (`git checkout -b feature/your-feature`).
2. Commit your changes with clear, descriptive messages.
3. Open a Pull Request detailing your changes and verification steps.
