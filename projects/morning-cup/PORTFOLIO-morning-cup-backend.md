# Morning Cup — Full-Stack Coffee Ordering Platform

Morning Cup is a production-ready, full-stack e-commerce platform built for a coffee shop,
featuring a complete customer-facing storefront and a separate server-side admin dashboard.
The application handles the full order lifecycle — from browsing and cart management to
checkout, payment, and order tracking.

## Customer Features

- Browse products by category with detailed product pages accessible to all users
- Real-time shopping cart with localStorage persistence across sessions
- Multi-step checkout flow with saved delivery addresses and payment methods
- Order placement with live status tracking — In Progress, Completed, and Cancelled
- Full order history with filtering
- User profile management including photo upload via Cloudinary
- Loyalty points system with a public top members leaderboard and individual member profiles
- Real-time order notifications powered by Socket.io

## Admin Dashboard

- Server-side rendered admin panel (EJS) for managing products, orders, and users
- Role-based access control separating customer and admin permissions

## Technical Highlights

- JWT authentication with session persistence, protected routes, and a global Axios
  interceptor handling token injection, session expiry, and error feedback
- Redux Toolkit for server-side data state, React Context for UI and session state
- Responsive mobile-first design built entirely with Tailwind CSS and HeroUI
- Rate limiting via Upstash Redis to protect public API endpoints
- Containerized with Docker using a multi-stage build — Node.js for compiling,
  Nginx for serving static assets in production
- Deployed on a Linux VPS with custom domain, DNS configuration, SSL, and firewall rules

## Tech Stack

| Layer          | Technologies                                                       |
| -------------- | ------------------------------------------------------------------ |
| Frontend       | React 18, TypeScript, Redux Toolkit, React Router, Tailwind CSS    |
| UI             | HeroUI, Hugeicons, SweetAlert2                                     |
| Backend        | Node.js, Express, TypeScript, JWT, Socket.io                       |
| Database       | MongoDB, Mongoose                                                  |
| Media          | Cloudinary                                                         |
| Rate Limiting  | Upstash Redis                                                      |
| Infrastructure | Docker, Nginx, Linux VPS                                           |
