# PedroNext — Real Estate Marketplace Platform

![Next.js](https://img.shields.io/badge/Next.js-16.1.6-black?style=flat-square&logo=next.js)
![React](https://img.shields.io/badge/React-18.2.0-61DAFB?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss)
![Apollo GraphQL](https://img.shields.io/badge/Apollo_Client-4.1.4-311C87?style=flat-square&logo=apollographql)
![GraphQL](https://img.shields.io/badge/GraphQL-16.12.0-E10098?style=flat-square&logo=graphql)
![Docker](https://img.shields.io/badge/Docker-Supported-2496ED?style=flat-square&logo=docker)

> A modern, editorial-luxury real estate marketplace for browsing, listing, and managing properties — with real-time messaging, a community board, and a full-featured admin panel.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Live Demo & Screenshots](#2-live-demo--screenshots)
3. [Key Features](#3-key-features)
4. [Tech Stack](#4-tech-stack)
5. [System Architecture](#5-system-architecture)
6. [Feature Deep-Dives](#6-feature-deep-dives)
7. [Data Models](#7-data-models)
8. [GraphQL API Coverage](#8-graphql-api-coverage)
9. [Admin Dashboard](#9-admin-dashboard)
10. [Authentication & Authorization](#10-authentication--authorization)
11. [Real-Time Messaging](#11-real-time-messaging)
12. [UI/UX Design System](#12-uiux-design-system)
13. [Project Structure](#13-project-structure)
14. [Getting Started](#14-getting-started)
15. [Skills Demonstrated](#15-skills-demonstrated)
16. [Future Improvements](#16-future-improvements)

---

## 1. Project Overview

**PedroNext** is a full-stack real estate marketplace platform connecting property seekers, sellers, agents, and admins in a single cohesive product. The platform targets the editorial luxury market segment — clean, image-forward, and content-first.

### What the Platform Does

| Actor     | Capabilities                                                             |
| --------- | ------------------------------------------------------------------------ |
| **Guest** | Browse properties, view agents, read community articles                  |
| **User**  | Save favourites, write articles, send messages, manage profile           |
| **Agent** | List and manage properties, receive followers, engage with the community |
| **Admin** | Moderate users/properties/articles/comments via a dedicated dashboard    |

### Technical Scope

- **Frontend-only** architecture consuming an external GraphQL API (`localhost:3005`)
- **21 route pages** spanning public content, authenticated dashboards, and admin panel
- **70+ React components** with a consistent design language
- **Real-time** WebSocket notifications and private messaging
- **Docker-ready** with `Dockerfile` + `docker-compose.yaml` for containerised deployment

---

## 2. Live Demo & Screenshots

> _Add deployment URL and screenshot assets here for final portfolio submission._

| Section           | Description                                                                           |
| ----------------- | ------------------------------------------------------------------------------------- |
| Homepage          | Hero section with full-bleed image, animated search bar, featured properties carousel |
| Property Listings | Filterable grid with Google Maps toggle                                               |
| Property Detail   | Full gallery, comment thread, embedded map, agent contact card                        |
| Community Board   | Article feed with category filters, pagination, like/comment system                   |
| User Dashboard    | Tabbed dashboard — My Properties, Favourites, Articles, Messages                      |
| Admin Dashboard   | Stat cards, recent activity feeds, user/property/article management tables            |

---

## 3. Key Features

### Property Marketplace

- Browse properties with advanced multi-filter search (location, type, price range, beds, rooms, year built)
- Full property detail page with image gallery (Swiper carousel), embedded Google Map, comments, and agent info
- Property type support: Apartment, House, Villa, Shop, Office
- Like/favourite properties (toggleable, persisted to backend)
- Sort by: newest, highest price, most popular

### User & Agent System

- Three membership roles: `USER`, `AGENT`, `ADMIN` with different permissions
- Public agent directory with rankings, listing counts, and follow/unfollow
- Public member profile pages displaying their properties, followers, and following lists
- Rank-based progression system reflected in badges

### Community Board

- Publish and read articles across categories: `FREE`, `RECOMMEND`, `NEWS`, `HUMOR`
- Comment on articles; like articles and properties
- Pagination, category filtering, and sort by date / likes / views

### Real-Time Private Messaging

- WebSocket-powered direct messaging between members
- Auto-reconnect logic (max 5 retries, 3-second intervals)
- Token-authenticated WebSocket connection
- Toast notifications for incoming messages (smart skip if conversation already open)
- Unread notification count badge on navbar bell icon

### User Dashboard (My Page)

- My Properties — create, view, and manage own listings
- My Favourites — liked/saved properties
- Recently Visited — browsing history
- My Articles — authored community posts
- My Messages — private inbox
- Profile editor with avatar upload and image compression

### Admin Dashboard

- Platform-wide statistics: total users, properties, articles, comments
- Full CRUD management with status transitions for users, properties, and articles
- Comment moderation panel
- Detail modals with image galleries and engagement stats
- Role-based access guard (redirects non-admins)

### Additional Features

- Dark mode with complete oklch-based colour system
- Client-side image compression before upload (`browser-image-compression`)
- Skeleton loading states throughout for perceived performance
- Scroll-to-top progress indicator
- 404 error page
- Docker support for containerised deployment

---

## 4. Tech Stack

### Core Framework

| Technology     | Version | Role                                                    |
| -------------- | ------- | ------------------------------------------------------- |
| **Next.js**    | 16.1.6  | React framework — Pages Router, SSR, file-based routing |
| **React**      | 18.2.0  | UI component library                                    |
| **TypeScript** | 5.x     | Static typing — strict mode enabled                     |

### Data & State Management

| Technology                     | Version | Role                                           |
| ------------------------------ | ------- | ---------------------------------------------- |
| **Apollo Client**              | 4.1.4   | GraphQL client with normalised cache           |
| **apollo-upload-client**       | 19.0.0  | Multipart file uploads over GraphQL            |
| **subscriptions-transport-ws** | 0.11.0  | WebSocket subscriptions for real-time features |
| **GraphQL**                    | 16.12.0 | Query language runtime                         |

### Styling & UI

| Technology                   | Version | Role                                      |
| ---------------------------- | ------- | ----------------------------------------- |
| **Tailwind CSS**             | v4      | Utility-first CSS with PostCSS v4 engine  |
| **shadcn/ui**                | 3.8.4   | Accessible, unstyled component primitives |
| **Radix UI**                 | 1.4.3   | Low-level component foundation for shadcn |
| **class-variance-authority** | 0.7.1   | Component variant generation              |
| **tailwind-merge**           | 3.5.0   | Intelligent Tailwind class deduplication  |
| **clsx**                     | 2.1.1   | Conditional className construction        |
| **next-themes**              | 0.4.6   | Dark / light mode management              |
| **tw-animate-css**           | 1.4.0   | Additional animation utilities            |

### Icons

| Package                        | Version | Set Size             |
| ------------------------------ | ------- | -------------------- |
| **@hugeicons/react**           | 1.1.5   | 3,800+ icons         |
| **@hugeicons/core-free-icons** | 3.1.1   | Free icon subset     |
| **lucide-react**               | 0.563.0 | 563+ clean SVG icons |
| **@tabler/icons-react**        | 3.37.1  | 5,000+ stroke icons  |

### UX & Animations

| Technology | Version | Role                                          |
| ---------- | ------- | --------------------------------------------- |
| **motion** | 12.34.3 | Framer Motion v12 successor — page animations |
| **swiper** | 12.1.1  | Touch-friendly carousel for image galleries   |
| **sonner** | 2.0.7   | Toast notification system                     |

### Integrations

| Technology                    | Version | Role                                         |
| ----------------------------- | ------- | -------------------------------------------- |
| **@react-google-maps/api**    | 2.20.8  | Property location maps                       |
| **browser-image-compression** | 2.0.2   | Client-side image optimisation before upload |
| **axios**                     | 1.13.5  | HTTP client for REST calls                   |
| **jwt-decode**                | 4.0.0   | Decode JWT tokens client-side                |
| **js-cookie**                 | 3.0.5   | Cookie read/write for auth token storage     |

### Development & Tooling

| Technology                  | Version | Role                        |
| --------------------------- | ------- | --------------------------- |
| **ESLint**                  | 9       | Code linting                |
| **eslint-config-next**      | 16.1.6  | Next.js-specific lint rules |
| **Docker / docker-compose** | —       | Containerised deployment    |

---

## 5. System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        BROWSER CLIENT                          │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Next.js 16 (Pages Router)                   │  │
│  │                                                          │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │  │
│  │  │  Public  │  │  Auth'd  │  │  Admin   │  │  My    │  │  │
│  │  │  Pages   │  │  Pages   │  │  Panel   │  │  Page  │  │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └────────┘  │  │
│  │                                                          │  │
│  │  ┌─────────────────────────────────────────────────┐    │  │
│  │  │           Apollo Client v4                      │    │  │
│  │  │  ┌───────────┐  ┌───────────┐  ┌────────────┐  │    │  │
│  │  │  │ InMemory  │  │ Auth Link │  │ Error Link │  │    │  │
│  │  │  │   Cache   │  │ (JWT)     │  │ (logging)  │  │    │  │
│  │  │  └───────────┘  └───────────┘  └────────────┘  │    │  │
│  │  │  ┌────────────────────────────────────────────┐ │    │  │
│  │  │  │        Reactive Variables (global state)   │ │    │  │
│  │  │  │  userVar  │  notifCountVar  │  socketVar   │ │    │  │
│  │  │  └────────────────────────────────────────────┘ │    │  │
│  │  └─────────────────────────────────────────────────┘    │  │
│  └──────────────────────────────────────────────────────────┘  │
└──────────┬───────────────────────────────┬─────────────────────┘
           │ HTTP/GraphQL (port 3005)       │ WebSocket (ws://3005)
           ▼                               ▼
┌──────────────────────┐       ┌────────────────────────┐
│   GraphQL API Server │       │  WebSocket Server      │
│  (external backend)  │       │  Real-time messaging   │
│                      │       │  & notifications       │
│  Queries / Mutations │       │  Token-authenticated   │
│  File Uploads        │       │  Auto-reconnect        │
└──────────────────────┘       └────────────────────────┘
```

### Data Flow

```
User Action
    │
    ▼
React Component
    │
    ├─── Apollo useQuery / useMutation
    │         │
    │         ├─── Auth Link attaches JWT from cookie
    │         ├─── Upload Link handles multipart files
    │         └─── HTTP → GraphQL API
    │
    └─── WebSocket (via useSocket hook)
              │
              ├─── "notification" event → update notifCountVar
              └─── Sonner toast for incoming messages
```

---

## 6. Feature Deep-Dives

### 6.1 Apollo Client Configuration

The Apollo Client is configured with a split link chain to handle both regular requests and file uploads, with JWT injection at the network layer:

```typescript
// apollo/client.ts (simplified)
const authLink = new ApolloLink((operation, forward) => {
  const token = getJwtToken();
  operation.setContext({
    headers: { Authorization: token ? `Bearer ${token}` : "" },
  });
  return forward(operation);
});

const uploadLink = new createUploadLink({
  uri: process.env.NEXT_PUBLIC_GRAPHQL_URL,
});

const client = new ApolloClient({
  link: from([authLink, errorLink, uploadLink]),
  cache: new InMemoryCache(),
});
```

**Reactive Variables** provide a lightweight global state alternative to Redux:

```typescript
// apollo/store.ts
export const userVar = makeVar<Member | null>(null);
export const notifCountVar = makeVar<number>(0);
export const socketVar = makeVar<WebSocket | null>(null);
```

### 6.2 WebSocket Real-Time Messaging

Custom `useSocket` hook manages the WebSocket lifecycle:

- Connects on user login with `?token=<jwt>` for server-side auth
- Handles `notification` events to increment the badge count and show a toast
- Exponential-style reconnect: max 5 attempts with 3-second gaps
- Intelligently skips toast if the user is already viewing that conversation

### 6.3 Property Filtering System

Property filters update the Next.js router query params, making filter state shareable via URL:

- **Location** — multi-select checkboxes (city/district)
- **Type** — multi-select (Apartment, House, Villa, Shop, Office)
- **Price** — range slider or dropdown
- **Bedrooms / Rooms** — numbered selector buttons
- **Year Built** — numeric range
- **Barter** — boolean toggle
- **Rent** — boolean toggle

All filter changes call `router.push` with updated query params, and the GraphQL query reads from `router.query`.

### 6.4 Image Upload with Compression

Before uploading property images or avatars, the browser compresses them client-side:

```typescript
import imageCompression from "browser-image-compression";

const options = { maxSizeMB: 1, maxWidthOrHeight: 1920, useWebWorker: true };
const compressedFile = await imageCompression(file, options);
// Then sent via Apollo Upload mutation as multipart/form-data
```

### 6.5 Admin Role Guard

`AdminLayout` checks the Apollo reactive user state on mount and redirects:

```typescript
useEffect(() => {
  const user = userVar();
  if (!user || user.memberType !== MemberType.ADMIN) {
    router.push("/");
  }
}, []);
```

---

## 7. Data Models

The project uses strict TypeScript interfaces across all entities:

### Property

```typescript
interface Property {
  _id: string;
  propertyType: "APARTMENT" | "HOUSE" | "VILLA" | "SHOP" | "OFFICE";
  propertyStatus: "ACTIVE" | "SOLD" | "DELETE";
  propertyLocation: string; // City/district
  propertyAddress: string;
  propertyTitle: string;
  propertyPrice: number; // In local currency
  propertySquare: number; // Square metres
  propertyBeds: number;
  propertyRooms: number;
  propertyImages: string[]; // Array of image filenames
  propertyDesc?: string;
  propertyBarter: boolean;
  propertyRent: boolean;
  propertyViews: number;
  propertyLikes: number;
  propertyComments: number;
  propertyRank: number;
  memberId: string;
  soldAt?: Date;
  constructedAt?: Date;
  createdAt: Date;
  updatedAt: Date;
  meLiked?: { memberId: string; likeRefId: string; myFavorite: boolean }[];
  memberData?: Member; // Aggregated from members collection
}
```

### Member

```typescript
interface Member {
  _id: string;
  memberType: "USER" | "AGENT" | "ADMIN";
  memberStatus: "ACTIVE" | "BLOCKED" | "DELETE";
  memberNick: string;
  memberPhone: string;
  memberFullName?: string;
  memberImage?: string;
  memberAddress?: string;
  memberDesc?: string;
  memberProperties: number;
  memberRank: number;
  memberArticles: number;
  memberPoints: number;
  memberLikes: number;
  memberViews: number;
  memberFollowers?: number;
  memberFollowings?: number;
  memberWarnings: number;
  memberBlocks: number;
  createdAt: Date;
  updatedAt: Date;
  accessToken?: string; // Returned only on login
  meLiked?: MeLiked[];
  meFollowed?: MeFollowed[];
}
```

### Board Article

```typescript
interface BoardArticle {
  _id: string;
  articleCategory: "FREE" | "RECOMMEND" | "NEWS" | "HUMOR";
  articleStatus: "ACTIVE" | "BLOCKED" | "DELETE";
  articleTitle: string;
  articleContent: string;
  articleImage?: string;
  articleViews: number;
  articleLikes: number;
  memberId: string;
  createdAt: Date;
  updatedAt: Date;
  memberData?: Pick<Member, "memberNick" | "memberImage">;
  meLiked?: MeLiked[];
}
```

### Message

```typescript
interface Message {
  _id: string;
  senderid: string;
  receiverId: string;
  messageText: string;
  messageStatus: "WAIT" | "READ";
  createdAt: Date;
  senderData?: Pick<Member, "memberNick" | "memberImage">;
}
```

---

## 8. GraphQL API Coverage

### User Queries

| Operation              | Description                                            |
| ---------------------- | ------------------------------------------------------ |
| `GET_PROPERTIES`       | Paginated property list with filter/sort options       |
| `GET_PROPERTY`         | Single property by ID with aggregated member data      |
| `GET_AGENTS`           | Paginated agent list with sort and search              |
| `GET_MEMBER`           | Single member profile by ID                            |
| `GET_BOARD_ARTICLES`   | Paginated article list with category filter            |
| `GET_BOARD_ARTICLE`    | Single article by ID                                   |
| `GET_COMMENTS`         | Comments for a property or article (by `CommentGroup`) |
| `GET_MESSAGES`         | Paginated conversation between two members             |
| `GET_MY_NOTIFICATIONS` | Current user's notification history                    |

### User Mutations

| Operation               | Description                                   |
| ----------------------- | --------------------------------------------- |
| `LOGIN`                 | Authenticate with nick/phone + password → JWT |
| `SIGN_UP`               | Register new account (USER or AGENT)          |
| `UPDATE_MEMBER`         | Update own profile fields + avatar            |
| `CREATE_PROPERTY`       | List a new property with images               |
| `UPDATE_PROPERTY`       | Edit own property details/status              |
| `LIKE_TARGET_PROPERTY`  | Toggle property like/favourite                |
| `LIKE_TARGET_MEMBER`    | Toggle member like                            |
| `SUBSCRIBE`             | Follow a member                               |
| `UNSUBSCRIBE`           | Unfollow a member                             |
| `CREATE_COMMENT`        | Comment on property or article                |
| `CREATE_BOARD_ARTICLE`  | Publish new community article                 |
| `UPDATE_BOARD_ARTICLE`  | Edit own article                              |
| `LIKE_BOARD_ARTICLE`    | Toggle article like                           |
| `UPDATE_MESSAGE_STATUS` | Mark message as READ                          |
| `UPDATE_NOTIFICATION`   | Mark notification as seen                     |

### Admin Queries

| Operation                         | Description                             |
| --------------------------------- | --------------------------------------- |
| `GET_ALL_MEMBERS_BY_ADMIN`        | All members with pagination and filters |
| `GET_ALL_PROPERTIES_BY_ADMIN`     | All properties with full detail         |
| `GET_ALL_BOARD_ARTICLES_BY_ADMIN` | All articles with moderation controls   |

### Admin Mutations

| Operation                       | Description               |
| ------------------------------- | ------------------------- |
| `UPDATE_MEMBER_BY_ADMIN`        | Change member status/type |
| `UPDATE_PROPERTY_BY_ADMIN`      | Change property status    |
| `UPDATE_BOARD_ARTICLE_BY_ADMIN` | Change article status     |

---

## 9. Admin Dashboard

The admin panel is a self-contained section with its own layout, separate from the public site.

### Layout (`components/layouts/AdminLayout.tsx`)

```
┌─────────────────────────────────────────────────────────────┐
│  TOP BAR   [Search]                      [Bell] [Avatar]    │
├──────────────────┬──────────────────────────────────────────┤
│                  │                                          │
│  SIDEBAR         │   MAIN CONTENT AREA                      │
│  (dark, 240px)   │                                          │
│                  │   ┌────────┐ ┌────────┐ ┌────────┐       │
│  Dashboard       │   │ Users  │ │ Props  │ │Articles│       │
│  Users           │   │  1,234 │ │  567   │ │  890   │       │
│  Properties      │   └────────┘ └────────┘ └────────┘       │
│  Articles        │                                          │
│  Comments        │   Recent Activity (3-column grid)        │
│  Profile         │   ┌──────────┐ ┌──────────┐ ┌────────┐  │
│                  │   │ Latest   │ │ Latest   │ │ Latest │  │
│  ─────────────── │   │ Members  │ │ Props    │ │ Articles│  │
│  [User Card]     │   └──────────┘ └──────────┘ └────────┘  │
│  [Online dot]    │                                          │
└──────────────────┴──────────────────────────────────────────┘
```

### Dashboard Stats (`pages/admin/index.tsx`)

Four stat cards with gradient top borders, each showing a platform-wide count:

| Card             | Colour           | Metric                    |
| ---------------- | ---------------- | ------------------------- |
| Total Users      | Orange gradient  | `membersList.total`       |
| Total Properties | Emerald gradient | `propertiesList.total`    |
| Total Articles   | Violet gradient  | `boardArticlesList.total` |
| Total Comments   | Amber gradient   | Count from comments query |

### Management Pages

**Users** (`/admin/users`)

- Tabs: ALL / ACTIVE / BLOCKED / DELETED
- Search bar, type filter (USER / AGENT / ADMIN)
- Click row → `MemberDetailModal` slide-in panel

**Properties** (`/admin/properties`)

- Tabs by status
- `PropertyDetailModal` with full image gallery, specs grid, engagement stats, owner info, and timestamps

**Articles** (`/admin/articles`)

- Category and status filters
- `ArticleDetailModal` with full content view and moderation controls

**Comments** (`/admin/comments`)

- Flat list with comment text, author, and target resource

---

## 10. Authentication & Authorization

### JWT Flow

```
1. User submits login form
         │
         ▼
2. Apollo mutation: LOGIN(memberNick, memberPassword)
         │
         ▼
3. GraphQL server validates → returns { accessToken }
         │
         ▼
4. Client: jwt-decode(accessToken) → Member payload
   Stored in: cookies (js-cookie) + Apollo userVar reactive variable
         │
         ▼
5. Apollo Auth Link reads token on every request:
   headers: { Authorization: "Bearer <token>" }
         │
         ▼
6. WebSocket: connects with ws://url?token=<jwt>
         │
         ▼
7. Logout: clear cookie, reset userVar(null), router.reload()
```

### Role-Based Access

| Role    | Access Level                      |
| ------- | --------------------------------- |
| `USER`  | Public pages + My Page + Messages |
| `AGENT` | Above + can list properties       |
| `ADMIN` | Above + `/admin/*` routes         |

Protection is enforced client-side in layout components via `userVar()` checks with `router.push` redirects.

### Custom JWT Payload

```typescript
interface CustomJwtPayload {
  _id: string;
  memberType: MemberType;
  memberStatus: MemberStatus;
  memberNick: string;
  memberPhone: string;
  memberPoints: number;
  memberLikes: number;
  memberWarnings: number;
  memberBlocks: number;
}
```

---

## 11. Real-Time Messaging

### WebSocket Architecture

```typescript
// hooks/useSocket.ts (simplified)
const socket = new WebSocket(`${WS_URL}?token=${getJwtToken()}`);

socket.onmessage = (event) => {
  const data = JSON.parse(event.data);
  if (data.event === "notification") {
    notifCountVar(notifCountVar() + 1);
    // Only toast if not already in that conversation
    if (router.pathname !== "/messages" || currentMemberId !== data.authorId) {
      toast(`New message from ${data.authorNick}: ${data.preview}`);
    }
  }
};

// Auto-reconnect
socket.onclose = () => {
  if (retryCount < MAX_RETRIES) {
    setTimeout(() => reconnect(), 3000);
    retryCount++;
  }
};
```

### Message Flow

```
Sender types message
       │
       ▼
Apollo mutation: CREATE_MESSAGE(receiverId, messageText)
       │
       ▼
GraphQL server saves message → emits WebSocket event
       │
       ▼
Receiver's WebSocket receives "notification" event
       │
       ├─→ notifCountVar incremented (navbar badge updates)
       └─→ Sonner toast shown (if not viewing conversation)
```

---

## 12. UI/UX Design System

### Design Philosophy

> "Less UI, more content. The property is the star."

- **Image-forward** — full-bleed heroes, image-first cards
- **Editorial luxury** — large bold headings, restrained body text, intentional white space
- **Physical interactions** — smooth 300ms transitions, hover elevation on cards

### Colour Tokens

```css
:root {
  --color-accent: #f25912; /* Burnt orange — CTAs, active states */
  --color-accent-hover: #d94e0f; /* -10% darker on hover */
  --color-accent-light: #fef0e9; /* Light tint for badges */
  --color-text: #222831; /* Near-black — headings & body */
  --color-muted: #6b7280; /* Secondary / meta text */
  --color-surface: #f7f7f5; /* Off-white card backgrounds */
  --color-border: #e8e8e3; /* Subtle dividers */
  --color-bg: #ffffff; /* Page background */
}
```

Dark mode uses `oklch()` colour space for perceptually uniform gradients with full palette inversion in `.dark`.

### Typography

| Role       | Size    | Weight | Font                        |
| ---------- | ------- | ------ | --------------------------- |
| Hero H1    | 56–72px | 700    | Display (Playfair/DM Serif) |
| Section H2 | 36–48px | 600    | Display                     |
| Card Title | 20–24px | 600    | Body (Space Grotesk)        |
| Body       | 15–17px | 400    | Body (Space Grotesk)        |
| Label/Meta | 12–13px | 500    | Uppercase, 0.08em tracking  |

### Component Patterns

**Property Card** — image-first (4:3 ratio), hover scale (105%), elevation lift (`-translate-y-1`), badge overlays, stats row

**Navigation** — transparent on hero, `bg-white/95 backdrop-blur-md` on scroll, mobile drawer via shadcn Sheet

**Admin Stat Cards** — gradient top border, metric value, trend indicator, icon

**Form Controls** — `rounded-xl` inputs, `rounded-full` pill buttons for primary CTAs, `ring-2 ring-accent` focus states

**Loading States** — Skeleton pulse animations for all async lists and grids

### shadcn/ui Components Used

`Button` · `Card` · `Badge` · `Avatar` · `Input` · `Label` · `Textarea` · `Select` · `Tabs` · `Tooltip` · `Separator` · `Skeleton` · `ScrollArea` · `DropdownMenu` · `Sonner`

---

## 13. Project Structure

```
pedronext-design-claude/
│
├── pages/                         # Next.js Pages Router (21 files)
│   ├── _app.tsx                   # Apollo Provider, ThemeProvider, Navbar/Footer
│   ├── _document.tsx              # HTML shell with font preloads
│   ├── index.tsx                  # Homepage
│   ├── property/
│   │   ├── index.tsx              # Listings grid with filters
│   │   └── details.tsx            # Property detail page
│   ├── agent/
│   │   ├── index.tsx              # Agent directory
│   │   └── details.tsx            # Agent profile
│   ├── member/
│   │   └── index.tsx              # Public member profile
│   ├── community/
│   │   ├── index.tsx              # Articles feed
│   │   └── [id].tsx               # Article detail (dynamic route)
│   ├── mypage/
│   │   └── index.tsx              # Authenticated user dashboard
│   ├── messages/
│   │   └── index.tsx              # Private messaging inbox
│   ├── account/
│   │   └── index.tsx              # Login / Sign up
│   ├── about/
│   │   └── index.tsx              # About page
│   ├── admin/
│   │   ├── index.tsx              # Admin dashboard
│   │   ├── users.tsx              # User management
│   │   ├── properties.tsx         # Property management
│   │   ├── articles.tsx           # Article moderation
│   │   ├── comments.tsx           # Comment moderation
│   │   └── profile.tsx            # Admin profile settings
│   └── 404.tsx                    # Error page
│
├── components/                    # 70+ React components
│   ├── layouts/
│   │   ├── layout.tsx             # Main site layout (Navbar + Footer)
│   │   └── AdminLayout.tsx        # Admin sidebar layout
│   ├── home/                      # Homepage sections
│   │   ├── HeaderFilter.tsx       # Hero search bar
│   │   ├── TopProperties.tsx      # Featured listings grid
│   │   ├── PopularProerties.tsx   # Popular listings carousel
│   │   ├── Advertisement.tsx      # Promo/video banner
│   │   └── CTASection.tsx         # Full-bleed CTA banner
│   ├── property/
│   │   ├── PropertyCard.tsx       # Reusable listing card
│   │   ├── PropertyMap.tsx        # Google Maps embed
│   │   └── Filter.tsx             # Advanced filter sidebar
│   ├── agent/
│   │   └── AgentCard.tsx          # Agent profile card
│   ├── member/
│   │   ├── MemberMenu.tsx         # Profile page tabs
│   │   ├── MemberProperties.tsx
│   │   ├── MemberFollowers.tsx
│   │   └── MemberFollowings.tsx
│   ├── mypage/
│   │   ├── MyMenu.tsx             # Dashboard navigation
│   │   ├── MyProfile.tsx          # Profile editor
│   │   ├── MyProperties.tsx       # User's listings
│   │   ├── MyFavorites.tsx        # Saved properties
│   │   ├── MyArticles.tsx         # User's articles
│   │   ├── MyMessages.tsx         # Message centre
│   │   ├── RecentlyVisited.tsx    # Visit history
│   │   ├── AddNewProperty.tsx     # Property creation form
│   │   └── WriteArticle.tsx       # Article editor
│   ├── admin/
│   │   ├── MemberDetailModal.tsx  # User detail slide-in
│   │   ├── PropertyDetailModal.tsx
│   │   └── ArticleDetailModal.tsx
│   ├── ui/                        # shadcn/ui component library
│   │   ├── button.tsx · card.tsx · badge.tsx · avatar.tsx
│   │   ├── input.tsx · label.tsx · textarea.tsx · select.tsx
│   │   ├── tabs.tsx · tooltip.tsx · separator.tsx · skeleton.tsx
│   │   ├── scroll-area.tsx · dropdown-menu.tsx · sonner.tsx
│   │   └── scroll-to-top.tsx
│   ├── Navbar.tsx                 # Site-wide navigation
│   ├── Footer.tsx                 # Site-wide footer
│   ├── hover-arrow-button.tsx     # Animated CTA button
│   ├── premium-button.tsx         # Accent pill button
│   └── text-loop.tsx              # Animated rotating text
│
├── apollo/                        # GraphQL layer
│   ├── client.ts                  # Apollo Client (auth + upload + error links)
│   ├── store.ts                   # Reactive variables (userVar, notifCountVar)
│   ├── user/
│   │   ├── query.ts               # User-facing queries
│   │   └── mutation.ts            # User-facing mutations
│   └── admin/
│       ├── query.ts               # Admin queries
│       └── mutation.ts            # Admin mutations
│
├── lib/                           # Types, enums, utilities
│   ├── types/
│   │   ├── member/                # Member, MemberInput, MemberUpdate
│   │   ├── property/              # Property, PropertyInput, PropertyUpdate
│   │   ├── board-article/         # Article, ArticleInput, ArticleUpdate
│   │   ├── comment/               # Comment, CommentInput
│   │   ├── message/               # Message types
│   │   ├── follow/                # Follow relationship types
│   │   ├── customJwtPayload.ts
│   │   └── common.ts              # Shared primitives (Pagination, etc.)
│   ├── enums/
│   │   ├── common.ts              # Direction, CommentGroup, etc.
│   │   └── member.ts              # MemberType, MemberStatus
│   ├── auth/
│   │   └── index.ts              # getJwtToken, setJwtToken, logout
│   ├── config.ts                  # Environment variable constants
│   └── utils.ts                   # cn(), getImageUrl()
│
├── hooks/                         # Custom React hooks
│   ├── useSocket.ts               # WebSocket lifecycle management
│   ├── useDeviceDetect.ts         # Responsive breakpoint detection
│   ├── use-is-in-view.tsx         # Intersection Observer hook
│   └── use-global-styles.ts       # Global style context
│
├── styles/
│   └── globals.css                # Tailwind v4 directives + CSS variables
│
├── public/                        # Static assets (images, icons)
│
├── Dockerfile                     # Multi-stage Docker build
├── docker-compose.yaml            # Container orchestration
├── next.config.ts                 # Next.js configuration (standalone output)
├── tsconfig.json                  # TypeScript (strict, path aliases @/*)
├── postcss.config.mjs             # @tailwindcss/postcss v4
├── components.json                # shadcn/ui configuration
├── package.json
├── CLAUDE.md                      # Design system specification
├── BOARD_ARTICLE_API.md           # GraphQL API reference docs
├── CHAT_API.md                    # WebSocket messaging docs
└── WEBSOCKET_GUIDE.md             # WebSocket setup guide
```

---

## 14. Getting Started

### Prerequisites

- Node.js 20+
- npm
- Running GraphQL/WebSocket backend at `localhost:3005`
- Google Maps API key

### Environment Variables

Create a `.env.local` file at the project root:

```bash
NEXT_PUBLIC_GRAPHQL_URL=http://localhost:3005/graphql
NEXT_PUBLIC_GRAPHQL_URL_IMG=http://localhost:3005/
NEXT_PUBLIC_WS_URL=ws://localhost:3005
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your_google_maps_api_key_here
```

### Development Setup

```bash
# Install dependencies
npm install

# Start development server
npm run dev
# → http://localhost:3000

# Build for production
npm run build

# Start production server
npm start

# Lint
npm run lint
```

### Docker Deployment

```bash
# Build and start containers
docker-compose up --build

# Run in background
docker-compose up -d
```

The Next.js app is configured with `output: "standalone"` in `next.config.ts` for optimal Docker image size.

---

## 15. Skills Demonstrated

### Frontend Engineering

- **Next.js** with the Pages Router — file-based routing, SSR, dynamic routes (`[id].tsx`)
- **React 18** — hooks, context, composition patterns, code splitting
- **TypeScript** — strict mode, interfaces, enums, generic types, discriminated unions
- **Tailwind CSS v4** — utility-first styling, custom design tokens, responsive breakpoints, dark mode

### State Management & Data Fetching

- **Apollo Client** — normalised cache, reactive variables as a lightweight global store
- **GraphQL** — queries, mutations, file upload mutations via multipart form
- **WebSocket** — real-time bi-directional communication with auto-reconnect

### Architecture & Design Patterns

- Separation of concerns: pages / components / apollo / lib / hooks
- GraphQL layer abstraction: all queries and mutations isolated in `apollo/` directory
- Custom hooks for reusable stateful logic (`useSocket`, `useDeviceDetect`, `use-is-in-view`)
- Role-based access control via layout-level guards
- URL-driven filter state (shareable search results)

### UI/UX Implementation

- Custom design system from a specification document (CLAUDE.md)
- **shadcn/ui** integration with project-specific customisations
- **Framer Motion** (motion v12) for micro-interactions and animated components
- Responsive design from mobile-first breakpoints
- Skeleton loaders, toast notifications, smooth transitions

### Security & Auth

- JWT decode and validation client-side
- Cookie-based token storage with `js-cookie`
- Bearer token injection at the Apollo network link layer
- WebSocket authentication via query parameter token

### DevOps & Tooling

- Docker containerisation with multi-stage builds
- Docker Compose for local multi-service orchestration
- ESLint configuration for Next.js + TypeScript
- `next/image` for automatic image optimisation

### Code Quality

- TypeScript strict mode with zero `any` (design intent)
- Shared type definitions across 20+ model files
- Utility-first CSS reducing per-component CSS to near-zero
- Consistent naming conventions across all modules

---

## 16. Future Improvements

| Feature               | Description                                                                                  | Priority |
| --------------------- | -------------------------------------------------------------------------------------------- | -------- |
| App Router Migration  | Migrate from Pages Router to Next.js App Router for Server Components and improved streaming | High     |
| Server-Side Filtering | Move property filters to SSR for SEO and initial load performance                            | High     |
| Map View Toggle       | Add full-screen map view alongside grid view for property search                             | Medium   |
| Push Notifications    | PWA push notifications as a supplement to WebSocket toasts                                   | Medium   |
| Property Comparison   | Side-by-side comparison tool for up to 3 properties                                          | Medium   |
| Saved Searches        | Persist search filter combinations for repeat visitors                                       | Medium   |
| Email Notifications   | Integrate email service (Resend/SendGrid) for critical alerts                                | Medium   |
| Payment Integration   | Stripe-based rental booking deposits or listing fees                                         | Low      |
| Analytics Dashboard   | Property view/click tracking for agents and admins                                           | Low      |
| E2E Test Suite        | Playwright tests for critical user journeys (search, auth, messaging)                        | High     |
| Accessibility Audit   | WCAG 2.1 AA compliance pass — focus management, ARIA labels, colour contrast                 | High     |
| i18n Support          | Multi-language support via `next-intl`                                                       | Low      |

---

## Appendix: Environment & Versions

| Tool          | Version |
| ------------- | ------- |
| Node.js       | 20+     |
| npm           | 10+     |
| Next.js       | 16.1.6  |
| React         | 18.2.0  |
| TypeScript    | 5.x     |
| Tailwind CSS  | v4      |
| Apollo Client | 4.1.4   |
| GraphQL       | 16.12.0 |

---

Project url: https://livit-platform.vercel.app/

_Portfolio document generated: 2026-03-03_
