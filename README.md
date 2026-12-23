# Talkr
Real-time, room-based chat app built with ASP.NET Core 8, SignalR, EF Core, and SQL Server. Supports authentication, message persistence, online presence, and message history. Containerized with Docker Compose.

## Tech Decisions

**Why SignalR over raw WebSocket?**

SignalR negotiates transport automatically (WebSocket → SSE → long polling) and provides groups, reconnection, and typed hubs out of the box. Trade-off: .NET-centric; non-.NET clients need the SignalR client library.

## Status
In progress — chat UI connects to the hub and broadcasts messages.

## Features

- [x] Broadcast messaging
- [ ] User authentication
- [ ] Room-based messaging
- [ ] Online presence
- [ ] Message persistence
- [ ] Message history on join
- [ ] Docker deployment

## How to Run

```bash
dotnet run
