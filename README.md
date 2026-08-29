<div align="center">

<span style="font-size:36px; font-weight:bold;">MeetSync</span>

<span style="font-size:18px;">Real-Time Video Conferencing Platform</span>

<p style="font-size:15px; max-width:640px;">
A full-stack video conferencing app with peer-to-peer video/audio calls, live in-call chat, and screen sharing — built on WebRTC for media transport and Socket.IO for signaling.
</p>

</div>

<h2 style="font-size:24px;">Features</h2>

- **Room-based video calls** — join a call via a unique URL slug, no meeting scheduling needed
- **Peer-to-peer audio/video** using native WebRTC (`RTCPeerConnection`), so media streams directly between participants instead of routing through the server
- **Screen sharing** — swap your camera feed for a shared screen mid-call
- **Live chat** — text messaging scoped to the current call, with unread-message badges
- **Mute/camera toggle** controls
- **User accounts** — registration and login with bcrypt-hashed passwords and token-based auth
- **Meeting history** — logged-in users can see a record of past meeting codes they've joined

<h2 style="font-size:24px;">Tech Stack</h2>

**Frontend**
- React 18 (Create React App)
- Material UI (MUI) for components/icons
- `socket.io-client` for signaling
- `axios` for REST calls
- React Router for navigation

**Backend**
- Node.js + Express
- Socket.IO for real-time signaling (offer/answer/ICE relay, chat relay)
- MongoDB with Mongoose (users, meeting history)
- bcrypt for password hashing, crypto-generated tokens for session auth

<h2 style="font-size:24px;">How It Works</h2>

1. A user creates or joins a room by visiting `/:roomCode` in the frontend.
2. The client connects to the Socket.IO server and emits `join-call` with the room code.
3. The server tracks which socket IDs belong to which room and notifies existing participants of the new peer.
4. Each pair of clients negotiates a direct WebRTC connection: SDP offers/answers and ICE candidates are exchanged through the server (`signal` event) but the actual audio/video stream flows peer-to-peer once the connection is established, using Google's public STUN server for NAT traversal.
5. Chat messages are broadcast to everyone in the same room via Socket.IO and cached server-side (in memory) so late joiners see recent history.
6. Auth (register/login) and meeting history go through a separate REST API (`/api/v1/users/...`) backed by MongoDB.

<h2 style="font-size:24px;">Project Structure</h2>

```
├── backend/
│   └── src/
│       ├── app.js                  # Express + Socket.IO server entry point
│       ├── controllers/
│       │   ├── socketManager.js    # Signaling logic: rooms, offer/answer relay, chat
│       │   └── user.controller.js  # Auth: register, login, history
│       ├── models/
│       │   ├── user.model.js
│       │   └── meeting.model.js
│       └── routes/
│           └── users.routes.js
└── frontend/
    └── src/
        ├── pages/
        │   ├── landing.jsx
        │   ├── authentication.jsx
        │   ├── home.jsx
        │   ├── VideoMeet.jsx       # Core WebRTC call UI + logic
        │   └── history.jsx
        ├── contexts/
        │   └── AuthContext.jsx     # Auth state + API calls
        └── environment.js          # Backend URL config
```

<h2 style="font-size:24px;">Getting Started</h2>

### Prerequisites
- Node.js (v16+)
- A MongoDB instance (local or Atlas)

### 1. Clone and install
```bash
git clone https://github.com/amitjadhav93/MeetSync---Real-Time-Video-Conferencing-Platform.git
cd MeetSync---Real-Time-Video-Conferencing-Platform

cd backend && npm install
cd ../frontend && npm install
```

### 2. Configure environment variables

Create a `.env` file in `backend/` (don't commit this):
```
PORT=8000
MONGO_URI=your_mongodb_connection_string
```

Update `backend/src/app.js` to read `process.env.MONGO_URI` and `process.env.PORT` instead of any hardcoded values.

In `frontend/src/environment.js`, point `server` at your backend URL (`http://localhost:8000` for local dev).

### 3. Run

```bash
# Terminal 1 — backend
cd backend
npm run dev

# Terminal 2 — frontend
cd frontend
npm start
```

The app will be available at `http://localhost:3000`.

<h2 style="font-size:24px;">API Endpoints</h2>

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/users/register` | Create a new user |
| POST | `/api/v1/users/login` | Authenticate, returns a token |
| GET | `/api/v1/users/get_all_activity` | Fetch a user's meeting history |
| POST | `/api/v1/users/add_to_activity` | Log a meeting to a user's history |

<h2 style="font-size:24px;">Roadmap / Known Limitations</h2>

- Chat and room state are stored in memory on the server, so they reset on server restart and won't scale across multiple server instances
- No TURN server configured — calls between peers on restrictive NATs (e.g. some corporate networks) may fail to connect
- Signaling currently mediates via a single Socket.IO instance (mesh topology) — works well for small calls, but doesn't scale to large group calls the way an SFU would

<h2 style="font-size:24px;">License</h2>

MIT
