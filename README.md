# Grad-Ledger

Grad-Ledger is a blockchain-based academic certificate issuance and verification platform for organisations and independent verifiers. It combines PostgreSQL/Prisma records, Cloudinary document storage, Ethereum smart contracts, and a role-based React interface to create, manage, and verify academic credentials.

**Stack:** React 19 · Vite · Node.js · Express 5 · PostgreSQL 18 · Prisma · Ethereum · Solidity · Hardhat · Ethers.js · Cloudinary · Jest · Supertest

## Table of Contents

- [Key Features](#key-features)
- [Roles](#roles)
- [Screenshots](#screenshots)
- [System Architecture](#system-architecture)
- [Certificate Lifecycle](#certificate-lifecycle)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Local Setup](#local-setup)
- [Environment Variables](#environment-variables)
- [Running the Application](#running-the-application)
- [Database Management](#database-management)
- [Blockchain Commands](#blockchain-commands)
- [API Overview](#api-overview)
- [Testing](#testing)
- [Production Deployment](#production-deployment)
- [Security Considerations](#security-considerations)
- [Known Routes](#known-routes)
- [Troubleshooting](#troubleshooting)

## Key Features

- Organisation registration and platform-level approval workflow
- Super Admin, Organisation Super Admin, Organisation Admin, and public verifier roles
- JWT access and refresh-token authentication with secure cookies
- Certificate PDF upload, validation, SHA-256 hashing, and QR-code stamping
- PDF storage through Cloudinary
- Certificate issuance, retry, revocation, and unrevoke support
- Ethereum smart-contract verification and transaction tracking
- Student email notifications and password-reset emails
- Organisation analytics and certificate/blockchain status reporting
- Certificate, organisation, and audit-log search and filtering
- Student autocomplete during certificate issuance
- PDF and certificate-ID verification, including QR-code verification
- Organisation and administrator enable/disable controls
- Unit and integration test coverage with Jest and Supertest

## Roles

| Role | Responsibilities |
|---|---|
| Super Admin | Approves or rejects organisations, manages all organisations, and views platform analytics |
| Organisation Super Admin | Manages organisation users and profile, issues certificates, handles revocations, and reviews audit logs |
| Organisation Admin | Issues, revokes, unrevoke certificates, retries operations, and reviews available organisational records |
| Verifier | Verifies certificates by PDF upload, certificate ID, or QR code without authentication |

## Screenshots

### Public Home Page

![alt text](screenshots/image.png)

### Organisation Registration

![alt text](screenshots/image-1.png)


### Organisation Login

![alt text](screenshots/image-2.png)

### Super Admin Dashboard

![alt text](screenshots/image-3.png)
### Pending Organisation Reviews

![alt text](screenshots/image-4.png)

### Organisation Super Admin Dashboard

![alt text](screenshots/image-5.png)

### Certificate Issuance

![alt text](screenshots/image-6.png)

### Certificate List
![alt text](screenshots/image-7.png)

### Administrator Management

![alt text](screenshots/image-8.png)

### Audit Log
![alt text](screenshots/image-9.png)

### Public Certificate Verification
![alt text](screenshots/image-10.png)

![Results after Verification](screenshots/image-11.png)

## System Architecture

```text
React/Vite client
       |
       | REST API + HTTP-only cookies
       v
Express backend --> PostgreSQL/Prisma
       |              |
       |              --> Organisations, users, students,
       |                  certificates, audit logs, tokens
       |
       +--> Cloudinary (certificate documents and organisation assets)
       |
       +--> Nodemailer (registration, credentials, reset and status emails)
       |
       +--> Ethereum/Hardhat RPC --> CertificateRegistry smart contract
```

### Components

- **`client/`**: React UI, protected routes, authentication context, API clients, and role-specific pages.
- **`backend/`**: Express routes/controllers, JWT middleware, Prisma integration, email delivery, PDF/QR processing, Cloudinary, and blockchain access.
- **`blockchain/`**: Solidity contract, deployment script, Hardhat configuration, and contract tests.

## Certificate Lifecycle

1. An organisation super admin or admin enters student and academic details.
2. The backend validates the PDF and appends a verification QR page.
3. A SHA-256 certificate hash is generated from the final PDF.
4. The stamped PDF is uploaded to Cloudinary.
5. Certificate metadata is written to PostgreSQL.
6. The certificate is submitted to `CertificateRegistry` on Ethereum.
7. The database status changes between `PENDING`, `CONFIRMED`, or `FAILED`.
8. The student receives an issuance email containing the certificate ID and PDF link.
9. A verifier can validate the document by PDF upload, certificate ID, or QR code.
10. An authorised organisation user can revoke or unrevoke the credential, with the change reflected on-chain and in the database.

## Project Structure

```text
GRAD-LEDGER/
├── backend/
│   ├── config/                 # CORS, Cloudinary, Prisma, blockchain contract
│   ├── controller/             # HTTP request handlers
│   ├── middleware/             # Authentication, authorisation, and uploads
│   ├── prisma/                 # Schema, migrations, and seed script
│   ├── routes/                 # Express route definitions
│   ├── service/                # Email, blockchain, hashing, PDF and token services
│   ├── test/                   # Unit and integration tests
│   ├── uploads/                # Temporary upload directory
│   └── server.js
├── blockchain/
│   ├── contracts/              # CertificateRegistry Solidity contract
│   ├── scripts/                # Deployment scripts
│   ├── test/                   # Smart-contract tests
│   └── hardhat.config.js
├── client/
│   └── src/
│       ├── api/                # Public and authenticated Axios clients
│       ├── components/         # Shared UI and protected-route components
│       ├── context/            # Authentication state
│       ├── hooks/              # Frontend hooks
│       └── pages/              # Public, organisation, verifier, and super-admin pages
|
└── 
```

## Prerequisites

- Node.js 18 or later
- npm
- PostgreSQL
- A Cloudinary account
- SMTP/Mailtrap credentials or an equivalent mail service
- An Ethereum RPC endpoint
- Git

For local blockchain development, Hardhat also requires Node.js-compatible process support on the host machine.

## Local Setup

### 1. Clone and install dependencies

```bash
git clone <repository-url>
cd GRAD-LEDGER

cd backend
npm install

cd ../client
npm install

cd ../blockchain
npm install
```

### 2. Create PostgreSQL databases

Create one development database and one test database, for example:

```text
blockledger_dev
blockledger_test
```

### 3. Configure environment variables

Create or update `backend/.env` and `backend/.env.test` using the tables below. Do not commit real secrets.

### 4. Generate the Prisma client and migrate the database

```bash
cd backend
npx prisma generate
npx prisma migrate dev
npx prisma db seed
```

The seed script creates one platform super admin, one approved organisation, one organisation super admin, one organisation admin, and one sample student.

### 5. Start a local blockchain and deploy the contract

```bash
cd blockchain
npx hardhat node
```

In a second terminal:

```bash
cd blockchain
npx hardhat run scripts/deploy.js --network localhost
```

Use the printed contract address and the RPC URL from the local Hardhat node in `backend/.env`.

### 6. Start the backend and frontend

Backend:

```bash
cd backend
npm run dev
```

Frontend:

```bash
cd client
npm run dev
```

The default URLs are:

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:3500`
- Hardhat RPC: `http://127.0.0.1:8545`

## Environment Variables

### Backend

| Variable | Purpose |
|---|---|
| `PORT` | Express server port |
| `NODE_ENV` | Runtime mode, such as `development`, `production`, or `test` |
| `DATABASE_URL` | PostgreSQL connection string |
| `DATABASE_URL_TEST` | PostgreSQL connection string used by tests |
| `ACCESS_TOKEN_SECRET` | Secret used to sign access JWTs |
| `REFRESH_TOKEN_SECRET` | Secret used to sign refresh JWTs |
| `MAIL_HOST` | SMTP server host |
| `MAIL_PORT` | SMTP server port |
| `MAIL_USER` | SMTP username |
| `MAIL_PASS` | SMTP password |
| `MAIL_FROM` | Sender address used in outgoing emails |
| `SUPER_ADMIN_EMAIL` | Recipient for platform notifications |
| `CLIENT_URL` | Frontend base URL used in email links and QR URLs |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `BLOCKCHAIN_RPC_URL` | Ethereum RPC endpoint |
| `BLOCKCHAIN_PRIVATE_KEY` | Private key used to issue contract transactions |
| `CONTRACT_ADDRESS` | Deployed `CertificateRegistry` address |

Example `backend/.env` structure:

```dotenv
PORT=3500
NODE_ENV=development
DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/blockledger_dev
DATABASE_URL_TEST=postgresql://USER:PASSWORD@localhost:5432/blockledger_test

ACCESS_TOKEN_SECRET=<long-random-secret>
REFRESH_TOKEN_SECRET=<different-long-random-secret>

MAIL_HOST=<smtp-host>
MAIL_PORT=587
MAIL_USER=<smtp-user>
MAIL_PASS=<smtp-password>
MAIL_FROM=noreply@example.com
SUPER_ADMIN_EMAIL=admin@example.com
CLIENT_URL=http://localhost:5173

CLOUDINARY_CLOUD_NAME=<cloud-name>
CLOUDINARY_API_KEY=<api-key>
CLOUDINARY_API_SECRET=<api-secret>

BLOCKCHAIN_RPC_URL=http://127.0.0.1:8545
BLOCKCHAIN_PRIVATE_KEY=<private-key-without-shared-funds>
CONTRACT_ADDRESS=<deployed-contract-address>
```

### Blockchain

The Hardhat project may use `blockchain/.env` for deployment networks:

```dotenv
SEPOLIA_RPC_URL=<rpc-url>
SEPOLIA_PRIVATE_KEY=<testnet-private-key>
```

Never commit `.env` files or private keys. Use dedicated testnet accounts and rotate credentials if a secret is exposed.

## Running the Application

Run all three components separately:

```bash
# Terminal 1 - local blockchain
cd blockchain
npx hardhat node

# Terminal 2 - backend
cd backend
npm run dev

# Terminal 3 - frontend
cd client
npm run dev
```

## Database Management

```bash
cd backend

# Generate Prisma Client
npx prisma generate

# Apply development migrations
npx prisma migrate dev

# Inspect data
npx prisma studio

# Reset local database
npx prisma migrate reset

# Run seed script
npx prisma db seed
```

## Blockchain Commands

```bash
cd blockchain

# Compile contracts
npx hardhat compile

# Start local node
npx hardhat node

# Deploy locally
npx hardhat run scripts/deploy.js --network localhost

# Run contract tests
npx hardhat test
```

The `CertificateRegistry` contract supports:

- `issueCertificate(certId, certHash)`
- `revokeCertificate(certId)`
- `unrevokeCertificate(certId)`
- `verifyCertificate(certId)`

It emits issuance, revoke, and unrevoke events.

## API Overview

The backend uses the following top-level route groups:

| Prefix | Purpose |
|---|---|
| `/api/auth` | Login, refresh/logout, password reset, and password change |
| `/api/organisations` | Organisation registration, profile, and analytics |
| `/api/super-admin` | Organisation approvals and platform analytics |
| `/api/org-super-admin` | Organisation administrator enable/disable operations |
| `/api/certificates` | Issuance, listing, retry, revoke/unrevoke, and email resend |
| `/api/audit` | Organisation audit logs |
| `/api/verify` | Certificate verification by PDF or ID |
| `/api/students` | Student search and autocomplete |

### Authentication

Protected routes use access and refresh JWT mechanisms. The frontend stores authenticated state in context and sends credentialed requests through Axios. The server uses cookies and role-based middleware to restrict access.

### Certificate Statuses

| Status | Meaning |
|---|---|
| `PENDING` | Issuance or blockchain confirmation is in progress |
| `CONFIRMED` | Certificate metadata and blockchain record are confirmed |
| `FAILED` | Blockchain issuance or related processing failed |
| `REVOKED` | Certificate exists on-chain but has been revoked |

## Testing

### Backend tests

```bash
cd backend
npm test
```

The backend test suite includes unit and integration tests for authentication, database operations, organisation management, issuance, and revocation. Jest is configured in `jest.config.js`, with test setup and teardown files in the backend directory.

### Frontend checks

```bash
cd client
npm run lint
npm run build
```

### Smart-contract tests

```bash
cd blockchain
npx hardhat test
```

## Production Deployment

### Frontend

Build the Vite application:

```bash
cd client
npm run build
```

The resulting `client/dist` directory can be deployed to Vite-compatible static hosting. Configure the published frontend domain as `CLIENT_URL` in the backend and update the CORS whitelist accordingly.

### Backend

Deploy `backend/` to a Node.js hosting environment and provide all required environment variables. Run Prisma migrations and, for a fresh environment, seed only if intentionally required:

```bash
npx prisma generate
npx prisma migrate deploy
npx prisma db seed
```

Keep `NODE_ENV=production`, use production database and SMTP services, and store all secrets in the hosting provider's secret manager.

### Blockchain

For testnet or production deployment:

```bash
cd blockchain
npx hardhat run scripts/deploy.js --network <network-name>
```

Update `CONTRACT_ADDRESS` and `BLOCKCHAIN_RPC_URL` in the backend environment after deployment.

## Security Considerations

- Never reuse development private keys or committed credentials.
- Use strong, independent access and refresh-token secrets.
- Store refresh tokens and password reset records securely; the reset flow should use short-lived tokens.
- Restrict CORS origins to the deployed frontend domains.
- Configure cookies with `secure: true` in production and appropriate SameSite settings.
- Apply role and status checks to every organisation-sensitive endpoint.
- Validate PDF file type and size before hashing or storing documents.
- Keep blockchain private keys outside source control.
- Add rate limiting and security headers for production deployments.
- Use HTTPS for frontend, backend, email links, and QR-code verification URLs.
- Run database migrations using the production-safe `deploy` command rather than interactive development migrations.

## Known Routes

### Public routes

- `/` - Home page
- `/org-login` - Organisation login
- `/super-admin-login` - Platform super-admin login
- `/forgot-password` - Password recovery request
- `/reset-password` - Password reset form
- `/org-registration` - Organisation registration
- `/verify` - Public certificate verification

### Organisation routes

- `/org-super-admin/dashboard`
- `/org-super-admin/manage-admins`
- `/org-super-admin/org-profile`
- `/org-admin/dashboard`
- `/org/certificates/issue`
- `/org/certificates`
- `/org/audit`
- `/org/change-password`

### Super Admin routes

- `/super-admin/dashboard`
- `/super-admin/organisations/pending`
- `/super-admin/organisations`
- `/super-admin/organisations/rejected`
- `/super-admin/organisations/:id`
- `/super-admin/change-password`

## Troubleshooting

### Backend cannot connect to PostgreSQL

- Confirm PostgreSQL is running.
- Verify `DATABASE_URL` and `DATABASE_URL_TEST`.
- Run `npx prisma generate` after dependency or schema changes.

### Contract calls fail

- Confirm the Hardhat node is running and `BLOCKCHAIN_RPC_URL` is reachable.
- Re-run contract deployment after restarting a local Hardhat node.
- Update `CONTRACT_ADDRESS` in `backend/.env`.
- Ensure the configured private key belongs to an account with testnet or local funds.

### CORS or cookie login errors

- Confirm the frontend URL is allowed in `backend/config/corsOption.js`.
- Ensure Axios requests use credentials.
- Confirm frontend and backend domains use compatible cookie settings in production.

### PDF verification mismatch

- PDF bytes must match the exact stamped or issued document.
- An ordinary download, edit, conversion, annotation, or compression of the PDF may change its SHA-256 hash.

### Mail notifications are not delivered

- Verify SMTP host, port, username, password, and sender address.
- Check service logs and the `EmailStatus` records associated with certificate operations.

## License

Copyright (c) 2026 Seignou Christian Cyril
