# AgriAuction Hub

AgriAuction Hub is a full-stack MERN application for crop auctions, bidding, authentication, and profile management.

## Screenshots

| Home Page                                                   | How It Works                                                   |
| ----------------------------------------------------------- | -------------------------------------------------------------- |
| ![Home Page](screenshot/screenshot-2026-03-01-11-58-18.png) | ![How It Works](screenshot/screenshot-2026-03-01-11-58-29.png) |

| Farmer Dashboard                                                   | Create Auction                                                   |
| ------------------------------------------------------------------ | ---------------------------------------------------------------- |
| ![Farmer Dashboard](screenshot/screenshot-2026-03-01-11-58-42.png) | ![Create Auction](screenshot/screenshot-2026-03-01-11-58-45.png) |

| Transaction History                                                   | Login Page                                                   |
| --------------------------------------------------------------------- | ------------------------------------------------------------ |
| ![Transaction History](screenshot/screenshot-2026-03-01-11-58-49.png) | ![Login Page](screenshot/screenshot-2026-03-01-12-00-22.png) |

| Register Page                                                   |     |
| --------------------------------------------------------------- | --- |
| ![Register Page](screenshot/screenshot-2026-03-01-12-00-26.png) |     |

## Tech Stack

- **Frontend:** React, Vite, Redux Toolkit, Tailwind CSS, DaisyUI, i18next
- **Backend:** Node.js, Express, MongoDB (Mongoose), Passport (Google OAuth), Cloudinary, Nodemailer

## Project Structure

```text
AgriAuction-Hub-main/
├── backend/
└── frontend/
```

## Prerequisites

- Node.js 18+
- npm 9+
- MongoDB (local or Atlas)
- Cloudinary account (for image upload)
- Google OAuth credentials (for Google login)
- Gmail app password (for email verification)

## Environment Variables

Create `backend/.env`:

```env
# Server
PORT=8000
NODE_ENV=development

# Database
MONGO_URI=mongodb://127.0.0.1:27017

# Auth
JWT_SECRET=your_jwt_secret
SESSION_SECRET=your_session_secret
CLIENT_URL=http://localhost:5173

# Google OAuth
CLIENT_ID=your_google_client_id
CLIENT_SECRET=your_google_client_secret

# Cloudinary
CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# Email (Gmail SMTP)
GMAIL_USER=your_email@gmail.com
GMAIL_PASS=your_gmail_app_password
```

Create `frontend/.env`:

```env
VITE_API_URL=http://localhost:8000
```

## Installation

From the project root:

```bash
cd backend
npm install

cd ../frontend
npm install
```

## Run Locally

Open two terminals.

### 1) Start backend

```bash
cd backend
npm run start
```

Backend runs on `http://localhost:8000` when `PORT=8000`.

### 2) Start frontend

```bash
cd frontend
npm run dev
```

Frontend runs on `http://localhost:5173`.

## Available Scripts

### Backend (`backend/package.json`)

- `npm run start` - Start with Nodemon
- `npm run dev` - Start with Node

### Frontend (`frontend/package.json`)

- `npm run dev` - Start Vite development server
- `npm run build` - Build production bundle
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## API Base URL

`/api/v1`

## Main API Routes

### User

- `POST /api/v1/users/register`
- `POST /api/v1/users/login`
- `POST /api/v1/users/logout`
- `GET /api/v1/users/profile` (auth required)
- `PUT /api/v1/users/profile` (auth required)
- `GET /api/v1/users/verify-email/:token`
- `POST /api/v1/users/resend-verification`

### Auctions

- `POST /api/v1/auctions` (auth required)
- `GET /api/v1/auctions/get`
- `GET /api/v1/auctions/:id`
- `PUT /api/v1/auctions/:id` (auth required)
- `PUT /api/v1/auctions/:id/close` (auth required)
- `DELETE /api/v1/auctions/:id` (auth required)

### Bids

- `POST /api/v1/bids` (auth required)
- `GET /api/v1/bids/:auctionId` (auth required)

### Auth (Google)

- `GET /api/v1/auth/google`
- `GET /api/v1/auth/google/callback`
- `GET /api/v1/auth/current-user`
- `GET /api/v1/auth/logout`

## Notes

- Cookies are used for auth/session handling.
- The backend CORS origin is currently set to `http://localhost:5173`.
- Database name is configured in code as `AgriAuctionHub`.

---

If you want, I can also refresh `frontend/README.md` so both READMEs are consistent and non-duplicative.
