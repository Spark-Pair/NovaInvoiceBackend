# NovaInvoice Backend

NovaInvoice Backend is the REST API for the NovaInvoice frontend. It is built with Node.js, Express 5, and MongoDB/Mongoose, and provides account authentication, entity and buyer management, invoice storage and bulk import, and integration with Pakistan's FBR Digital Invoicing API.

## Features

- JWT authentication with developer (`dev`), administrator (`admin`), and client (`client`) roles.
- Entity management, including associated client accounts and per-entity FBR API keys.
- Entity-scoped buyers, invoice CRUD, invoice filtering, and Excel bulk invoice import.
- FBR sandbox and production invoice validation and submission.
- Centralized request error handling and MongoDB connection management, including a direct-host fallback for Atlas SRV lookup failures.

## Requirements

- Node.js 18 or newer and npm.
- MongoDB, either local or MongoDB Atlas.
- FBR API credentials for any FBR validation or submission.

## Local setup

From this directory:

```bash
npm install
```

Create a `.env` file in this directory:

```dotenv
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/novainvoice
JWT_SECRET=replace-with-a-long-random-secret

# Optional fallback when an Atlas SRV connection cannot be resolved:
# MONGO_ATLAS_HOSTS=cluster0-shard-00-00.example.mongodb.net,cluster0-shard-00-01.example.mongodb.net,cluster0-shard-00-02.example.mongodb.net
# MONGO_ATLAS_REPLICA_SET=atlas-example-shard-0

# Set to true only in a serverless deployment such as Vercel:
# VERCEL=true
```

Start the API:

```bash
npm run dev
```

The API listens on `http://localhost:5000` by default. `npm start` runs the same server without nodemon. The API is mounted under `/api`; CORS currently allows requests from any origin.

## Bootstrap accounts

For a local development database, the seed scripts can create or reset the developer and administrator accounts:

```bash
npm run seed:dev
npm run seed:admin
```

The scripts set the usernames and passwords to `dev` / `123456` and `admin` / `123456`, respectively. Use these only for local development. Change the credentials immediately and do not run these seed scripts against a production database.

## API route groups

All paths below are relative to `/api`. Protected routes require `Authorization: Bearer <token>`. Entity-scoped routes resolve the client's entity automatically; an authorized developer or administrator can send `X-Entity-Id: <entity-id>` when acting for a selected entity.

| Group | Paths | Purpose |
| --- | --- | --- |
| Users | `/users/login`, `/users/logout`, `/users/settings` | Login, logout, and user/entity settings |
| User administration | `/users/admins` and `/users/admins/:id/...` | Developer-only admin listing, creation, password reset, session logout, and status changes |
| Entities | `/entities` and `/entities/:id/...` | Create, list, update, deactivate/reactivate, and reset entity passwords |
| Buyers | `/buyers`, `/buyers/:id`, `/buyers/:id/toggle-status` | Entity-scoped buyer creation, listing, updating, and status changes |
| Invoices | `/invoices`, `/invoices/:id`, `/invoices/bulk-upload` | Invoice create/list/update/delete and Excel import |
| Invoice buyers | `/invoices/buyers`, `/invoices/buyers/:id` | Buyer data used by invoice workflows |
| FBR | `/fbr/settings`, `/fbr/settings/keys`, `/fbr/invoices/:id/validate`, `/fbr/invoices/:id/submit` | Manage entity FBR keys and validate or submit invoices |

Specific HTTP methods and access checks are defined in `routes/`.

## Project layout

| Path | Purpose |
| --- | --- |
| `server.js`, `app.js` | Start the HTTP server, connect middleware, and mount routes |
| `config/db.js` | MongoDB connection and Atlas fallback |
| `routes/` | Express route definitions and role requirements |
| `controllers/` | Request handlers for users, entities, buyers, invoices, and FBR |
| `models/` | Mongoose schemas |
| `middlewares/` | Authentication, role checks, entity resolution, uploads, and errors |
| `utils/` | Invoice calculations and FBR payload/client helpers |
| `scripts/` | Local developer and administrator seed commands |

## FBR behavior

FBR API keys are saved per entity for the `sandbox` or `production` environment and are returned to the frontend in masked form. Sandbox validation/submission uses the FBR sandbox endpoints and an invoice scenario ID (default `SN001`); production requests use the production endpoints. The backend validates required fields before sending an invoice and records the resulting status and response on the invoice.

## Security and deployment

- Set a strong, private `JWT_SECRET` and use production MongoDB credentials in deployment.
- Keep `.env` and all API keys out of version control. Restrict database access and configure deployment-level CORS to the frontend's trusted origin.
- Do not use the seed scripts with production data; they reset credentials to known values.
- Set `VERCEL=true` only for a serverless deployment. The app connects to MongoDB per request in that mode; otherwise `server.js` starts the connection before listening.
