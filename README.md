# Smart Garbage Management System

Smart Garbage is a full-stack waste-management platform for monitoring smart bins, managing collection drivers, tracking bin fill levels, and supporting real-time communication between administrators and drivers.

The project is organized as a React/Vite frontend and an Express/PostgreSQL backend. Smart-bin devices report sensor data to the backend, while the web dashboard presents live and historical waste-management information.

## Features

- Admin authentication with JWT and secure password cookies
- Admin profile management and profile photo uploads
- Password recovery for admins and drivers
- Driver creation, editing, activation, assignment, and deletion
- Bin creation, editing, deletion, assignment, status, location, and capacity management
- GPS coordinates and map-based bin visualization
- Distance-based fill-level calculation for IoT/smart-bin devices
- Collection confirmation with optional proof-of-collection photos
- Historical daily, weekly, and monthly bin analytics
- Top-bins analytics and aggregate fill-level reporting
- Real-time admin/driver messaging with Socket.IO
- Driver performance and assigned-bin views
- REST API test runner with configurable test cases

## Technology Stack

| Area | Technology |
| --- | --- |
| Frontend | React 19, Vite 7, React Router 7 |
| UI | Tailwind CSS 4, Lucide React, Recharts |
| Maps | React Leaflet, Leaflet |
| Real-time communication | Socket.IO client/server |
| Backend | Node.js, Express 5 |
| Database | PostgreSQL |
| Authentication | JSON Web Tokens, bcrypt/bcryptjs |
| File storage | Cloudinary and Multer |
| Email | SendGrid |
| Deployment examples | Render (backend) and Vercel (frontend) |

## Repository Structure

```text
smart-garbage/
├── backend/
│   ├── config/                 # Cloudinary and Multer configuration
│   ├── controllers/            # REST business logic
│   ├── lib/utils/              # JWT and email helpers
│   ├── middleware/             # Admin and driver authentication
│   ├── routes/                 # Express route definitions
│   ├── db.js                   # PostgreSQL connection pool
│   ├── server.js               # HTTP, REST, and Socket.IO server
│   ├── tables.sql              # Database schema and triggers
│   ├── QUICK_FIX.sql           # Database maintenance SQL
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── api/                # Backend API clients
│   │   ├── components/         # Reusable UI components
│   │   ├── context/            # Authentication and Socket.IO state
│   │   ├── layouts/            # Application layouts
│   │   └── pages/              # Dashboard, bins, drivers, maps, and analytics
│   ├── vite.config.js
│   └── package.json
├── test/
│   ├── unit/                   # Node unit tests
│   └── integration/            # Backend integration tests
├── api-testcases/
│   ├── cases.*.json            # API test suites
│   └── run-api-tests.mjs       # API test runner
├── render.yaml                 # Example Render backend deployment
├── ANALYTICS_DOCUMENTATION.md
├── ANALYTICS_COMPLETE_FIX.md
├── ANALYTICS_FIX_GUIDE.md
└── MESSAGING_CHECKLIST.md
```

## Prerequisites

- Node.js 18 or newer
- npm
- PostgreSQL
- A Cloudinary account for image uploads
- A SendGrid account and verified sender for password-reset email

## Installation

Clone the repository and install dependencies for the backend and frontend:

```bash
git clone https://github.com/Himel-032/smart-garbage.git
cd smart-garbage

cd backend
npm install

cd ../frontend
npm install
```

The repository's root `package.json` is only a shared dependency container for Socket.IO; the application dependencies are installed separately in `backend` and `frontend`.

## Database Setup

Create a PostgreSQL database and run the main schema:

```bash
psql "<DATABASE_URL>" -f backend/tables.sql
```

The schema creates:

- `admins` - administrator accounts and password-reset records
- `drivers` - driver accounts, status, and password-reset records
- `bins` - capacity, fill level, assignment, status, GPS position, and collection photo
- `bin_readings` - historical fill-level measurements
- `messages` - admin/driver conversation messages
- `set_updated_at()` and `trigger_log_bin_readings` - automatic timestamps and fill-level history

A bin reading is inserted automatically whenever `bins.current_level` changes. A separate trigger for general table updates also maintains `updated_at` values.

If you need representative analytics records for development, load `backend/sample_analytics_data.sql`.

## Environment Variables

Create `backend/.env`:

```dotenv
PORT=5000
DATABASE_URL=postgresql://user:password@host:5432/database
JWT_SECRET=replace-with-a-long-random-secret

CLIENT_URL=http://localhost:5173
FRONTEND_URL=http://localhost:5173

SENDGRID_API_KEY=your-sendgrid-api-key
GMAIL_USER=your-verified-sender@example.com

CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-cloudinary-api-key
CLOUDINARY_API_SECRET=your-cloudinary-api-secret

BIN_AUTH_TOKEN=replace-with-a-private-device-token
COOKIE_SECURE=false
COOKIE_SAME_SITE=lax
```

Create `frontend/.env.local`:

```dotenv
VITE_API_URL=http://localhost:5000/
```

`VITE_API_URL` must include the trailing slash because frontend API modules append paths such as `api/bins/`.

### Environment Variable Reference

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `JWT_SECRET` | Yes | Signs admin and driver JWTs |
| `PORT` | No | Backend port; defaults to `5000` |
| `CLIENT_URL` | Yes in deployed environments | Allowed frontend origin for REST CORS |
| `FRONTEND_URL` | Yes for password reset | Base URL used in reset links |
| `SENDGRID_API_KEY` | Yes for password reset email | SendGrid API credential |
| `GMAIL_USER` | Yes for password reset email | Verified sender email |
| `CLOUDINARY_*` | Yes for photo uploads | Cloudinary image credentials |
| `BIN_AUTH_TOKEN` | Yes for device reports | Shared authorization token for `/api/bins/data` |
| `COOKIE_SECURE` | No | Set to `true` when cookies must require HTTPS |
| `COOKIE_SAME_SITE` | No | Overrides the auth cookie SameSite policy |
| `VITE_API_URL` | Yes | Frontend API base URL |

For production, set `COOKIE_SECURE=true`, `COOKIE_SAME_SITE=none`, and use the deployed frontend and backend origins for `CLIENT_URL` and `FRONTEND_URL`.

## Running Locally

Start the backend:

```bash
cd backend
npm run dev
```

The backend listens on `http://localhost:5000` by default.

Start the frontend in a second terminal:

```bash
cd frontend
npm run dev
```

Vite normally serves the dashboard at `http://localhost:5173`.

Open `http://localhost:5173/login` and log in with an existing admin account. Add admin and driver accounts through the database or the application's protected APIs.

## Application Routes

### Frontend Routes

| Route | Purpose |
| --- | --- |
| `/login` | Admin login |
| `/forgot-password` | Request an admin password reset |
| `/reset-password/:token` | Reset an admin password |
| `/driver/reset-password/:token` | Reset a driver password |
| `/dashboard` | System dashboard |
| `/bins` | Bin inventory and filtering |
| `/bins/add` | Add a bin |
| `/bins/edit/:id` | Edit a bin |
| `/map` | Map of bin locations |
| `/drivers` | Driver directory |
| `/drivers/add` | Create a driver |
| `/drivers/edit/:id` | Edit a driver |
| `/drivers/detail/:id` | Driver details |
| `/drivers/:id/performance` | Driver performance |
| `/messages` | Admin conversations |
| `/messages/:driverId` | Conversation with a driver |
| `/analytics` | Fill-level analytics |
| `/profile` | Admin profile |

## REST API

All protected REST routes require a bearer JWT in the `Authorization` header. Authentication is separate for admins and drivers.

### Authentication

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| `POST` | `/api/auth/login` | Public | Admin login |
| `POST` | `/api/auth/logout` | Admin | Admin logout |
| `GET` | `/api/auth/me` | Admin | Current admin profile |
| `PUT` | `/api/auth/profile` | Admin | Update profile and optional photo |
| `POST` | `/api/auth/forgot-password` | Public | Send reset email |
| `POST` | `/api/auth/reset-password/:token` | Public | Reset password |
| `GET` | `/api/auth/validate-reset-token/:token` | Public | Validate reset token |

### Bins

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/bins` | Admin | List all bins |
| `POST` | `/api/bins/add` | Admin | Create a bin |
| `GET` | `/api/bins/unassigned` | Admin | List unassigned bins |
| `GET` | `/api/bins/:id` | Admin | Get a bin |
| `PUT` | `/api/bins/:id` | Admin | Update a bin |
| `DELETE` | `/api/bins/:id` | Admin | Delete a bin |
| `GET` | `/api/bins/assigned` | Driver | List assigned bins |
| `PUT` | `/api/bins/:id/collect` | Driver | Mark a bin collected; accepts multipart `photo` |
| `POST` | `/api/bins/data` | Device token | Submit IoT sensor data |

### Drivers

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/drivers` | Admin | List drivers |
| `POST` | `/api/drivers` | Admin | Create a driver |
| `GET` | `/api/drivers/:id` | Admin | Get a driver |
| `PUT` | `/api/drivers/:id` | Admin | Update a driver |
| `DELETE` | `/api/drivers/:id` | Admin | Delete a driver |
| `PUT` | `/api/drivers/assign/bins` | Admin | Assign bins to a driver |
| `GET` | `/api/drivers/:id/performance` | Admin | Get driver performance |
| `POST` | `/api/drivers/login` | Public | Driver login |
| `POST` | `/api/drivers/logout` | Driver | Driver logout |
| `GET` | `/api/drivers/home` | Driver | Driver summary |
| `POST` | `/api/drivers/forgot-password` | Public | Send driver reset email |
| `POST` | `/api/drivers/reset-password/:token` | Public | Reset driver password |
| `GET` | `/api/drivers/validate-reset-token/:token` | Public | Validate driver reset token |

### Messages

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/messages/search-drivers` | Admin | Search drivers |
| `GET` | `/api/messages/conversations` | Admin | List admin conversations |
| `GET` | `/api/messages/admin` | Admin | Fetch an admin conversation |
| `POST` | `/api/messages/admin` | Admin | Send an admin message |
| `GET` | `/api/messages/driver-conversations` | Driver | List driver conversations |
| `GET` | `/api/messages/driver` | Driver | Fetch a driver conversation |
| `POST` | `/api/messages/driver` | Driver | Send a driver message |
| `PUT` | `/api/messages/mark-read` | Admin | Mark messages as read |

### Analytics

| Method | Endpoint | Query | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/analytics/bin/:binId` | `range=daily\|weekly\|monthly` | One bin's fill-level history |
| `GET` | `/api/analytics/bins` | `range=daily\|weekly\|monthly` | Aggregate fill-level history |
| `GET` | `/api/analytics/top` | `top=N` | Highest-average-fill bins |

## IoT Bin Device Integration

Send sensor readings to:

```http
POST /api/bins/data
Authorization: <BIN_AUTH_TOKEN>
Content-Type: application/json
```

Example payload:

```json
{
  "device_name": "BIN-001",
  "weight_gm": 450,
  "distance_cm": 6.5
}
```

The device name must match the bin's `name` column.

The backend converts distance to volume using the bin's configured capacity. The current implementation treats 14 cm as empty and values below 14 cm as progressively fuller:

```text
fill ratio = (14 - distance_cm) / 14
volume_liters = round(fill ratio * bin capacity)
```

The fill level is clamped between 0.5 cm and 14 cm. Updates are written only when the volume changes by more than 3% of the bin's capacity, and a sensor-conflict check skips values that imply more than 30% fill with less than 20 g of weight.

## Real-Time Messaging

Socket.IO uses the JWT for authentication:

```javascript
const socket = io("http://localhost:5000", {
  auth: {
    token: jwtToken,
  },
});

socket.emit("joinRoom", roomName);
socket.emit("sendMessage", {
  receiver_role: "driver",
  receiver_id: 1,
  content: "Please check assigned bins.",
});
```

Accepted users must be an active, pending, or inactive driver or an existing admin. The server stores every message in PostgreSQL and emits it to the sender and receiver conversation rooms.

## Testing

Run the unit test suite:

```bash
node --test test/unit/*.test.mjs
```

Run integration tests:

```bash
node --test test/integration/*.test.mjs
```

Run all tests under `test/`:

```bash
node --test test/**/*.test.mjs
```

Lint and build the frontend:

```bash
cd frontend
npm run lint
npm run build
```

For configurable REST API suites, copy the sample environment and credentials files, fill in real test values, and run the backend test runner:

```bash
cp api-testcases/env.sample.json api-testcases/env.json
cp api-testcases/credentials.sample.json api-testcases/credentials.json

node api-testcases/run-api-tests.mjs
node api-testcases/run-master-controller.mjs
```

The API runner supports status checks, JSON path assertions, authentication profiles, value capture, and controller-specific suites. See `api-testcases/README.md` for the complete format.

## Deployment

### Backend on Render

`render.yaml` provides an example Render web service with:

- Root directory: `backend`
- Build command: `npm install`
- Start command: `npm start`

Add all required backend environment variables in the Render service settings.

### Frontend on Vercel

Deploy the `frontend` directory with Vite settings:

- Framework preset: Vite
- Build command: `npm run build`
- Output directory: `dist`

Set `VITE_API_URL` to the public backend URL, including the trailing slash. `frontend/vercel.json` rewrites application routes to `index.html` for React Router.

### Deployment Notes

- Use HTTPS in production and set `COOKIE_SECURE=true`.
- Set `COOKIE_SAME_SITE=none` if the frontend and backend are on different domains.
- Keep `JWT_SECRET` and `BIN_AUTH_TOKEN` private and unique.
- Restrict Cloudinary uploads and SendGrid sender credentials to the application.
- The PostgreSQL connection in `backend/db.js` uses SSL with certificate verification disabled; use a managed PostgreSQL provider or a deliberately configured secure connection for production.

## Security Considerations

- Never commit `.env`, credentials, API keys, JWT secrets, or database URLs.
- Keep device authorization tokens private and use HTTPS for sensor traffic.
- Passwords are hashed before storage.
- Protected routes verify JWTs; collection-photo uploads are handled through Multer and Cloudinary.
- Restrict CORS origins and rotate credentials after exposure.

## Additional Documentation

- `ANALYTICS_DOCUMENTATION.md` - analytics API and data behavior
- `ANALYTICS_COMPLETE_FIX.md` - analytics implementation notes
- `ANALYTICS_FIX_GUIDE.md` - analytics troubleshooting
- `MESSAGING_CHECKLIST.md` - messaging implementation checklist
- `api-testcases/README.md` - REST test runner documentation
- `test/README.md` - unit and integration test commands
