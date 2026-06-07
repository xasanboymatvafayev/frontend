# Baliq Savdosi Platformasi Frontend

Professional enterprise React frontend for a fish trading platform. Backend, database, FastAPI, PostgreSQL and bot code are intentionally not included.

## Stack

- React 19 + Vite
- TailwindCSS responsive UI with Light/Dark mode
- React Router DOM
- Axios API layer
- Zustand stores
- React Hook Form + Zod validation
- TanStack Query
- Socket.io Client
- Leaflet Maps
- Recharts

## Features

- Auth pages: Login, Register, Forgot Password, OTP Verification, Reset Password
- Farm registration: name, surname, phone, password, farm name, region, district, GPS, image, STIR; statuses `PENDING`, `APPROVED`, `REJECTED`
- Driver registration: personal info, vehicle info, load capacity, license image, technical passport image
- Separate dashboards and routes for:
  - Mijoz
  - Ferma Egasi
  - Haydovchi-facing logistics components through GPS/order interfaces
  - Admin
  - Menejer
  - Super Admin
- Telegram-style chat interface with message panel, file upload and image upload controls
- Leaflet GPS monitoring page
- Professional order status timeline:
  `PENDING → CONFIRMED → DRIVER_ASSIGNED → LOADING → IN_TRANSIT → DELIVERED → CANCELLED`
- Recharts dashboard visualizations: Bar, Pie, Line and Area charts
- Loading skeletons, toast notifications and error boundary
- Complete API service layer under `src/services/api/`

## Project structure

```text
frontend/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── hooks/
│   ├── layouts/
│   ├── pages/
│   ├── routes/
│   ├── services/
│   ├── store/
│   ├── types/
│   └── utils/
├── package.json
├── vite.config.js
├── eslint.config.js
├── tailwind.config.js
└── README.md
```

## Setup

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Lint

```bash
npm run lint
```

## Environment variables

Copy `.env.example` to `.env` and set real backend endpoints when available:

```bash
VITE_API_BASE_URL=https://your-backend.example.com/api
VITE_SOCKET_URL=https://your-backend.example.com
```

The frontend does not use mock API responses. Pages are wired to endpoint interfaces and show empty/loading states until a real backend is connected.
