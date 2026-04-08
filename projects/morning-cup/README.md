# Morning Cup -- Coffee E-Commerce Platform

Full-stack e-commerce platform for a coffee shop with customer storefront, real-time chat support, and server-side admin dashboard.

**Status:** Active
**Stack:** React 18, TypeScript, Redux Toolkit, Tailwind CSS, HeroUI (frontend) / Node.js, Express 5, TypeScript, MongoDB, Socket.io, Cloudinary, Upstash Redis (backend)
**Deployment:** Docker + Nginx (frontend), Render/Hostinger (backend)
**Key features:**
- Customer: Product browsing, cart with localStorage persistence, multi-step checkout, order tracking, loyalty points, real-time notifications
- Backend: Layered architecture (routes -> controllers -> services -> models), JWT in httpOnly cookies, real-time chat with Socket.io (typing indicators, read receipts, admin dashboard), rate limiting via Upstash Redis, SSR admin panel (EJS)
- DevOps: Docker multi-stage build, docker-compose orchestration, Nginx serving static assets

**Portfolio docs:** See `PORTFOLIO-morning-cup.md` (frontend) and `PORTFOLIO-morning-cup-backend.md` (backend) for full technical breakdowns.
