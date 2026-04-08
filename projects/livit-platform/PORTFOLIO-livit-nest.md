# pedro-graphQL — Backend API Portfolio

> A production-grade backend for a property renting and selling platform, built with NestJS, GraphQL, MongoDB, and WebSocket.

---

## Project Summary

| Field | Detail |
|-------|--------|
| **Project Name** | pedro-graphQL |
| **Domain** | Real Estate — Property Renting & Selling Platform |
| **API Type** | GraphQL (code-first) + WebSocket |
| **Role** | Backend API server (full backend, no frontend) |
| **Port** | 3005 |
| **Status** | Active development |

This project is the backend for a full-stack real estate platform. It enables users to browse and list properties, agents to manage listings, and members to interact through likes, follows, comments, articles, and real-time private messaging. An admin panel layer controls content moderation and user management.

---

## Tech Stack

| Technology | Version | Role |
|-----------|---------|------|
| **NestJS** | 11.0.1 | Core framework — modular, dependency-injected architecture |
| **TypeScript** | 5.7.3 | Language — strict typing throughout |
| **Apollo Server** | 5.3.0 | GraphQL engine |
| **@nestjs/graphql** | 13.2.3 | NestJS GraphQL integration, code-first decorators |
| **GraphQL** | 16.12.0 | Query language and runtime |
| **MongoDB** | 7 | Primary database (via Docker) |
| **Mongoose** | 9.1.5 | ODM — schemas, models, aggregation pipelines |
| **@nestjs/mongoose** | 11.0.4 | NestJS Mongoose integration |
| **JSON Web Token** | via @nestjs/jwt | Stateless authentication (30-day tokens) |
| **bcryptjs** | 3.0.3 | Password hashing with salt |
| **ws** | 8.19.0 | Raw WebSocket server (not Socket.IO) |
| **@nestjs/platform-ws** | 11.1.13 | WebSocket adapter for NestJS |
| **@nestjs/websockets** | 11.1.13 | WebSocket gateway decorators |
| **graphql-upload-ts** | 2.1.3 | GraphQL multipart file upload handling |
| **class-validator** | 0.14.3 | DTO validation decorators |
| **class-transformer** | 0.5.1 | Object transformation and serialization |
| **uuid** | 13.0.0 | Unique filename generation for uploads |
| **@nestjs/config** | 4.0.2 | Environment variable management |
| **Docker** | — | Containerization |
| **docker-compose** | — | Multi-service orchestration |
| **ESLint + Prettier** | 9.x / 3.x | Code quality and formatting |
| **Jest** | 30.x | Unit and e2e testing framework |
| **Node.js** | 22 (alpine) | Runtime |

---

## System Architecture

### Modular NestJS Structure

The application is organized into **11 independent feature modules**, each owning its own schema, service, resolver, and DTOs. Modules declare explicit imports/exports, enforcing clear dependency boundaries.

```
src/
├── components/          # 11 feature modules
│   ├── auth/            # JWT creation, password hashing, token verification
│   ├── member/          # Member profiles, stats, roles
│   ├── property/        # Property listings with geo/type/price filters
│   ├── like/            # Like toggle (members, properties, articles)
│   ├── view/            # View tracking (unique per member per content)
│   ├── follow/          # Follow/unfollow relationships
│   ├── comment/         # Comments on properties, articles, members
│   ├── board-article/   # Community article board (4 categories)
│   ├── message/         # Private 1-on-1 messaging (persisted)
│   └── notification/    # Push notifications for messages
├── socket/              # WebSocket gateway (global chat + private routing)
├── schemas/             # Mongoose schema definitions (9 collections)
├── libs/
│   ├── dto/             # GraphQL InputTypes and ObjectTypes
│   ├── enums/           # GraphQL-registered TypeScript enums
│   ├── types/           # Shared TypeScript types
│   └── config.ts        # Shared utilities and aggregation pipeline helpers
└── database/            # MongoDB connection module
```

### GraphQL — Code-First Approach

The schema is **auto-generated from TypeScript decorators** (`autoSchemaFile: true`). There is no separate `.graphql` schema file to maintain — the source of truth is the TypeScript code:

- `@ObjectType()` decorators define response shapes
- `@InputType()` decorators define query/mutation arguments
- `@Resolver()`, `@Query()`, `@Mutation()` decorators expose endpoints
- `@Field()` decorators control GraphQL field exposure and nullability

### MongoDB Aggregation Pattern

All list queries use MongoDB's **`$facet` aggregation stage** to retrieve paginated results and total count in a single database round-trip:

```
$match  →  $sort  →  $facet {
  list:        [$skip, $limit, $lookup (joins), $unwind]
  metaCounter: [$count]
}
```

Shared aggregation pipeline helpers in `libs/config.ts`:
- `lookupAuthMemberLiked(memberId)` — checks if the current user liked each result
- `lookupVisit` — checks visit history
- `lookupFavorite` — checks favorites

---

## Features

### 1. Member Management & Authentication
Full member lifecycle: signup, login, profile updates, and soft-delete. Members have three roles (USER, AGENT, ADMIN) with role-based access control enforced at the resolver level via custom guards. Statistics (likes received, views, articles, followers, properties) are tracked on each member document and updated atomically via `$inc` operations.

### 2. Property Listings
Agents can create property listings with type (APARTMENT, VILLA, HOUSE), status, location (9 Korean cities), price, square footage, beds/rooms, barter/rent flags, and images. Properties track view and like counts. The `getProperty` resolver records views per unique member and checks like status on fetch.

### 3. Like / Unlike System
Generic toggle-like system supporting three entity types: members, properties, and articles. A unique compound index on `{memberId, likeRefId}` ensures one like per user per entity. Toggling a like atomically updates the target entity's like counter via `$inc`.

### 4. View Tracking
Records unique views per `{memberId, viewRefId}` pair. Once a member has viewed a piece of content, subsequent views are ignored (enforced by unique index). View counts are incremented atomically on first view.

### 5. Follow / Unfollow
Members can follow other members, creating follower/following relationships. Stored in the `follows` collection with a unique compound index. Follow creation increments the target's `memberFollowers` and creator's `memberFollowings` counts.

### 6. Comment System
Members can leave comments on properties, board articles, and other members. Comment creation triggers a `$inc` on the target entity's comment counter (property, article, or member). Soft-delete via `commentStatus: DELETE`.

### 7. Community Article Board
A four-category article board (FREE, RECOMMEND, NEWS, HUMOR) where members post content. Articles support likes, views, and comments. The admin layer can filter by both status and category, and permanently delete soft-deleted articles.

### 8. Private Messaging (Real-time + Persistent)
Users and agents can exchange private 1-on-1 messages via WebSocket. Every message is **persisted to MongoDB** regardless of receiver online status. If the receiver is connected, the message is delivered instantly via direct socket routing. Offline messages are retrievable via the `getMessages` GraphQL query.

### 9. Notification System
A notification is automatically created whenever a private message is sent. Notifications appear in the `getMyNotifications` GraphQL query and are also pushed via WebSocket to online receivers. Notifications track read/unread status independently from message read status.

### 10. File Upload
GraphQL multipart file upload via `graphql-upload-ts`. Supports single image (`imageUploader`) and multi-image (`imagesUploader`) uploads. Files are saved to `uploads/{target}/{uuid}.{ext}` on the server filesystem and served statically at `/uploads/{path}`. Accepted MIME types: `image/png`, `image/jpg`, `image/jpeg`.

### 11. Admin Panel APIs
Every major resource has admin-specific resolvers protected by `RoleGuard(ADMIN)`. Admins can view all content regardless of status, update any record regardless of ownership, and permanently hard-delete soft-deleted records. Member management includes blocking and assigning warnings.

### 12. Real-time Global Chat
An in-memory global broadcast chat channel available to all WebSocket-connected clients. Maintains the last 5 messages in memory for history on connect. Supports guest (unauthenticated) connections.

---

## GraphQL API Reference

### Member Module (12 operations)

| Operation | Type | Guard | Description |
|-----------|------|-------|-------------|
| `signup(input)` | Mutation | None | Register new member, returns JWT |
| `login(input)` | Mutation | None | Authenticate, returns JWT |
| `updateMember(input)` | Mutation | AuthGuard | Update own profile |
| `likeTargetMember(memberId)` | Mutation | AuthGuard | Toggle like on a member |
| `imageUploader(file, target)` | Mutation | AuthGuard | Upload single image |
| `imagesUploader(files, target)` | Mutation | AuthGuard | Upload multiple images |
| `updateMemberByAdmin(input)` | Mutation | RoleGuard(ADMIN) | Admin update any member |
| `checkAuth()` | Query | AuthGuard | Verify token validity |
| `checkRoleAuth()` | Query | RoleGuard(AGENT) | Verify agent role |
| `getMember(memberId)` | Query | WithoutGuard | Get member profile (tracks view + like status) |
| `getAgents(input)` | Query | WithoutGuard | Paginated agent list |
| `getAllMembersByAdmin(input)` | Query | RoleGuard(ADMIN) | Admin paginated member list |

### Property Module (2 operations)

| Operation | Type | Guard | Description |
|-----------|------|-------|-------------|
| `createProperty(input)` | Mutation | RoleGuard(AGENT) | Create a property listing |
| `getProperty(propertyId)` | Query | WithoutGuard | Get property (tracks view + like status, includes member) |

### Follow Module (2 operations)

| Operation | Type | Guard | Description |
|-----------|------|-------|-------------|
| `createFollow(followingId)` | Mutation | AuthGuard | Follow a member |
| `cancelFollow(followingId)` | Mutation | AuthGuard | Unfollow a member |

### Comment Module (4 operations)

| Operation | Type | Guard | Description |
|-----------|------|-------|-------------|
| `createComment(input)` | Mutation | AuthGuard | Post a comment on property/article/member |
| `updateComment(input)` | Mutation | AuthGuard | Edit or soft-delete own comment |
| `getComments(input)` | Query | WithoutGuard | Paginated comments for a target |
| `removeCommentByAdmin(commentId)` | Mutation | RoleGuard(ADMIN) | Hard-delete a comment |

### Board Article Module (8 operations)

| Operation | Type | Guard | Description |
|-----------|------|-------|-------------|
| `createBoardArticle(input)` | Mutation | AuthGuard | Post a community article |
| `updateBoardArticle(input)` | Mutation | AuthGuard | Edit or soft-delete own article |
| `likeTargetBoardArticle(likeRefId)` | Mutation | AuthGuard | Toggle like on article |
| `getBoardArticle(articleId)` | Query | WithoutGuard | Get article (tracks view + like status) |
| `getBoardArticles(input)` | Query | WithoutGuard | Paginated public article list |
| `updateBoardArticleByAdmin(input)` | Mutation | RoleGuard(ADMIN) | Admin update any article |
| `getAllBoardArticlesByAdmin(input)` | Query | RoleGuard(ADMIN) | Admin paginated article list (all statuses) |
| `removeBoardArticleByAdmin(articleId)` | Mutation | RoleGuard(ADMIN) | Hard-delete a soft-deleted article |

### Message Module (2 operations)

| Operation | Type | Guard | Description |
|-----------|------|-------|-------------|
| `getMessages(input)` | Query | AuthGuard | Paginated conversation history with a member |
| `updateMessageStatus(messageId)` | Mutation | AuthGuard | Mark a message as READ |

### Notification Module (2 operations)

| Operation | Type | Guard | Description |
|-----------|------|-------|-------------|
| `getMyNotifications(input)` | Query | AuthGuard | Paginated notifications for current user |
| `updateNotification(notificationId)` | Mutation | AuthGuard | Mark a notification as READ |

**Total: ~32 GraphQL operations**

---

## Data Models

### `members` collection

| Field | Type | Description |
|-------|------|-------------|
| `memberType` | `USER \| AGENT \| ADMIN` | Role (drives RBAC) |
| `memberStatus` | `ACTIVE \| BLOCKED \| DELETE` | Account state |
| `memberAuthType` | `PHONE \| EMAIL \| TELEGRAM` | Auth method |
| `memberPhone` | String (unique) | Login identifier |
| `memberNick` | String (unique) | Display name |
| `memberPassword` | String | bcrypt hash |
| `memberFullName` | String? | Optional real name |
| `memberImage` | String | Profile image path |
| `memberAddress` | String? | Optional address |
| `memberDesc` | String? | Bio |
| `memberProperties` | Number | Count of listed properties |
| `memberArticles` | Number | Count of published articles |
| `memberFollowers` | Number | Follower count |
| `memberFollowings` | Number | Following count |
| `memberPoints` | Number | Engagement points |
| `memberLikes` | Number | Likes received |
| `memberViews` | Number | Profile views |
| `memberComments` | Number | Comments received |
| `memberRank` | Number | Ranking score |
| `memberWarnings` | Number | Admin warnings |
| `memberBlocks` | Number | Block count |

### `properties` collection

| Field | Type | Description |
|-------|------|-------------|
| `memberId` | ObjectId → Member | Listing owner (agent) |
| `propertyType` | `APARTMENT \| VILLA \| HOUSE` | Property type |
| `propertyStatus` | `ACTIVE \| SOLD \| DELETE` | Listing state |
| `propertyLocation` | 9 Korean cities | Geographic location |
| `propertyAddress` | String | Full address |
| `propertyTitle` | String | Listing title |
| `propertyPrice` | Number | Price |
| `propertySquare` | Number | Square footage |
| `propertyBeds` | Number | Bedroom count |
| `propertyRooms` | Number | Room count |
| `propertyViews` | Number | View count |
| `propertyLikes` | Number | Like count |
| `propertyComments` | Number | Comment count |
| `propertyRank` | Number | Ranking score |
| `propertyImages` | String[] | Image paths |
| `propertyDesc` | String? | Description |
| `propertyBarter` | Boolean | Barter accepted |
| `propertyRent` | Boolean | Available for rent |

### `likes` collection

| Field | Type | Description |
|-------|------|-------------|
| `memberId` | ObjectId → Member | Who liked |
| `likeRefId` | ObjectId | What was liked |
| `likeGroup` | `MEMBER \| PROPERTY \| ARTICLE` | Type of liked entity |

*Unique index: `{memberId, likeRefId}`*

### `views` collection

| Field | Type | Description |
|-------|------|-------------|
| `memberId` | ObjectId → Member | Who viewed |
| `viewRefId` | ObjectId | What was viewed |
| `viewGroup` | `MEMBER \| ARTICLE \| PROPERTY` | Type of viewed entity |

*Unique index: `{memberId, viewRefId}`*

### `follows` collection

| Field | Type | Description |
|-------|------|-------------|
| `followingId` | ObjectId → Member | Who is being followed |
| `followerId` | ObjectId → Member | Who is following |

*Unique index: `{followingId, followerId}`*

### `comments` collection

| Field | Type | Description |
|-------|------|-------------|
| `memberId` | ObjectId → Member | Author |
| `commentRefId` | ObjectId | Target entity |
| `commentGroup` | `PROPERTY \| ARTICLE \| MEMBER` | Type of target |
| `commentContent` | String | Comment body |
| `commentStatus` | `ACTIVE \| DELETE` | Soft-delete state |

### `boardArticles` collection

| Field | Type | Description |
|-------|------|-------------|
| `memberId` | ObjectId → Member | Author |
| `articleCategory` | `FREE \| RECOMMEND \| NEWS \| HUMOR` | Content category |
| `articleStatus` | `ACTIVE \| DELETE` | Soft-delete state |
| `articleTitle` | String (3–50 chars) | Title |
| `articleContent` | String (3–250 chars) | Body |
| `articleImage` | String? | Optional image |
| `articleViews` | Number | View count |
| `articleLikes` | Number | Like count |
| `articleComments` | Number | Comment count |

### `messages` collection

| Field | Type | Description |
|-------|------|-------------|
| `senderId` | ObjectId → Member | Message sender |
| `receiverId` | ObjectId → Member | Message receiver |
| `messageText` | String (1–1000 chars) | Message body |
| `messageStatus` | `UNREAD \| READ` | Read state |

### `notifications` collection

| Field | Type | Description |
|-------|------|-------------|
| `authorId` | ObjectId → Member | Who triggered it |
| `receiverId` | ObjectId → Member | Who receives it |
| `notificationType` | `MESSAGE` | Notification category |
| `notificationStatus` | `UNREAD \| READ` | Read state |
| `notificationDesc` | String (max 100 chars) | Preview text |
| `notificationRefId` | ObjectId? | Related entity (e.g., message `_id`) |

---

## Authentication & Authorization

### JWT Flow

```
Client ──── signup/login ────► Server
                                  │
                              bcrypt.hash(password)
                              jwtService.sign(memberPayload)
                                  │
Client ◄── { accessToken } ───────┘

Client ──── Authorization: Bearer <token> ──► Guards ──► Resolver
```

- Tokens are signed with a secret key and include the full member payload
- **Expiry:** 30 days
- **Algorithm:** HS256 (default)
- **Storage recommendation:** `localStorage` or `httpOnly cookie`

### Three Auth Guards

| Guard | Behavior | Use Case |
|-------|----------|----------|
| `AuthGuard` | Throws 401 if no valid token | Protected mutations/queries |
| `RoleGuard(role)` | Throws 403 if role doesn't match | Admin/Agent-only endpoints |
| `WithoutGuard` | Allows all; enriches with member data if token present | Public queries with optional personalization |

### Role-Based Access Control

```
USER   → Can browse, like, follow, comment, post articles, message agents
AGENT  → All USER permissions + can create property listings
ADMIN  → All permissions + can update/delete any content + user management
```

### Custom Decorators

```typescript
@AuthMember()          // injects the full Member object
@AuthMember('_id')     // injects only the member's ObjectId
@Roles(MemberType.AGENT)  // sets the required role for RoleGuard
```

---

## Real-time System

### Architecture

The server uses a single WebSocket gateway running on port 3005 (same port as HTTP/GraphQL). The raw `ws` library is used directly — **not Socket.IO** — via NestJS's `WsAdapter`.

Authentication is passed as a URL query parameter on connection:
```
ws://localhost:3005?token=<JWT_TOKEN>
```

### Dual-Channel Design

```
WebSocket Gateway
├── Global Broadcast Channel
│   ├── All connected clients receive all messages
│   ├── In-memory storage (last 5 messages)
│   └── Events: message, info, getMessages
│
└── Private Channel (NEW)
    ├── memberSocketMap: Map<memberId → WebSocket>
    ├── Direct routing to specific recipient
    ├── MongoDB persistence (all messages saved)
    └── Events: createMessage, notification
```

### Private Message Flow

```
Sender WS ──── createMessage { receiverId, text } ────► Gateway
                                                            │
                                                    MessageService.createMessage()
                                                    → Saved to MongoDB
                                                            │
                                                    NotificationService.createNotification()
                                                    → Saved to MongoDB
                                                            │
                                              ┌─────────────┴──────────────┐
                                        Sender WS                   Receiver WS
                                      (ack delivery)          (real-time if online)
                                                                 + notification event
```

### Offline Delivery

If the receiver is offline when a message is sent:
- Message is persisted in MongoDB — retrievable via `getMessages` GraphQL query
- Notification is persisted — retrievable via `getMyNotifications` GraphQL query
- No WebSocket delivery (receiver is not connected)
- Frontend should poll or re-fetch on reconnect

---

## DevOps & Deployment

### Docker Setup

The project ships with a `Dockerfile` and `docker-compose.yml` for complete containerization.

**Dockerfile** — Production image:
```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci                 # Clean install from lockfile
COPY . .
RUN npm run build          # Compile TypeScript → /dist
CMD ["node", "dist/main.js"]
```

**docker-compose.yml** — Multi-service stack:
```yaml
services:
  mongo:                         # MongoDB 7 with persistent volume
    image: mongo:7
    ports: ['27017:27017']
    volumes: [mongo_data:/data/db]

  app:                           # NestJS API
    build: .
    ports: ['3005:3005']
    environment:
      DB_URI: mongodb://mongo:27017/graphQL-learning
    depends_on: [mongo]

volumes:
  mongo_data:                    # Named volume — survives container restarts
```

**Key design decision:** The `app` service overrides `DB_URI` to use the Docker internal hostname `mongo` instead of `localhost`, so MongoDB is reachable across the compose network.

### Environment Variables

```env
DB_URI=mongodb://localhost:27017/graphQL-learning   # MongoDB connection string
PORT=3005                                           # API server port
SECRET_TOKEN=<jwt-signing-secret>                   # JWT HMAC secret
```

### Commands

```bash
npm run start:dev    # Hot-reload development server
npm run build        # Compile TypeScript
npm run start:prod   # Run compiled output
npm run lint         # ESLint with auto-fix
npm test             # Jest unit tests
npm run test:e2e     # End-to-end tests
docker-compose up --build  # Full containerized stack
```

---

## Key Engineering Decisions

### Code-First GraphQL
Chose code-first over schema-first to keep TypeScript as the single source of truth. Class decorators generate the schema automatically — no `.graphql` files to maintain, no drift between types and schema.

### Raw WebSocket over Socket.IO
Used the native `ws` library instead of Socket.IO to minimize bundle size and avoid the abstraction overhead. NestJS's `WsAdapter` bridges the gap. Authentication is handled via JWT in the URL query string — a deliberate trade-off to keep WebSocket connections stateless and compatible with standard browser `WebSocket` API.

### Dual-Purpose WebSocket Gateway
Rather than creating a separate gateway for private messages, the existing global chat gateway was extended with a `memberSocketMap`. This avoids maintaining two WebSocket server instances on the same port while cleanly separating the two event types by event name.

### MongoDB $facet for Pagination
All paginated list queries use a single `$facet` stage to get both the page of results and the total count in **one database query**, avoiding the common N+1 pattern of running `find()` + `countDocuments()` separately.

### Atomic Stat Counters
Entity statistics (views, likes, comments, followers) are updated with MongoDB's `$inc` operator rather than read-modify-write, preventing race conditions in concurrent requests.

### Soft Delete Pattern
Entities are never immediately deleted from the database. Setting `status: DELETE` hides content from public queries while preserving data for admin review. Hard deletion requires an explicit admin action and only works on already-soft-deleted records.

### Guard Hierarchy
Three guards form a clean permission ladder: `WithoutGuard` (optional auth), `AuthGuard` (identity required), `RoleGuard` (role required). This maps cleanly to three UI contexts: public pages, authenticated user actions, and admin tools.

---

## Project Structure Snapshot

```
src/
├── app.module.ts              # Root module — registers all 11 feature modules
├── main.ts                    # Bootstrap — CORS, validation pipe, WsAdapter, file uploads
├── components/
│   ├── auth/
│   │   ├── auth.service.ts    # hashPassword, createToken, verifyToken
│   │   ├── guards/            # AuthGuard, RoleGuard, WithoutGuard
│   │   └── decorators/        # @AuthMember, @Roles
│   ├── member/
│   │   ├── member.resolver.ts # 12 GraphQL operations
│   │   └── member.service.ts  # signup, login, stats management
│   ├── property/
│   │   ├── property.resolver.ts
│   │   └── property.service.ts
│   ├── message/
│   │   ├── message.resolver.ts
│   │   └── message.service.ts # createMessage, getMessages, updateMessageStatus
│   └── notification/
│       ├── notification.resolver.ts
│       └── notification.service.ts
├── socket/
│   └── socket.gateway.ts      # Dual WebSocket: global broadcast + private routing
├── schemas/                   # 9 Mongoose schemas
├── libs/
│   ├── config.ts              # shapeIntoMongoObjectId, lookupAuthMemberLiked, validMimeTypes
│   ├── dto/                   # GraphQL InputTypes + ObjectTypes for all modules
│   ├── enums/                 # 10 GraphQL-registered TypeScript enums
│   └── types/common.ts        # Shared P (generic object) and StatisticModifier types
└── database/
    └── database.module.ts     # MongooseModule.forRoot() with env-driven URI
```

---

## Skills Demonstrated

**Backend Architecture**
- Modular NestJS application design with 11 decoupled feature modules
- Code-first GraphQL API with automatic schema generation
- Dependency injection patterns, custom providers, module exports

**Database & Query Engineering**
- MongoDB schema design with appropriate indexing (unique compound indexes)
- Complex aggregation pipelines: `$facet`, `$lookup`, `$unwind`, `$match`, `$sort`, `$skip`, `$limit`
- Atomic operations with `$inc` for race-condition-safe counter updates
- Soft-delete and hard-delete content lifecycle patterns

**Authentication & Security**
- Stateless JWT authentication with custom NestJS guards
- Role-based access control (RBAC) with three-tier permission system
- Password hashing with bcryptjs (salt + hash)
- Request-scoped member injection via custom decorators

**Real-time Communication**
- Raw WebSocket server with NestJS gateway decorators
- JWT authentication over WebSocket via URL query parameter
- In-memory client registry for direct message routing (`Map<memberId, WebSocket>`)
- Dual-channel architecture: global broadcast + private 1-on-1

**API Design**
- RESTful-equivalent GraphQL mutations and queries
- Consistent pagination pattern across all list endpoints
- Input validation with class-validator (length, min/max, enum, required)
- File upload handling (multipart/form-data via GraphQL)

**DevOps**
- Docker multi-stage build (node:22-alpine base)
- docker-compose multi-service orchestration (app + MongoDB)
- Named Docker volumes for persistent database storage
- Environment-driven configuration

**TypeScript**
- Strict TypeScript throughout (interfaces, generics, enums)
- Decorator-based metadata reflection
- Type-safe Mongoose model interactions

---

*Built with NestJS 11 · TypeScript 5.7 · Apollo GraphQL · MongoDB · WebSocket*
