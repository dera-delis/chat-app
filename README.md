# 💬 Real-Time Chat App (Full Stack)

A modern, real-time chat application built with React, Tailwind CSS, and FastAPI WebSockets.
This frontend consumes a production-deployed Chat API, supporting authenticated users, chat rooms, live messaging, and online presence.

🚀 Backend powered by FastAPI + WebSockets + Redis  
🌐 Frontend built with React (Vite) + Tailwind CSS

![TypeScript](https://img.shields.io/badge/TypeScript-Strict-blue)

🚀 Live Demo

[![Live Frontend](https://img.shields.io/badge/Live%20Frontend-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://chat-app-eta-ochre.vercel.app/)
[![Live Backend](https://img.shields.io/badge/Live%20Backend-Open-2ea44f?style=for-the-badge)](https://p01--chat-api--jlcf9gxkjgjx.code.run)
[![API Docs](https://img.shields.io/badge/API%20Docs-Open-0ea5e9?style=for-the-badge)](https://p01--chat-api--jlcf9gxkjgjx.code.run/docs)

🏗️ Architecture Overview
```
┌───────────────┐
│   React App   │
│ (Vercel)     │
└──────┬────────┘
       │ HTTPS / WSS
┌──────▼────────────────────────────┐
│   FastAPI Chat API (Northflank)   │
│  - JWT Auth                       │
│  - REST (rooms, messages)         │
│  - WebSockets (real-time chat)    │
└──────┬───────────────┬────────────┘
       │               │
┌──────▼──────┐   ┌────▼─────┐
│ PostgreSQL  │   │  Redis   │
│ (Messages)  │   │ Pub/Sub  │
└─────────────┘   └──────────┘
```

🛠️ Tech Stack

Frontend
- React 18
- Vite
- Tailwind CSS
- React Router
- Axios
- WebSocket API
- JWT-based auth

Backend (Consumed API)
- FastAPI
- WebSockets
- Redis (Pub/Sub & presence)
- PostgreSQL
- JWT Authentication

✨ Features

💬 Chat
- Real-time messaging (WebSockets)
- Multiple chat rooms
- Persistent chat history
- System messages (join/leave)

👤 Authentication
- Login & signup
- JWT stored securely
- Protected routes

🟢 Presence
- Online/offline indicators
- Live user lists per room

🎨 UI / UX
- Clean WhatsApp-style interface
- Responsive (mobile + desktop)
- Auto-scroll messages
- Message timestamps

📸 Screenshots

### 🔐 Authentication
![Login](screenshots/login.png)
![Signup](screenshots/signup.png)

### 🏠 Chat Rooms
![Rooms](screenshots/rooms.png)

### 💬 Live Chat
![Public](screenshots/public-room.png)
![Private](screenshots/private-room.png)

### 🟢 Create Room
![Create Room](screenshots/create-room.png)

📁 Project Structure
```
chat-app/
├── src/
│   ├── api/                # Axios + WebSocket clients
│   │   ├── auth.ts
│   │   ├── axios.ts
│   │   ├── messages.ts
│   │   ├── presence.ts
│   │   └── rooms.ts
│   ├── components/         # Reusable UI components
│   │   ├── ChatWindow.tsx
│   │   ├── MessageBubble.tsx
│   │   ├── PresenceList.tsx
│   │   └── Sidebar.tsx
│   ├── context/            # Auth + chat context
│   │   ├── AuthContext.tsx
│   │   └── ChatContext.tsx
│   ├── pages/
│   │   ├── Login.tsx
│   │   ├── Signup.tsx
│   │   ├── Rooms.tsx
│   │   └── ChatRoom.tsx
│   ├── hooks/              # Custom hooks
│   │   └── useWebSocket.ts
│   ├── routes/             # Route guards
│   │   ├── ProtectedRoute.tsx
│   │   └── PublicRoute.tsx
│   ├── types/              # Shared types
│   │   ├── auth.ts
│   │   └── chat.ts
│   ├── utils/
│   │   └── env.ts
│   ├── websocket/          # WS client
│   │   └── ChatWebSocket.ts
│   ├── App.tsx
│   └── main.tsx
├── screenshots/
├── index.html
├── package.json
├── tsconfig.json
├── tsconfig.node.json
├── tailwind.config.js
├── vercel.json
├── vite.config.ts
└── README.md
```

🔐 Environment Variables
```
VITE_API_BASE_URL=https://p01--chat-api--jlcf9gxkjgjx.code.run
VITE_WS_BASE_URL=wss://p01--chat-api--jlcf9gxkjgjx.code.run
```

🔌 WebSocket Usage
```js
const ws = new WebSocket(
  `${import.meta.env.VITE_WS_BASE_URL}/ws/chat/${roomId}?token=${token}`
);
```

🧪 Local Development
```bash
git clone https://github.com/dera-delis/chat-app.git
cd chat-app
npm install
npm run dev
```

App runs at:  
http://localhost:5173

🚀 Deployment Workflow (GitHub + Vercel)

This repository is connected to **Vercel** via the **Vercel GitHub App** (`https://chat-app-eta-ochre.vercel.app`):

- **Automatic Production Deploys:** Every push to `main` on GitHub automatically triggers a production build and deployment on Vercel.
- **Preview Deploys:** Pull requests and non-`main` branches automatically receive preview deployment URLs.
- **SPA Routing:** `vercel.json` rewrites all client-side routes to `/index.html` so React Router paths (`/login`, `/signup`, `/rooms`, `/chat/:roomId`, `/invite/:code`) work on direct navigation and refresh.

**Build Settings:**
- Framework: `Vite`
- Build Command: `npm run build`
- Output Directory: `dist`

**Environment Variables (configured in Vercel Project Settings):**
- `VITE_API_BASE_URL`
- `VITE_WS_BASE_URL`

**Manual Production Deploy via Vercel CLI:**
```bash
vercel link --project chat-app
vercel --prod
```

🎯 Why This Project Matters

This project demonstrates:
- ✅ Real-time frontend systems
- ✅ WebSocket integration with auth
- ✅ Consuming a deployed backend API
- ✅ Production-ready environment handling
- ✅ Clean UI + scalable architecture

Together with the Chat API, this forms a complete real-time system.

🔒 Security Notes
- JWT tokens are required for both REST and WebSocket connections
- Unauthorized WebSocket connections are rejected during handshake
- All protected routes are guarded on the frontend

📄 License

MIT License

👨‍💻 Author

Dera Delis

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github)](https://github.com/dera-delis)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/dera-delis)

