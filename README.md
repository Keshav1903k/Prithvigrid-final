# PrithviGrid

Full-stack web application for PrithviGrid, a residential and commercial construction platform built with React, TypeScript, Express, and MongoDB.

## Overview

The project consists of a React single-page application in the root directory and a TypeScript Express REST API inside `server/`.

- **Public Website:** Showcases company information, construction services, portfolio projects with detail pages, execution workflow, client testimonials, editorial articles, and a project inquiry form.
- **Admin Console (`/admin`):** Protected dashboard for staff to review and update incoming client inquiries, browse registered projects, and generate construction cost estimates.
- **Backend API (`/api`):** Handles JWT authentication, CRUD operations for inquiries, projects, blogs, services, and testimonials, plus real-time construction cost estimation. Uses MongoDB via Mongoose and includes a local JSON fallback store (`server/data/store.json`) if MongoDB is unavailable during local development.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, React Router DOM, Framer Motion, Lenis, Axios, Lucide React
- **Backend:** Node.js, Express 4, TypeScript, Mongoose, JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, `cors`, `morgan`
- **Database:** MongoDB (MongoDB Atlas or local MongoDB)
- **Deployment:** Vercel Multi-Services (`vercel.json`)

## Project Structure

```text
Prithvigrid-Final/
├── public/                 # Static assets
├── src/                    # React frontend source
│   ├── assets/             # Logos and images
│   ├── components/         # Shared UI and layout components
│   ├── pages/              # Route pages (Home, About, Services, Projects, etc.)
│   │   └── admin/          # AdminLogin and AdminDashboard
│   ├── services/           # Axios API client (src/services/api.ts)
│   └── App.tsx             # Router and layout setup
├── server/                 # Express backend
│   ├── src/
│   │   ├── config/         # Database connection and local JSON fallback store
│   │   ├── controllers/    # Route handlers
│   │   ├── middleware/     # JWT auth and role checks
│   │   ├── models/         # Mongoose schemas
│   │   ├── routes/         # API route definitions
│   │   ├── index.ts        # Express app entry point
│   │   └── seed.ts         # Database seeder
│   ├── package.json
│   └── tsconfig.json
├── package.json
├── vite.config.ts
└── vercel.json
```

## Getting Started

### Prerequisites

- Node.js 18+
- npm
- A MongoDB connection string (MongoDB Atlas or local MongoDB instance)

### 1. Install Dependencies

```bash
npm install
```

The `postinstall` script automatically installs dependencies inside `server/` as well.

### 2. Configure Environment Variables

Create `server/.env` based on `server/.env.example`:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/prithvigrid
JWT_SECRET=your_jwt_secret
CLIENT_URL=http://localhost:5173
ADMIN_DEFAULT_EMAIL=admin@prithvigrid.com
ADMIN_DEFAULT_PASSWORD=your_admin_password
```

If `MONGODB_URI` is not reachable locally, the server automatically falls back to storing data in `server/data/store.json`.

### 3. Run Locally

Start both the Express API server (port `5000`) and the Vite dev server (port `5173`) concurrently:

```bash
npm run dev
```

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:5000/api`
- Admin Portal: `http://localhost:5173/admin/login`

### Other Scripts

- `npm run dev:client` - Run only the Vite frontend
- `npm run dev:server` - Run only the Express backend
- `npm run seed` - Seed initial projects, blogs, services, testimonials, sample inquiries, and the default admin user
- `npm run build` - Build both the server TypeScript code and the client production bundle
- `npm run lint` - Run ESLint across the frontend

## API Endpoints

- `GET /api/health` - Server and database status
- `POST /api/auth/login` - Authenticate admin/staff user
- `POST /api/auth/register` - Register a user
- `GET /api/auth/me` - Get current authenticated user
- `GET /api/auth/stats` - Dashboard counts (Admin)
- `GET /api/inquiries` - List inquiries with optional `status` and `search` filters (Admin)
- `POST /api/inquiries` - Submit a new client inquiry
- `GET /api/inquiries/:id` - Get inquiry details (Admin)
- `PATCH /api/inquiries/:id` - Update inquiry status or notes (Admin)
- `DELETE /api/inquiries/:id` - Delete an inquiry (Admin)
- `GET /api/projects` - List portfolio projects
- `GET /api/projects/:id` - Get single project details
- `POST /api/projects`, `PUT /api/projects/:id`, `DELETE /api/projects/:id` - Manage projects (Admin)
- `GET /api/blogs`, `GET /api/blogs/:id` - Fetch editorial articles
- `POST /api/blogs`, `PUT /api/blogs/:id`, `DELETE /api/blogs/:id` - Manage articles (Admin)
- `GET /api/services`, `GET /api/services/:id` - Fetch services
- `GET /api/testimonials` - Fetch client testimonials
- `POST /api/estimates/calculate` - Calculate construction cost and timeline estimate

## Deployment (Vercel)

This repository includes a `vercel.json` configured for Vercel Multi-Services:

- `/api/(.*)` routes to the `server` Express service (`server/`)
- `/(.*)` routes to the `app` Vite service (`.`)

When deploying on Vercel, set `MONGODB_URI` and `JWT_SECRET` in the project's Environment Variables.
