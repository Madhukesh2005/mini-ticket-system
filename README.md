# Mini Service Ticket Management System

A full-stack service ticket management application built with React, Express, Prisma ORM, and Supabase PostgreSQL. Supports ticket creation, lifecycle tracking, search, multi-factor filtering, server-side sorting, pagination, ticket comments with cascade deletion, and automated API integration testing.

Deployed in a decoupled serverless architecture on Vercel and Supabase.

---

## Live Links

* **Frontend Application:** https://mini-ticket-system-frontend.vercel.app
* **Backend API Base:** https://mini-ticket-system-backend.vercel.app
* **API Health Check:** https://mini-ticket-system-backend.vercel.app/api/health

---

## Architecture

### System Topology

```mermaid
flowchart TB
    GitHub["GitHub Repository"]
    Vercel["Vercel Platform"]
    Supabase["Supabase PostgreSQL"]
    Frontend["Frontend Application"]
    Backend["Backend API"]

    GitHub -->|Deploys| Vercel
    Vercel -->|Hosts| Frontend
    Vercel -->|Hosts| Backend
    Backend -->|Connects via Prisma| Supabase
    Frontend -->|API Requests| Backend
```

### Service Layer Diagram

```mermaid
flowchart LR
    A[Frontend - React] --> B[Backend API - Express]
    B --> C[Prisma ORM]
    C --> D[Supabase PostgreSQL]
    E[REST API] --> B
    F[Vitest] --> B
    G[Supertest] --> B
```

### Database Schema

```mermaid
erDiagram
    TICKETS ||--o{ COMMENTS : has
    TICKETS {
        int id PK
        string title
        string description
        string status
        string priority
        datetime createdAt
        datetime updatedAt
    }
    COMMENTS {
        int id PK
        int ticketId FK
        string author
        string content
        datetime createdAt
    }
```

### Deployment Topology

```mermaid
flowchart TD
    subgraph Vercel
        A[Frontend - React]
        B[Backend - Express]
    end
    subgraph Supabase
        C[PostgreSQL Database]
    end
    A -->|HTTP Requests| B
    B -->|Prisma ORM| C
    D[GitHub CI/CD] -->|Deploy| Vercel
```

### Data Flow Sequence

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Prisma
    participant Supabase
    User->>Frontend: Create Ticket
    Frontend->>Backend: POST /api/tickets
    Backend->>Prisma: Create Record
    Prisma->>Supabase: Insert Query
    Supabase-->>Prisma: Confirmation
    Prisma-->>Backend: Created Ticket
    Backend-->>Frontend: Success Response
    Frontend-->>User: Ticket Displayed
```

### API Request Flow

```mermaid
flowchart TD
    A[Client Request] --> B[Express Router]
    B --> C[Validation Middleware]
    C --> D[Controller]
    D --> E[Prisma Service]
    E --> F[Supabase PostgreSQL]
    F --> G[JSON Response]
    G --> H[Client UI]
```

### Ticket Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> In_Progress
    Open --> Closed
    In_Progress --> Resolved
    In_Progress --> Closed
    Resolved --> Closed
    Closed --> [*]
```

### Ticket Creation Flow

```mermaid
sequenceDiagram
    participant User
    participant Form
    participant API
    participant DB
    User->>Form: Fill Ticket Details
    Form->>API: POST Request
    API->>DB: Validate & Store
    DB-->>API: Success
    API-->>Form: Confirmation
    Form-->>User: Ticket Created
```

### Comment System Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant DB
    User->>Frontend: Add Comment
    Frontend->>Backend: POST /tickets/:id/comments
    Backend->>DB: Insert Comment
    DB-->>Backend: Success
    Backend-->>Frontend: Updated Comments
    Frontend-->>User: Comment Displayed
```

### Frontend Component Architecture

```mermaid
flowchart TB
    App[App Component]
    App --> TicketList[Ticket List]
    App --> TicketDetail[Ticket Detail]
    App --> CreateTicket[Create Ticket Form]
    TicketList --> Filters[Filters & Search]
    TicketList --> Pagination[Pagination]
    TicketDetail --> Comments[Comments Section]
    TicketDetail --> StatusUpdate[Status Update]
```

### Backend Request Processing

```mermaid
flowchart LR
    A[HTTP Request] --> B[Express Middleware]
    B --> C[Route Handler]
    C --> D[Input Validation]
    D --> E[Prisma Query]
    E --> F[Database]
    F --> G[Response Formatter]
    G --> H[HTTP Response]
```

### Cache Update Flow

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Cache
    participant API
    User->>UI: Delete Ticket
    UI->>Cache: Invalidate Queries
    UI->>API: DELETE Request
    API-->>UI: Success
    UI->>Cache: Refetch Data
    Cache-->>UI: Updated List
    UI-->>User: Ticket Removed
```

---

## Tech Stack

### Frontend

* **React 19** - UI framework with Vite for build tooling
* **TypeScript** - Type safety across all components
* **Tailwind CSS** - Utility-first CSS framework
* **TanStack Query** - Server state caching, background refetching, optimistic mutations
* **Axios** - Promise-based HTTP client for API communication
* **Vite** - Fast development server and production build tool
* **React Router** - Client-side routing (via `useSearchParams` for filters/pagination)

### Backend

* **Node.js + Express 5** - REST API server with middleware architecture
* **TypeScript** - Type safety across API layer
* **Prisma ORM** - Type-safe database access with migrations
* **PostgreSQL** - Relational database hosted on Supabase
* **Zod** - Runtime schema validation for request payloads
* **CORS** - Cross-origin resource sharing for frontend communication
* **Vitest + Supertest** - Unit and API integration testing

### Infrastructure

* **Vercel** - Serverless deployment for both frontend and backend
* **Supabase** - Managed PostgreSQL database
* **Prisma Accelerate** - Connection pooling for serverless environments

---

## Features

* **Ticket CRUD Operations:** Complete create, read, update, and delete functionality for service tickets.
* **Status Management:** Tickets move through a lifecycle of `OPEN`, `IN_PROGRESS`, `RESOLVED`, and `CLOSED` states with enforced transitions.
* **Priority Levels:** Support for `LOW`, `MEDIUM`, `HIGH`, and `URGENT` priority classifications.
* **Comments with cascade deletion:** 1-to-many relational comment model per ticket with author tracking and automatic cascade deletion.
* **Search Functionality:** Full-text search across ticket titles and descriptions with real-time filtering.
* **Advanced Filtering:** Multi-factor filtering by status, priority, and text query.
* **Server-Side Sorting:** Sort by creation date (newest/oldest) and updated date with URL-persisted state.
* **Pagination:** Server-side pagination with configurable page sizes and navigation controls.
* **Ticket Detail Views:** Individual ticket pages displaying full details, comment threads, and status update controls.
* **Form Validation:** Client-side and server-side validation using Zod schemas with user-friendly error messages.
* **Responsive UI:** Clean, accessible interface built with Tailwind CSS.
* **Real-Time Updates:** TanStack Query provides automatic background refetching and cache invalidation.

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check endpoint |
| GET | `/api/tickets` | List tickets with pagination, filtering, and sorting |
| POST | `/api/tickets` | Create a new ticket |
| GET | `/api/tickets/:id` | Retrieve a single ticket by ID |
| PATCH | `/api/tickets/:id` | Update ticket fields (title, description, status, priority) |
| DELETE | `/api/tickets/:id` | Delete a ticket and its comments |
| POST | `/api/tickets/:id/comments` | Add a comment to a ticket |
| GET | `/api/tickets/:id/comments` | List all comments for a ticket |
| DELETE | `/api/tickets/:id/comments/:commentId` | Delete a specific comment |

### Query Parameters (GET /api/tickets)

| Parameter | Type | Description |
|-----------|------|-------------|
| `q` | string | Search query for title/description |
| `status` | string | Filter by ticket status |
| `priority` | string | Filter by priority level |
| `page` | number | Page number (default: 1) |
| `limit` | number | Items per page (default: 10, max: 100) |
| `sortBy` | string | Sort field (`createdAt`, `updatedAt`) |
| `sortOrder` | string | Sort direction (`asc`, `desc`) |

### Response Format

```json
{
  "tickets": [...],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 42,
    "totalPages": 5
  }
}
```

---

## Project Structure

```text
mini-ticket-system/
├── backend/
│   ├── src/
│   │   ├── index.ts          # Express server entry point
│   │   ├── routes/
│   │   │   └── tickets.ts    # Ticket and comment route handlers
│   │   └── lib/
│   │       └── prisma.ts     # Prisma client singleton
│   ├── prisma/
│   │   ├── schema.prisma     # Database schema (Ticket, Comment models)
│   │   └── migrations/       # Database migration history
│   ├── tests/
│   │   ├── api.test.ts       # API integration tests (Vitest + Supertest)
│   │   └── setup.ts          # Test database setup
│   ├── package.json
│   ├── tsconfig.json
│   └── vercel.json           # Vercel serverless configuration
├── frontend/
│   ├── src/
│   │   ├── main.tsx          # React entry point
│   │   ├── App.tsx           # Main application component with routing
│   │   ├── api.ts            # API client functions
│   │   ├── components/
│   │   │   ├── TicketList.tsx      # Ticket list with filters and pagination
│   │   │   ├── TicketDetail.tsx    # Individual ticket view with comments
│   │   │   └── CreateTicket.tsx    # Ticket creation form
│   │   └── styles/
│   │       └── globals.css   # Tailwind CSS and global styles
│   ├── package.json
│   ├── vite.config.ts
│   └── vercel.json
└── README.md
```

---

## Bonus Features Implemented

* Server-side pagination with URL state persistence
* Server-side sorting (createdAt, updatedAt)
* Ticket comments with cascade relationship handling
* Input validation on frontend and backend using Zod
* Deletion confirmation dialog with loading states
* Test suite using Vitest and Supertest for API integration
* Responsive design with accessible form controls
* Error handling and user feedback with loading indicators

---

## Local Development Setup

### Prerequisites

* Node.js 18 or higher
* PostgreSQL database (or Supabase account)
* npm or yarn package manager

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables by creating a `.env` file:
   ```env
   DATABASE_URL="postgresql://user:password@host:5432/database?sslmode=require"
   ```

4. Generate Prisma client and run migrations:
   ```bash
   npx prisma generate
   npx prisma migrate deploy
   ```

5. Start the development server:
   ```bash
   npm run dev
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables by creating a `.env` file:
   ```env
   VITE_API_URL=http://localhost:3001
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

---

## Testing

### Backend Tests

```bash
cd backend
npm test
```

Tests use Vitest with Supertest for API integration testing. The test suite includes:

* Ticket creation with validation
* Status transition validation
* Comment creation and cascade deletion
* Pagination and filtering behavior
* Error handling for invalid inputs

---

## Deployment Setup

### Vercel Configuration

**Frontend (`frontend/vercel.json`):**
```json
{
  "framework": "vite",
  "buildCommand": "npm run build",
  "outputDirectory": "dist"
}
```

**Backend (`backend/vercel.json`):**
```json
{
  "version": 2,
  "builds": [
    {
      "src": "src/index.ts",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "src/index.ts"
    }
  ]
}
```

### Environment Variables

**Frontend (Vercel):**
- `VITE_API_URL`: Backend API base URL

**Backend (Vercel):**
- `DATABASE_URL`: Supabase PostgreSQL connection string

### Live URLs

- **Frontend:** https://mini-ticket-system-frontend.vercel.app
- **Backend:** https://mini-ticket-system-backend.vercel.app
- **Live Base URL:** https://mini-ticket-system-frontend.vercel.app
