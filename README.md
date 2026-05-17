# Realtime Multiplayer Virtual Workspace Platform

A realtime multiplayer virtual-space platform inspired by Gather Town where users can move through shared rooms, interact using synchronized avatars, and experience low-latency communication powered by WebSockets.

The project focuses on realtime systems, multiplayer synchronization, room-based communication, and scalable backend architecture using modern full-stack technologies.

---

# Features

- Realtime multiplayer avatar movement
- Shared virtual rooms and spaces
- WebSocket-based low-latency communication
- Room-based player synchronization
- Proximity-based update broadcasting
- Persistent room and player management
- Scalable backend service separation
- Concurrent user session handling
- Realtime presence and activity updates
- Modular backend architecture

---

# Tech Stack

## Frontend
- React.js
- TypeScript

## Backend
- Node.js
- Express.js
- WebSockets

## Database
- PostgreSQL
- Prisma ORM

---

# Problem Statement

Traditional collaboration platforms rely heavily on static interfaces and lack natural realtime interaction. This project aims to simulate a virtual workspace where users can move freely inside shared spaces and interact with nearby participants in realtime.

The platform explores challenges commonly found in multiplayer systems such as:
- realtime synchronization
- room-based communication
- connection lifecycle management
- scalable event broadcasting
- concurrent user handling

---

# System Architecture

```text
Client (React + TypeScript)
        │
        ├── REST APIs (HTTP Service)
        │       ├── Authentication
        │       ├── Room Management
        │       └── Space Persistence
        │
        └── WebSocket Service
                ├── Player Movement
                ├── Realtime Synchronization
                ├── Room Broadcasting
                └── Presence Updates

PostgreSQL + Prisma ORM
