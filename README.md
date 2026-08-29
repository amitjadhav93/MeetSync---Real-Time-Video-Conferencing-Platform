# 📹 MeetSync: Real-Time Video Conferencing Platform

**MeetSync** is a full-stack video conferencing app that lets users start or join a call from a single shareable link. It combines **native WebRTC** for direct peer-to-peer audio/video with a **Socket.IO signaling layer** for room coordination, live chat, and connection negotiation.

Built for real-time, low-latency communication — no third-party conferencing SDK, no per-minute call costs, full control over the stack.

---

## 🚨 Why MeetSync?

Building real-time video communication from scratch involves problems most apps never have to solve.

### Core Challenges:
- **Peer-to-Peer Connectivity**: Establishing a direct audio/video link between two browsers across different networks and NATs is non-trivial.
- **Signaling Coordination**: Every participant needs to exchange connection offers, answers, and ICE candidates in real time before any media can flow.
- **Keeping State in Sync**: Room membership, chat history, and who's connected to whom must stay consistent across every client instantly.

---

## ✅ How MeetSync Solves This

- 🎥 **Direct Peer-to-Peer Media**: Uses native WebRTC (`RTCPeerConnection`) so video/audio streams flow directly between participants, not through the server.
- 💬 **Real-Time Signaling & Chat**: Socket.IO relays offers/answers/ICE candidates and broadcasts in-call chat messages instantly.
- 🔐 **Secure Auth & History**: Passwords hashed with bcrypt, token-based sessions, and per-user meeting history stored in MongoDB.
- 🖥️ **Screen Sharing**: Swap your camera feed for a shared screen mid-call with one click.
- 🎛️ **Call Controls**: Mute/unmute audio and video on the fly.

---

## 📸 Screenshots

![](./Readme_Images/landing.png)

![](./Readme_Images/videocall.png)

---

## 🛠️ Tech Stack

### 🌐 Frontend
- **React** – UI components
- **Material UI (MUI)** – Component library & icons
- **Socket.IO Client** – Real-time signaling connection
- **Axios** – REST API calls (auth, history)
- **React Router** – Client-side routing

### 🔗 Backend
- **Express** – Node.js web framework for the REST API
- **Socket.IO** – Real-time signaling server (rooms, offer/answer/ICE relay, chat)
- **MongoDB + Mongoose** – User accounts & meeting history
- **bcrypt** – Password hashing
- **WebRTC** – Peer-to-peer media transport, negotiated via signaling

---

## 🏗️ Architecture

MeetSync splits cleanly into a **signaling/data layer** (server) and a **media layer** (peer-to-peer, browser-to-browser).

- **Socket Manager** → Tracks which sockets belong to which room, relays `signal` events (SDP offers/answers, ICE candidates) between peers, and broadcasts chat messages to everyone in a room.
- **User Controller** → Handles registration, login, and meeting-history REST endpoints; issues a token on successful login.
- **VideoMeet Component (Frontend)** → Requests camera/mic permissions, manages local `RTCPeerConnection`s per remote peer, and renders every participant's video stream.
- **Auth Context (Frontend)** → Wraps register/login/history API calls and manages the stored session token.

---

## 📡 API Reference

### ▶️ Register
**POST** `/api/v1/users/register`
```json
{
  "name": "Jane Doe",
  "username": "janedoe",
  "password": "yourpassword"
}
```
- `201 Created` → User registered
- `302 Found` → Username already exists

### ▶️ Login
**POST** `/api/v1/users/login`
```json
{
  "username": "janedoe",
  "password": "yourpassword"
}
```
- `200 OK` → Returns `{ "token": "..." }`
- `401 Unauthorized` → Invalid credentials
- `404 Not Found` → User doesn't exist

### ▶️ Get Meeting History
**GET** `/api/v1/users/get_all_activity?token=YOUR_TOKEN`
- `200 OK` → Returns an array of past meetings for the authenticated user

### ▶️ Add to History
**POST** `/api/v1/users/add_to_activity`
```json
{
  "token": "YOUR_TOKEN",
  "meeting_code": "abc-123-xyz"
}
```
- `201 Created` → Meeting code logged to user's history

---

## 🧪 Getting Started

### 📦 Prerequisites
- Node.js **v16+**
- A MongoDB instance (local or Atlas)

---

### 🚀 Installation

**Clone the Repo**
```bash
git clone https://github.com/amitjadhav93/MeetSync---Real-Time-Video-Conferencing-Platform.git
cd MeetSync---Real-Time-Video-Conferencing-Platform
```

**Backend Setup**
```bash
cd backend
npm install
```

**Frontend Setup**
```bash
cd ../frontend
npm install
```

---

### 🔐 Environment Variables

Create **`backend/.env`**:
```env
PORT=8000
MONGO_URI="YOUR_MONGODB_CONNECTION_STRING"
```

Update `backend/src/app.js` to read `process.env.MONGO_URI` and `process.env.PORT` instead of any hardcoded values.

In `frontend/src/environment.js`, point the `server` variable at your backend URL (`http://localhost:8000` for local dev).

---

### 🧑‍💻 Running the Application

**Start Backend**
```bash
cd backend
npm run dev
```

**Start Frontend**
```bash
cd frontend
npm start
```

App will be available at → [http://localhost:3000](http://localhost:3000)

---

## 🌱 Future Scope
- 📊 **Group Call Scaling** – Move from mesh topology to an SFU for larger group calls
- 🌐 **TURN Server Support** – Reliable connections for peers behind restrictive NATs
- 💾 **Persistent Room State** – Back chat/room data with Redis or MongoDB instead of in-memory storage
- 📱 **Mobile-Responsive UI** – Optimize the call layout for smaller screens
- 🔔 **Meeting Scheduling & Reminders** – Pre-scheduled meetings with notifications

---

## License

MIT
