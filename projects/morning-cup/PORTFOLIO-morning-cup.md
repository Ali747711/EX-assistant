# Morning-cup — Full-Stack E-Commerce Backend

> A production-ready REST API and real-time chat backend for a Korean coffee brand demo app, built with Node.js, TypeScript, MongoDB, and Socket.io.

---

## Overview

Morning-cup is a full-featured e-commerce backend that powers an online coffee shop platform. It handles everything from user authentication and product management to real-time customer support chat. The project was built to demonstrate scalable backend architecture, secure API design, and WebSocket-based real-time communication — all containerized with Docker and deployable to cloud platforms.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 20.x |
| Language | TypeScript 5.x |
| Framework | Express.js 5.x |
| Database | MongoDB 7.x (Mongoose ODM) |
| Real-time | Socket.io 4.x |
| Auth | JWT via httpOnly cookies |
| File Storage | Cloudinary |
| Rate Limiting | Upstash Redis |
| Security | Helmet, bcryptjs, CORS |
| Templating | EJS (Admin SSR panel) |
| Containerization | Docker + docker-compose |
| Deployment | Render, Hostinger |

---

## Key Features

### Authentication & Security
- JWT-based authentication stored in **httpOnly cookies** to prevent XSS token theft
- Passwords hashed with **bcryptjs**
- **Helmet** for HTTP security headers
- **CORS** restricted to allowed origins
- Rate limiting on all endpoints via **Upstash Redis**
- Input validation on all API boundaries

### User Management
- Registration, login, and profile management
- Multiple delivery address support
- Saved payment methods
- Role-based access: `USER` vs `ADMIN`

### Product System
- Full CRUD for products with category support
- Search and filter functionality
- Product review and rating system
- Image uploads via **Cloudinary** (Multer stream pipeline)

### Order & Cart
- Shopping cart (add, update, remove items)
- Order creation and tracking
- Order item breakdown

### Real-time Chat (WebSocket)
- **Socket.io** server integrated into the HTTP server
- JWT-authenticated socket connections
- Per-user conversation rooms
- Admin dashboard real-time listener (`admin:dashboard` room)
- Typing indicators (`typing:start` / `typing:stop`)
- Message read receipts with unread count tracking
- Admin can resolve/close conversations
- Persistent message storage in MongoDB

### Admin Panel (SSR)
- Server-side rendered EJS views
- Session-based admin authentication
- Dashboards for: Users, Products, Orders, Messages
- Real-time conversation management

---

## Architecture

```
Client (REST / Socket.io)
        ↓
    Express App
        ↓
 ┌──────────────┐
 │  Middlewares │  Auth, Rate Limit, Helmet, CORS
 └──────────────┘
        ↓
 ┌──────────────┐
 │   Routers    │  /user /product /order /address /payment /message /admin
 └──────────────┘
        ↓
 ┌──────────────┐
 │ Controllers  │  Input parsing, HTTP response
 └──────────────┘
        ↓
 ┌──────────────┐
 │   Services   │  Business logic, DB queries
 └──────────────┘
        ↓
 ┌──────────────┐
 │   Mongoose   │  Models: User, Product, Order, OrderItem,
 │   Schemas    │          Address, Payment, ProductReview,
 └──────────────┘          Conversation, Message, View
        ↓
     MongoDB

─────────────────────────────
Socket.io (same HTTP server)
─────────────────────────────
Socket Auth Middleware (JWT)
        ↓
  Event Handlers
  user:join → user:send_message → admin:send_message
  mark_read → typing:start/stop → admin:resolve
        ↓
  MessageService (shared with REST layer)
        ↓
     MongoDB
```

---

## API Endpoints

| Method | Route | Description | Auth |
|---|---|---|---|
| GET | `/health` | Health check | No |
| POST | `/user/signup` | Register | No |
| POST | `/user/login` | Login | No |
| GET | `/user/me` | Get profile | Yes |
| PATCH | `/user/update` | Update profile | Yes |
| GET | `/product` | List products | No |
| POST | `/product/create` | Create product | Admin |
| PATCH | `/product/:id` | Update product | Admin |
| DELETE | `/product/:id` | Delete product | Admin |
| GET | `/order` | Get orders | Yes |
| POST | `/order/create` | Place order | Yes |
| GET | `/address` | Get addresses | Yes |
| POST | `/address/create` | Add address | Yes |
| GET | `/payment` | Get payment methods | Yes |
| POST | `/payment/create` | Add payment method | Yes |
| GET | `/message/conversation` | Get/create conversation | Yes |
| GET | `/message/messages` | Get messages (paginated) | Yes |
| GET | `/message/unread-count` | Get unread count | Yes |

---

## Real-time Socket Events

### Client → Server
| Event | Description |
|---|---|
| `user:join` | Join personal conversation room |
| `user:send_message` | Send a message |
| `admin:join` | Join admin dashboard room |
| `admin:send_message` | Admin replies to user |
| `mark_read` | Mark messages as read |
| `typing:start` | Broadcast typing indicator |
| `typing:stop` | Stop typing indicator |
| `admin:resolve` | Close a conversation |

### Server → Client
| Event | Description |
|---|---|
| `conversation:joined` | Conversation data on join |
| `message:new` | New message broadcast |
| `messages:read` | Read receipt update |
| `typing:start/stop` | Typing indicator relay |
| `conversation:updated` | Metadata/unread count update |
| `conversation:resolved` | Conversation closed |

---

## Database Schemas

- **User** — auth info, role, profile image
- **Product** — name, price, category, images, stock
- **ProductReview** — rating, comment, user ref
- **Order** — status, total, user ref
- **OrderItem** — product, quantity, price snapshot
- **Address** — street, city, country, user ref
- **Payment** — method type, details, user ref
- **Conversation** — user/admin ref, status, unread counts, last message
- **Message** — content, sender type, read status, attachments
- **View** — product view tracking

---

## Project Structure

```
src/
├── app.ts                  # Express app setup
├── server.ts               # HTTP + Socket.io server entry
├── controllers/            # Request handlers
├── services/               # Business logic
├── schemas/                # Mongoose models
├── routes/                 # Express routers
├── middlewares/            # Auth, rate limit, etc.
├── socket/                 # Socket.io server & manager
├── libs/                   # Types, enums, utilities, errors
└── views/                  # EJS admin panel templates
public/
└── admin/                  # Admin panel CSS & JS assets
```

---

## Deployment

The project supports multiple deployment targets:

- **Render** — via `render.yaml` (Web Service, Node environment)
- **Hostinger** — via `hostinger.json`
- **Docker** — `Dockerfile` + `docker-compose.yml` for containerized local or cloud deployment

Build pipeline: TypeScript compile → copy EJS views & public assets → run `dist/server.js`

---

## Running Locally

```bash
# Install dependencies
npm install

# Set environment variables
cp .env.example .env

# Development (hot reload)
npm run dev

# Production build
npm run build && npm start

# Docker
docker-compose up
```

---

## What I Learned / Highlights

- Architecting a layered Node.js backend (routes → controllers → services → models)
- Integrating Socket.io on the same HTTP server as Express without port conflicts
- Designing role-aware authorization (user vs admin) at the service layer
- Streaming file uploads directly to Cloudinary without saving to disk
- Using Upstash Redis for serverless-compatible rate limiting
- Building a server-side rendered admin panel alongside a REST API in the same codebase
- Containerizing a multi-service app with Docker and docker-compose

---

*Made with ☕ by Ali Nabi (Nabiev)*
