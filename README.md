# Crowdfunding Server API

REST API backend for the Crowdfunding platform, built with Node.js, Express, MongoDB, JWT authentication, and Stripe payments.

**Live API:** [https://crowdfunding-server-assingment.onrender.com](https://crowdfunding-server-assingment.onrender.com) *(Render free tier — may take ~30–60s to wake on cold start)*

![Node.js](https://img.shields.io/badge/Node.js-ESM-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.19-000000?style=flat-square&logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-6.8-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-Payments-635BFF?style=flat-square&logo=stripe&logoColor=white)

## Key Route Modules

- `routes/auth.js` — Authentication & JWT issuance
- `routes/campaigns.js` — Campaign CRUD & listings
- `routes/contributions.js` — Backer contribution records
- `routes/payments.js` — Stripe payment intent integration
- `routes/withdrawals.js` — Campaign withdrawal handling
- `routes/users.js` — User profile management
- `routes/notifications.js` — Activity notifications
- `routes/reports.js` & `routes/stats.js` — Reporting and aggregate statistics

## Tech Stack

- Node.js (ES Modules), Express 4.19
- MongoDB Node.js driver 6.8
- JSON Web Tokens (`jsonwebtoken`), CORS, `dotenv`
- Stripe SDK 16.8

## Project Structure

```text
crowdfunding-server_assingment/
├── index.js          # Express server entry point
├── db.js             # MongoDB connection helper
├── middleware/       # Auth middleware
├── routes/           # REST API route modules
├── .env.example      # Required environment variables template
└── package.json
```

## Local Setup

```bash
git clone https://github.com/Safin313-REBORN/crowdfunding-server_assingment.git
cd crowdfunding-server_assingment
cp .env.example .env   # fill in your MongoDB, JWT, and Stripe test keys
npm install
npm run dev
```
