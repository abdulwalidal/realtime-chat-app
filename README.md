# Real-Time Chat Application

A small real-time chat app I built to actually understand how WebSockets and STOMP work, instead of just reading about them. Open it in two browser tabs and messages show up instantly in both — no refreshing, no polling.

## What it does

- Real-time messaging with WebSocket (and SockJS as a fallback, in case the browser/network blocks raw WebSocket)
- Uses STOMP on top of WebSocket for proper pub/sub style messaging
- A UI I actually styled myself, with a little "connected" status indicator
- Your messages show up on the right, everyone else's on the left, like a normal chat app
- Basic protection so someone can't type `<script>` tags into the chat and break things

## Built with

**Backend**
- Java + Spring Boot
- Spring WebSocket (`spring-boot-starter-websocket`)
- STOMP

**Frontend**
- Just plain HTML, CSS, and JS — no framework
- [SockJS](https://github.com/sockjs/sockjs-client) for the connection
- [StompJS](https://stomp-js.github.io/) to speak STOMP on top of it

## How it actually works

1. The browser opens a WebSocket connection to `/chat` on the backend (via SockJS).
2. Once connected, it subscribes to `/topic/messages` — this is how it *receives* messages.
3. When you hit send, the message goes to `/app/sendMessage` — this is how you *send* one.
4. The backend catches that in `@MessageMapping("/sendMessage")`, and `@SendTo("/topic/messages")` broadcasts it back out.
5. Everyone subscribed — including the person who sent it — gets the message instantly.

```
You ──send──▶ /app/sendMessage ──▶ Controller ──▶ /topic/messages ──▶ Everyone listening
```

## Project structure

```
src/main/java/com/chat/app/
├── config/
│   └── WebSocketConfig.java      # sets up the /chat endpoint + message broker
├── controller/
│   └── ChatController.java       # receives messages, broadcasts them back out
└── model/
    └── ChatMessage.java          # just sender + content

src/main/resources/static/
└── chat.html                     # the whole frontend, UI + WebSocket logic
```

## Running it yourself

You'll need Java 17+ and Maven.

```bash
git clone https://github.com/abdulwalidal/realtime-chat-app.git
cd realtime-chat-app
mvn spring-boot:run
```

Then open `http://localhost:8080/chat.html` — open it in two tabs to see the real-time part in action. Type a name, send a message, watch it show up in both.

## Why I built this

Honestly, mostly to stop nodding along to WebSocket explanations without really getting it. Things that finally clicked while building this:

- HTTP is "ask, get an answer, done." WebSocket stays open so the server can push to you anytime.
- STOMP isn't WebSocket itself — it's a messaging structure (`/topic`, `/app`, subscribe/send) that sits on top of it.
- `@MessageMapping` decides which method handles an incoming message; `@SendTo` decides where the result gets broadcast.
- SockJS exists because raw WebSocket doesn't always survive real-world networks — it quietly falls back when needed.

## What I might add later

- [ ] Saving chat history to a database (right now messages disappear on refresh)
- [ ] "User X just joined" type notifications
- [ ] Timestamps on messages
- [ ] Multiple chat rooms instead of one big one
- [ ] Actual login/auth instead of just typing a name

## License

Open for anyone to look at, learn from, or fork.
