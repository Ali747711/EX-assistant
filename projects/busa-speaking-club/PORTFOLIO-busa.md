# BUSA Speaking Club — Web Application

![React](https://img.shields.io/badge/React-19.1.0-61DAFB?logo=react&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-11.9.1-FFCA28?logo=firebase&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6.3.5-646CFF?logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-3.4.17-06B6D4?logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)

> A full-stack community management platform for Uzbek students in South Korea to organize English speaking sessions, manage events, and build a connected learning community.

---

## Table of Contents

1. [Overview](#overview)
2. [Live Demo](#live-demo)
3. [Key Features](#key-features)
4. [Technical Architecture](#technical-architecture)
5. [Tech Stack](#tech-stack)
6. [Database Design](#database-design)
7. [Authentication & Authorization](#authentication--authorization)
8. [Project Structure](#project-structure)
9. [Environment Configuration](#environment-configuration)
10. [Setup & Development](#setup--development)
11. [Deployment](#deployment)
12. [Skills Demonstrated](#skills-demonstrated)

---

## Overview

**BUSA Speaking Club (BSC)** is a full-stack web application built for the Busan Uzbek Students Association (BUSA) in South Korea. The platform bridges a real-world gap: Uzbek students pursuing English fluency needed a centralized space to discover speaking events, connect with mentors, and track their community's progress.

### The Problem

Student organizations managing events through scattered messaging apps (Telegram, Instagram DMs) face coordination challenges — registrations are tracked manually, event details get buried in chats, and there's no way to showcase community achievements.

### The Solution

A purpose-built web platform that gives both students and administrators a structured, reliable experience:

- **Students** discover and register for speaking sessions and events
- **Mentors** manage content, track registrations, and update the site without touching code
- **Administrators** control user roles, configure site-wide settings, and upload media — all from a dashboard

---

## Live Demo

- **Production URL:** Deployed on Vercel (continuous deployment from `main` branch)
- **Firebase Project Region:** `asia-northeast3` (Seoul, South Korea) — chosen for lowest latency to the target user base

---

## Key Features

### Public-Facing Features

| Feature                  | Description                                                                                                                |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| **Home Page**            | Hero section with call-to-action, dynamic success stories carousel fetched from Firestore                                  |
| **Event Browser**        | Upcoming events and sessions pulled from Firestore, displayed in card grid                                                 |
| **Interactive Calendar** | Date-picker calendar (react-calendar) showing sessions by date with clickable day selection                                |
| **Registration Modal**   | In-app registration form (no redirect) collecting 10+ fields; writes to Firestore and increments attendee count atomically |
| **Mentor Directory**     | Dynamic mentor profiles fetched from Firestore with contact info (email, Telegram, LinkedIn)                               |
| **Contact Page**         | Contact details loaded dynamically from site configuration; next session registration link auto-populated                  |
| **Success Stories**      | Student testimonials with ratings, universities, and achievements                                                          |
| **Responsive Design**    | Mobile-first layout with Tailwind CSS; admin sidebar collapses on small screens                                            |

### Admin / Mentor Dashboard

| Feature                     | Description                                                                                                                                    |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Dashboard Overview**      | Live stats: total sessions, total attendees, average session rating, upcoming session count                                                    |
| **Session Manager**         | Full CRUD for speaking sessions; fields include type (Zoom/In-Person), Zoom link, capacity, registration status                                |
| **Event Manager**           | Full CRUD for events (workshop, competition, networking) with photo upload per event                                                           |
| **Registration Manager**    | View all registrations with search and filter; displays full attendee profile per registration                                                 |
| **Photo Gallery**           | Drag-and-drop photo upload to Firebase Storage; metadata stored in Firestore; delete removes from both                                         |
| **Success Stories Manager** | Add/edit/delete student testimonials; mark as featured; upload student photos                                                                  |
| **User Manager**            | Assign and update user roles (member, mentor, admin) with audit trail                                                                          |
| **Content Manager (CMS)**   | Edit mentor profiles, contact information, site title/tagline, social links, and system settings — all stored in Firestore, no redeploy needed |
| **Setup Wizard**            | One-time, root-manager-only page for bulk-creating initial mentor accounts                                                                     |

---

## Technical Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        CLIENT                           │
│  React 19 SPA (Vite)                                    │
│                                                         │
│  ┌──────────────┐  ┌──────────────────────────────────┐ │
│  │  AuthContext │  │      SiteConfigContext           │ │
│  │  (roles,     │  │  (site settings loaded at        │ │
│  │   user state)│  │   startup from Firestore)        │ │
│  └──────────────┘  └──────────────────────────────────┘ │
│                                                         │
│  ┌──────────────────────────────────────────────────┐   │
│  │  React Router DOM v7                             │   │
│  │  Public Routes / Protected Routes (RBAC)         │   │
│  └──────────────────────────────────────────────────┘   │
└───────────────────────┬─────────────────────────────────┘
                        │ Firebase SDK (modular)
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
   ┌─────────────┐ ┌──────────┐ ┌──────────┐
   │  Firebase   │ │Firestore │ │Firebase  │
   │    Auth     │ │(NoSQL DB)│ │ Storage  │
   │  email/pwd  │ │8 colls.  │ │  (media) │
   │  Google SSO │ │          │ │          │
   └─────────────┘ └──────────┘ └──────────┘
```

### Architecture Decisions

- **Single-Page Application (SPA):** Vite + React gives fast HMR in development and optimized production builds. `vercel.json` rewrites all routes to `index.html` so client-side routing works correctly on hard refresh.
- **Code Splitting:** Vite's `manualChunks` separates vendor bundles (`vendor-react`, `vendor-firebase`, `vendor-ui`) so browsers can cache them independently across deployments.
- **BaaS (Backend as a Service):** Firebase eliminates the need for a custom API server. Auth, Firestore, and Storage are consumed directly from the client via the Firebase SDK.
- **Context API for Global State:** Two providers (`AuthContext`, `SiteConfigContext`) wrap the app. No Redux or Zustand needed — the data models are simple enough that Context + local component state is sufficient.
- **Database Region:** `asia-northeast3` (Seoul) was chosen deliberately to minimize Firestore read/write latency for users in South Korea.

---

## Tech Stack

| Technology                 | Version         | Role                       |
| -------------------------- | --------------- | -------------------------- |
| **React**                  | 19.1.0          | UI framework               |
| **Vite**                   | 6.3.5           | Build tool & dev server    |
| **React Router DOM**       | 7.6.2           | Client-side routing        |
| **Firebase**               | 11.9.1          | Auth, Firestore, Storage   |
| **react-firebase-hooks**   | 5.1.1           | Firebase state bindings    |
| **Tailwind CSS**           | 3.4.17          | Utility-first styling      |
| **PostCSS + Autoprefixer** | 8.5.6 / 10.4.21 | CSS processing pipeline    |
| **react-calendar**         | 6.0.0           | Interactive date picker    |
| **lucide-react**           | 0.523.0         | SVG icon library           |
| **ESLint**                 | 9.25.0          | Code linting (flat config) |
| **Vercel**                 | —               | Hosting & CI/CD            |
| **Firebase Hosting**       | —               | Firestore rules management |

### Design System (Tailwind)

| Token           | Value                  | Usage                      |
| --------------- | ---------------------- | -------------------------- |
| `primary`       | Red palette (50–900)   | Brand color, buttons, CTAs |
| `secondary`     | Amber palette (50–900) | Highlights, badges         |
| `accent`        | Blue palette (50–900)  | Links, info states         |
| `success`       | Green palette (50–900) | Confirmations, status      |
| Font: `sans`    | Inter                  | Body text                  |
| Font: `heading` | Poppins                | Headings, nav              |

---

## Database Design

### Firestore Collections

#### `users`

```
{
  email:        string,
  displayName:  string,
  role:         "admin" | "mentor" | "member",
  createdAt:    Timestamp,
  lastLogin:    Timestamp,
  createdBy:    string,       // "root-manager" | "auto-assignment" | "signup"
  updatedAt?:   Timestamp,
  updatedBy?:   string
}
```

#### `sessions`

```
{
  title:              string,
  description:        string,
  date:               Timestamp,
  time:               string,
  type:               "zoom" | "offline",
  location:           string,
  zoomLink?:          string,
  maxAttendees:       number,
  currentAttendees:   number,
  registrationStatus: "open" | "closed" | "waitlist",
  rating?:            number
}
```

#### `events`

```
{
  title:                string,
  description:          string,
  date:                 Timestamp,
  time:                 string,
  type:                 string,   // "workshop" | "competition" | "networking"
  location:             string,
  maxAttendees:         number,
  currentAttendees:     number,
  registrationStatus:   "open" | "closed" | "waitlist",
  registrationRequired: boolean,
  registrationLink:     string,
  photoUrl:             string
}
```

#### `registrations`

```
{
  firstName:             string,
  lastName:              string,
  email:                 string,
  phone:                 string,
  telegram?:             string,
  university:            string,
  major?:                string,
  yearOfStudy?:          string,
  englishLevel:          string,
  sessionId:             string,
  sessionTitle:          string,
  sessionDate:           Timestamp,
  registrationDate:      Timestamp,
  registrationStatus:    string
}
```

#### `mentors`

```
{
  name:       string,
  role:       string,
  university: string,
  major:      string,
  bio:        string,
  email:      string,
  linkedin?:  string,
  telegram?:  string
}
```

#### `photos`

```
{
  fileName:      string,
  url:           string,   // Firebase Storage download URL
  sessionTitle?: string,
  uploadedAt:    Timestamp,
  size:          number
}
```

#### `success-stories`

```
{
  studentName: string,
  university:  string,
  major:       string,
  yearOfStudy: string,
  story:       string,
  achievement: string,
  rating:      number,   // 1–5
  photoUrl:    string,
  featured:    boolean,
  createdAt:   Timestamp,
  updatedAt:   Timestamp
}
```

#### `siteConfig`

```
{
  siteTitle:              string,
  siteTagline:            string,
  siteDescription:        string,
  missionStatement:       string,
  logoUrl:                string,
  email:                  string,
  telegram:               string,
  phone:                  string,
  address:                string,
  googleFormUrl:          string,
  instagramUrl:           string,
  youtubeUrl:             string,
  maintenanceMode:        boolean,
  registrationEnabled:    boolean,
  maxSessionCapacity:     number,
  defaultSessionDuration: number,   // minutes
  emailNotifications:     boolean,
  telegramNotifications:  boolean,
  analyticsEnabled:       boolean,
  googleAnalyticsId:      string
}
```

---

## Authentication & Authorization

### Authentication Methods

- **Email/Password** via Firebase Auth (`signInWithEmailAndPassword`)
- **Google OAuth** via Firebase Auth popup (`signInWithPopup` + `GoogleAuthProvider`)
- **Email Registration** via `createUserWithEmailAndPassword`

### Three-Tier Role System

```
admin
  └── Full access: all admin pages + user management + root-only setup
mentor
  └── Access: sessions, events, photos, content, registrations, success stories
member
  └── Access: public pages only
```

### Role Assignment Logic (in `AuthContext.jsx`)

```javascript
// Priority 1: Root manager via environment variable
if (user.email === process.env.VITE_ROOT_MANAGER_EMAIL) → role = "admin"

// Priority 2: Firestore users collection
const userDoc = await getDoc(doc(db, "users", uid));
if (userDoc.exists()) → role = userDoc.data().role

// Priority 3: Auto-assign and create user document
// New users → role = "member"
// Legacy email list → role = "mentor"
```

### Protected Route Component

```jsx
// Usage in App.jsx
<Route
  path="/admin/*"
  element={
    <ProtectedRoute requireMentor={true}>
      <AdminLayout />
    </ProtectedRoute>
  }
>
  <Route index element={<Dashboard />} />
  <Route
    path="user-manager"
    element={
      <ProtectedRoute requireAdmin={true}>
        <UserManager />
      </ProtectedRoute>
    }
  />
</Route>

// Props: requireMentor | requireAdmin | requireRootManager
// Redirects: unauthenticated → /login | unauthorized → /unauthorized
```

### Auth Data Flow

```
Login Form
  → AuthContext.signInWithEmail() / signInWithGoogle()
    → Firebase Auth SDK
      → onAuthStateChanged listener fires
        → Fetch role from Firestore 'users' collection
          → Update user doc (lastLogin timestamp)
            → Set userRole state
              → Derive: isMentor, isAdmin, isRootManager
                → ProtectedRoute re-evaluates access
```

---

## Project Structure

```
src/
├── assets/
│   ├── react.svg
│   └── speaking-club-logo.jpeg
├── components/
│   ├── admin/
│   │   └── AdminLayout.jsx         # Sidebar layout wrapper for all admin pages
│   ├── auth/
│   │   └── ProtectedRoute.jsx      # RBAC route guard (requireMentor/Admin/RootManager)
│   ├── CallToAction.jsx
│   ├── EventCalendar.jsx           # react-calendar wrapper with event markers
│   ├── EventModal.jsx
│   ├── Footer.jsx                  # Dynamic footer from SiteConfigContext
│   ├── HeroSection.jsx
│   ├── LoadingSpinner.jsx
│   ├── MentorCard.jsx
│   ├── Navbar.jsx                  # Responsive nav with scroll detection
│   ├── RegistrationModal.jsx       # 10-field registration form → Firestore
│   ├── SessionCard.jsx
│   ├── SessionStats.jsx
│   ├── TravelBoard.jsx
│   ├── TravelBoardCard.jsx
│   └── index.js                    # Barrel exports
├── config/
│   └── firebase.js                 # Firebase app init: auth, db, storage, googleProvider
├── contexts/
│   ├── AuthContext.jsx             # Auth state + role system + auth methods
│   └── SiteConfigContext.jsx       # Global site config from Firestore w/ defaults
├── pages/
│   ├── admin/
│   │   ├── ContentManager.jsx      # CMS: mentors, contact info, site settings (1091 lines)
│   │   ├── Dashboard.jsx           # Stats overview + recent sessions
│   │   ├── EventManager.jsx        # CRUD events + photo upload
│   │   ├── PhotoUpload.jsx         # Firebase Storage gallery management
│   │   ├── RegistrationManager.jsx # View/search/filter all registrations
│   │   ├── SessionManager.jsx      # CRUD speaking sessions
│   │   ├── SuccessStoriesManager.jsx
│   │   └── UserManager.jsx         # Assign/update user roles
│   ├── About.jsx
│   ├── Contact.jsx
│   ├── Events.jsx
│   ├── Home.jsx
│   ├── Login.jsx                   # Split-screen: brand panel + auth form
│   ├── Mentors.jsx
│   ├── Sessions.jsx                # Calendar view of sessions
│   ├── Setup.jsx                   # One-time mentor account bootstrapper
│   └── Unauthorized.jsx
├── styles/
│   └── index.css
├── utils/
│   ├── createMentorAccounts.js     # Batch Firebase Auth account creation
│   └── googleFormsHelper.js        # Google Forms pre-fill URL generator
├── App.jsx                         # Route definitions
├── App.css
├── index.css
└── main.jsx                        # ReactDOM.createRoot entry point
```

---

## Environment Configuration

Create a `.env.local` file in the project root with the following variables:

```bash
# Firebase Project Configuration
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=

# Root admin email (gets auto-assigned 'admin' role on first login)
VITE_ROOT_MANAGER_EMAIL=
```

> All variables are prefixed with `VITE_` so Vite exposes them to the browser bundle via `import.meta.env`.

---

## Setup & Development

```bash
# 1. Clone the repository
git clone <repo-url>
cd uzkorea-speak-club

# 2. Install dependencies
npm install

# 3. Configure environment
cp .env.example .env.local
# Fill in your Firebase project credentials

# 4. Start development server
npm run dev
# → http://localhost:5173

# 5. Build for production
npm run build

# 6. Preview production build locally
npm run preview

# 7. Lint
npm run lint
```

---

## Deployment

### Vercel (Frontend)

The app deploys automatically to Vercel on every push to `main`.

`vercel.json` configuration:

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }],
  "headers": [
    {
      "source": "/assets/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

- **SPA Routing:** All paths rewrite to `index.html`, letting React Router handle navigation client-side.
- **Asset Caching:** Hashed Vite output files are cached for 1 year with `immutable`, eliminating unnecessary re-downloads.

### Firebase (Backend)

Firestore security rules are managed in `firestore.rules`. The database is in the `asia-northeast3` region (Seoul) to minimize latency for users in South Korea.

```bash
# Deploy Firestore rules
firebase deploy --only firestore:rules
```

---

## Skills Demonstrated

### Frontend

- **React 19** — Functional components, hooks (`useState`, `useEffect`, `useContext`), Context API for global state
- **React Router DOM v7** — Nested routes, `<Outlet>`, `useNavigate`, `useLocation`, `<Navigate>`
- **Tailwind CSS** — Custom design system with extended theme (colors, fonts), responsive breakpoints, JIT mode
- **Component Architecture** — Reusable components with prop-driven behavior, barrel exports, layout composition

### Backend / Infrastructure

- **Firebase Authentication** — Email/password and Google OAuth with `onAuthStateChanged` listener for persistent sessions
- **Cloud Firestore** — NoSQL document modeling, compound queries (`orderBy`, `where`, `limit`), real-time reads, batch writes
- **Firebase Cloud Storage** — File uploads with `uploadBytes` and `getDownloadURL`, coordinated with Firestore metadata
- **Role-Based Access Control (RBAC)** — Three-tier role system enforced both at the route level and within components

### Architecture & Engineering

- **Code Splitting** — Vite `manualChunks` for vendor bundles; separate chunks for React, Firebase, and UI libraries
- **BaaS Architecture** — Firebase as a serverless backend eliminates API server maintenance
- **Infrastructure-Aware Choices** — Database region selected based on user geography
- **Environment Management** — Vite environment variables with `.env.example` template for team onboarding
- **CI/CD** — Automatic Vercel deployment pipeline on `main` branch push

### Developer Experience

- **ESLint 9** (flat config) with React Hooks and React Refresh plugins
- **Modular Firebase SDK** — Tree-shakeable imports (`firebase/auth`, `firebase/firestore`, `firebase/storage`)
- **Separation of Concerns** — Config in `/config`, contexts in `/contexts`, utilities in `/utils`, components in `/components`

---

Project url: https://busa-speaking-club.vercel.app/

_Built for real users. Deployed to production. Maintained by a student developer._
