# Chat Omnichannel

A multi-tenant, real-time omnichannel chat platform: a NestJS backend that connects WhatsApp and Telegram, a React web client, and a Flutter mobile app.

This repository is the central documentation. The code lives in three separate repositories.

## Repositories

| Part | Repository | Stack |
| --- | --- | --- |
| Backend API | [chat-api](https://github.com/SoaresAriel88/chat-api) | NestJS, Prisma, PostgreSQL, Redis, BullMQ, Socket.IO, Baileys, Firebase Admin |
| Web client | [chat-front](https://github.com/SoaresAriel88/chat-front) | React, TypeScript, Vite, Socket.IO client |
| Mobile app | [chat-app](https://github.com/SoaresAriel88/chat-app) | Flutter, Socket.IO, Firebase Cloud Messaging |

## What it does

- **Multi-tenant:** every main model carries a `tenantId`, and the JWT includes it, so each tenant's data stays separate.
- **Channels:** WhatsApp (via Baileys) and Telegram (via teleproto), connected by QR code. Both providers support sending messages and attachments, reactions, editing and deleting.
- **Real-time chat:** WebSocket events for messages, typing, online users, reactions, edits and deletions.
- **Authentication:** email + OTP verification, JWT, account lockout after repeated failed logins, session revocation, and role-based permissions.
- **Attachments:** upload with size and MIME type limits, audio and video conversion with FFmpeg.
- **Push notifications:** Firebase Cloud Messaging for users who are offline.
- **Queued emails:** verification and password reset emails sent through BullMQ.

## Architecture

```text
chat-front (React) ──┐
                     ├── HTTP + Socket.IO ──> chat-api (NestJS) ──> PostgreSQL
chat-app (Flutter) ──┘                              │
                                                    ├── Redis + BullMQ (email queue, OTP, lockout)
                                                    ├── WhatsApp (Baileys) and Telegram (teleproto)
                                                    └── Firebase (push notifications)
```

## Status

| Area | Status |
| --- | --- |
| Backend: auth, tenants, roles, chat, channels | Implemented |
| WhatsApp and Telegram providers | Implemented in code; not yet verified against live accounts in this repository's test suite |
| Web client | Implemented: account flow, real-time chat, edit/delete/reactions, WhatsApp connection, admin panel |
| Mobile app | Implemented: account flow, real-time chat, attachments, push. Message edit, delete and reactions are not available yet |
| Instagram provider | Skeleton only |
| AI module | Disabled |

## Running locally

1. Start PostgreSQL and Redis (FFmpeg is needed for media conversion).
2. Follow the setup steps in [chat-api](https://github.com/SoaresAriel88/chat-api), then start it.
3. Start [chat-front](https://github.com/SoaresAriel88/chat-front) and/or [chat-app](https://github.com/SoaresAriel88/chat-app), pointing them to the API.
4. For push notifications, create your own Firebase project.

## Notes

- WhatsApp support uses Baileys, an unofficial library. Use it with your own accounts and check WhatsApp's terms before any production use.
- No session files, credentials or Firebase configuration are included in these repositories.

## Repository history

This repository is a clean snapshot of the project. The original development history was not published.

## Author

Ariel Soares Lobo · [LinkedIn](https://linkedin.com/in/ariel-soares772) · [GitHub](https://github.com/SoaresAriel88)
