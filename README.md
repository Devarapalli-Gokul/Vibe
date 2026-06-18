# Vibe — Real-Time Chat Application

Vibe is a full-stack real-time messaging app: users sign up, find other people, and exchange messages that appear **instantly** — no refresh, no polling. It's built on the **MERN stack** (MongoDB, Express, React, Node.js) with **Socket.IO** providing the live, bidirectional connection that makes messages, typing indicators, online presence, and unread counts update in real time.

A normal REST API handles the durable stuff (accounts, saving messages, loading history), while a separate WebSocket layer handles everything that needs to feel *live* — and the two channels work together on every message sent.

---

## The 30-second version

Two people open Vibe. When Alice sends a message, two things happen at once: it's **saved** to MongoDB through a REST call (so it survives a refresh and shows up in history), and it's **pushed** to Bob through a Socket.IO event (so it lands on his screen immediately). Bob's unread badge ticks up, and if Alice is mid-sentence, Bob sees a "typing…" indicator. Both users show as online to each other. None of the live updates require either person to reload the page.

## Why two channels? (REST + WebSockets)

This is the core design idea, in plain terms:

- **REST (HTTP)** is request-response: the client asks, the server answers, the connection closes. Great for "save this message" or "give me my chat history" — actions with a clear question and answer. But the server can't use it to *spontaneously* tell a client "hey, you just got a message."
- **WebSockets (Socket.IO)** keep a connection *open* in both directions. The server can push events to clients the moment something happens. Perfect for live messages, typing indicators, and presence.

Vibe uses **both, deliberately**: REST for anything that needs to be stored and reliable, WebSockets for anything that needs to feel instant. A sent message travels down *both* paths — saved via REST, delivered live via the socket.

## Architecture

```
┌────────────────────────────┐         ┌────────────────────────────┐
│        React Client        │         │      Node / Express        │
│  (Redux Toolkit + Axios)   │         │          Server            │
│                            │         │                            │
│  ┌──────────────────────┐  │  REST   │  ┌──────────────────────┐  │
│  │ axios apiCalls/*     │──┼─────────┼─▶│ /api/auth /api/user  │  │
│  │ login, chats,        │  │  (JWT)  │  │ /api/chat /api/message│ │
│  │ messages, users      │◀─┼─────────┼──│  → MongoDB (Mongoose)│  │
│  └──────────────────────┘  │         │  └──────────────────────┘  │
│                            │         │                            │
│  ┌──────────────────────┐  │ socket  │  ┌──────────────────────┐  │
│  │ socket.io-client     │◀─┼────────▶┼─▶│  Socket.IO server    │  │
│  │ live events          │  │  (WS)   │  │  rooms per user      │  │
│  └──────────────────────┘  │         │  └──────────────────────┘  │
└────────────────────────────┘         └──────────┬─────────────────┘
                                                   │
                                          ┌────────▼────────┐
                                          │    MongoDB      │  users · chats · messages
                                          └─────────────────┘
                                          ┌─────────────────┐
                                          │   Cloudinary    │  profile picture hosting
                                          └─────────────────┘
```

## How the real-time layer works

Socket.IO has a concept of **rooms** — named channels a connection can join. Vibe uses **one room per user** (keyed by the user's ID). To deliver a message between two people, the server emits the event to *both* of their rooms. The flow:

1. On login, the client emits `join-room` with its user ID, so the socket joins that user's personal room. It also emits `user-login`, and the server adds it to an in-memory list of online users.
2. When a message is sent, the client emits `send-message` with the message and its two members. The server relays it to both members' rooms via `receive-message` (renders the new bubble) and `set-message-count` (bumps the unread badge).
3. Typing is handled by a `user-typing` → `started-typing` event pair, so the other person sees a live indicator.
4. Opening a chat emits `clear-unread-messages`, and the server broadcasts `message-count-cleared` to reset the badge on both sides.
5. On logout/disconnect, `user-offline` removes the user from the online list and broadcasts the updated presence.

Crucially, the socket layer only handles *delivery and signalling*. The message itself is persisted separately through the REST API (`POST /api/message/new-message`), which saves it and updates the parent chat's `lastMessage` and unread counter. That's the REST/WS split in action.

## What you can do in the app

- **Sign up and log in** with email/password (passwords hashed with bcrypt; sessions via JWT).
- **See everyone** and start a one-to-one chat with any user.
- **Send and receive messages instantly**, with full history persisted and loaded on demand.
- **See who's online** in real time.
- **See "typing…" indicators** while the other person writes.
- **Track unread message counts** per conversation, cleared when you open the chat.
- **Send emojis** via an emoji picker.
- **Upload a profile picture** (stored on Cloudinary).
- **Human-friendly timestamps** on messages (via Moment.js).

## Tech stack

**Frontend** — React, Redux Toolkit (global state for the logged-in user, all users, all chats, and the selected chat), React Router (with a protected-route wrapper), Axios (REST calls), `socket.io-client` (live events), `emoji-picker-react`, `react-hot-toast` (notifications), Moment.js.
**Backend** — Node.js, Express (REST API), Socket.IO (WebSocket server), Mongoose (MongoDB ODM).
**Database** — MongoDB.
**Auth** — JSON Web Tokens, with bcryptjs for password hashing and an auth middleware that verifies the token on protected routes.
**Media** — Cloudinary for profile-image hosting.

## Data model (MongoDB)

```
User    → firstname, lastname, email, password (hashed), profilePic
Chat    → members[] (refs Users), lastMessage (ref Message), unreadMessageCount
Message → chatId (ref Chat), sender (ref User), text, image, read flag, timestamps
```

A **Chat** ties two users together and remembers the last message and unread count for fast list rendering; **Messages** belong to a chat and are fetched in chronological order when a conversation is opened.

## REST API

```
# Auth
POST /api/auth/signup                         Register (bcrypt-hashed password)
POST /api/auth/login                          Authenticate, returns a JWT

# Users (JWT-protected)
GET  /api/user/get-logged-user                Current user's profile
GET  /api/user/get-all-users                  Everyone (to start chats with)
POST /api/user/upload-profile-pic             Upload avatar to Cloudinary

# Chats (JWT-protected)
POST /api/chat/create-new-chat                Start a conversation
GET  /api/chat/get-all-chats                  All of the user's conversations
POST /api/chat/clear-unread-message           Reset a chat's unread counter

# Messages (JWT-protected)
POST /api/message/new-message                 Persist a message + update the chat
GET  /api/message/get-all-messages/:chatId    Full message history for a chat
```

Every protected route runs through an auth middleware that pulls the JWT from the `Authorization` header, verifies it, and attaches the user's ID to the request.

## Repository layout

```
quick-chat-app/
├── server/
│   ├── app.js               # Express app + Socket.IO server + all the real-time events
│   ├── server.js            # entrypoint
│   ├── config/dbConfig.js   # MongoDB connection
│   ├── cloudinary.js        # Cloudinary config
│   ├── middlewares/         # JWT auth middleware
│   ├── models/              # user, chat, message schemas
│   └── controllers/         # auth, user, chat, message routes
└── client/
    └── src/
        ├── apiCalls/        # axios wrappers (auth, users, chat, message)
        ├── redux/           # store + user/loader slices
        ├── components/      # loader, protectedRoute
        └── pages/           # login, signup, profile, home (sidebar, chat, search, userList)
```

## Running it locally

You'll need Node.js, a MongoDB instance, and a Cloudinary account.

```bash
# Server — create server/config.env with:
#   PORT_NUMBER=5000
#   MONGO_URI=...
#   SECRET_KEY=...           (for signing JWTs)
#   Cloudinary credentials
cd server && npm install && node server.js

# Client
cd client && npm install && npm start    # runs on http://localhost:3000
```

The Socket.IO server is configured to accept connections from the client at `http://localhost:3000`.