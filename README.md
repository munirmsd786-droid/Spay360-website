# SPAY360

A complete digital wallet / smart points platform consisting of three applications in a single repository:

| Directory     | Description                                          | Stack                                      |
| ------------- | ---------------------------------------------------- | ------------------------------------------ |
| `backend/`    | REST API — authentication, funds, payments, reports  | ASP.NET Core 9, EF Core, SQL Server, JWT    |
| `apps/mobile-app/` | End-user mobile application (Expo / React Native) | Expo, React Native, TypeScript             |
| `apps/webui/` | Admin dashboard web application                      | Next.js 15, TypeScript, Tailwind, NextAuth |

## 📁 Repository Structure

```
spay360/
├── backend/               # ASP.NET Core API (Clean Architecture)
│   ├── API/               # Web API layer (controllers, middleware)
│   ├── DataAccess/        # Data layer (DbContext, services, seeders)
│   ├── Domain/            # Entities, DTOs, enums
│   └── Database/          # SQL scripts
└── apps/
    ├── mobile-app/        # Expo / React Native app
    │   ├── app/           # File-based routes (auth, funds, shop, team, …)
    │   ├── components/    # Reusable UI components
    │   ├── store/         # Auth context / state
    │   └── lib/           # API client & utilities
    └── webui/             # Next.js admin dashboard
        └── src/
            ├── app/       # App Router pages
            ├── components/# Dashboard & UI components
            ├── hooks/     # Custom React hooks
            └── lib/       # Utilities & API helpers
```

## 🚀 Getting Started

### Prerequisites

- .NET 9 SDK
- Node.js 18+
- npm or yarn
- Docker (for SQL Server)
- Expo Go or a simulator (for the mobile app)

### 1. Backend API (`backend/`)

```bash
cd backend
# Start SQL Server in Docker, then:
cd API
dotnet run
```

API runs at `http://localhost:5000` — Swagger at `http://localhost:5000/swagger`.

> ⚠️ Copy and configure `appsettings.*.json` locally. Secret files are git-ignored.

### 2. Admin Dashboard (`apps/webui/`)

```bash
cd apps/webui
npm install
cp .env.example .env.local   # if present
npm run dev
```

Dashboard runs at `http://localhost:3000`.

### 3. Mobile App (`apps/mobile-app/`)

```bash
cd apps/mobile-app
npm install
npx expo start
```

Scan the QR code with Expo Go, or open an emulator/simulator.

## 🔑 Environment Variables

Each app expects its own local environment/config files (all git-ignored):

- **backend**: `appsettings.json`, `appsettings.Development.json` — DB connection, JWT secret
- **webui**: `.env.local` — NextAuth secret, API URL
- **mobile-app**: `.env.local` — API URL

## 🧱 Tech Stack

- **Backend**: ASP.NET Core 9, Entity Framework Core 9, SQL Server, JWT, Dapper, Swagger
- **Mobile**: Expo, React Native, TypeScript, file-based routing
- **Web**: Next.js 15, TypeScript, Tailwind CSS, NextAuth.js, shadcn/ui, Recharts

## 📄 License

Private / proprietary — all rights reserved.
