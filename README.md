# FreelanceHive

FreelanceHive is a full-stack freelance marketplace (Fiverr-style gig platform) with a React web app, a React Native mobile app and a Node.js, Express and MongoDB backend, including AI-assisted gig content and image generation.

## Overview

FreelanceHive connects buyers and sellers of freelance services. It supports gig creation, order processing, wallet and Stripe payments, authentication, real-time chat and meetings, buyer requests with seller proposals, idea pitching with shareholder agreements, verification workflows, dashboards and analytics. Three roles are supported: Admin, Seller and Buyer.

The platform has three parts: a React web frontend, an Expo React Native mobile app, and an Express API with Socket.IO for real-time messaging.

## Features

- Gig management: sellers create, update, pause and delete gigs; buyers browse and search; admins review gigs; similar-gig suggestions.
- Order management: orders with status transitions, custom offers, and role-specific order views for buyer, seller and admin.
- Payments: wallet summary, transactions and Stripe payment intents; admin transaction views and statistics.
- User management: signup, login (JWT), profile view/update/delete, Google OAuth credentials for password reset email, and document verification with admin approval.
- Chat and meetings: real-time text and audio messages over Socket.IO, file sharing in chat, message search, and meeting creation.
- Buyer requests: buyers post requests, sellers browse and submit proposals, buyers accept or reject.
- Idea pitching and equity collaboration: buyers pitch ideas, shareholder requests, and generated PDF seller and shareholder agreements with signature capture.
- Dashboards: role-specific dashboards for Admin, Seller and Buyer with charts.
- AI tools in the gig forms: text generation (GPT-2) and image generation (Stable Diffusion XL Base 1.0) served by a separate notebook-hosted service (`Model.ipynb`) that the app calls over HTTP.
- Text utilities for matching and recommendations using `natural` and `compromise`.

## Tech stack

- Backend: Node.js, Express, MongoDB (native driver), Socket.IO, JSON Web Tokens, bcrypt, multer, Stripe, Nodemailer, pdfkit, natural, compromise
- Web frontend: React 18 (Create React App), React Router, Ant Design, Material UI, Bootstrap, Tailwind CSS, Chart.js, Recharts, framer-motion, Stripe.js, Google OAuth
- Mobile app: React Native 0.79 with Expo, React Navigation, socket.io-client, react-native-webrtc
- AI: GPT-2 and Stable Diffusion XL Base 1.0 (Hugging Face), run from `Model.ipynb`

## Project structure

```
Backend/              Express API
  Controllers/        Request handlers per domain
  Models/             MongoDB data access models
  Routes/             Express route definitions
  Utils/              Agreement PDF generators and NLP helpers
  config/             Database connection
  uploads/            Uploaded files and generated agreements
  server.js           App entry point (HTTP, Socket.IO, route mounting)
MobileApp/            Expo React Native app
  src/                Screens grouped by module (gigs, orders, chat, ideas, buyer requests, users)
WebFrontend/frontend/ React web app (Components, CSS)
Assets/               Screenshots
Model.ipynb           Notebook for the GPT-2 and Stable Diffusion service
```

## Prerequisites

- Node.js and npm
- A MongoDB server (the backend connects to `mongodb://localhost:27017`, database `freelancing_platform`)
- Expo tooling and an emulator or the Expo Go app for the mobile app
- A Stripe account for payments
- A Google OAuth client and refresh token if you want password reset emails
- Optional: a Python environment (for example Google Colab) to run `Model.ipynb` for the AI features

## Setup & installation

```bash
git clone https://github.com/mudassirabbas444/FreelanceHive.git
cd FreelanceHive

cd Backend && npm install && cd ..
cd WebFrontend/frontend && npm install && cd ../..
cd MobileApp && npm install && cd ..
```

Environment variables read by the backend:

| Variable | Purpose |
| --- | --- |
| `PORT` | Port the API listens on (defaults to 4000). |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID used to send emails through Nodemailer. |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret for the same flow. |
| `GOOGLE_REFRESH_TOKEN` | Google OAuth refresh token for the same flow. |
| `GOOGLE_EMAIL` | Sender email address for outgoing mail. |

Configuration currently set in source rather than environment variables, which you must adjust for your own setup:

- MongoDB connection string: `Backend/config/database.js` and `Backend/Models/db.js`
- Stripe secret key: `Backend/Controllers/WalletController.js` and `Backend/Routes/paymentRoutes.js`
- Stripe publishable key: `WebFrontend/frontend/src/Components/Payment/Wallet.js`, `TransactionHistory.js` and `GigModule/ViewGigDetails.js`
- API base URL: the web app calls `http://localhost:4000`; the mobile app uses a LAN address that must be changed to your machine's IP
- AI service URL: the gig forms in `WebFrontend/frontend/src/Components/GigModule/CreateGig.js` and `UpdateGig.js` call a tunnel URL for the notebook service, which must point to your own running instance
- CORS origin for Socket.IO and uploads: `http://localhost:3000` in `Backend/server.js`

On first start the backend seeds default Admin, Seller and Buyer accounts if they do not exist. Change or remove these before any real deployment.

## Running locally

Backend (port 4000):

```bash
cd Backend
npm start
```

Web frontend (port 3000):

```bash
cd WebFrontend/frontend
npm start
```

Mobile app (Expo):

```bash
cd MobileApp
npm start
npm run android
npm run ios
```

Other web scripts: `npm run build` (production build into `build/`) and `npm test`.

## API overview

All routes are mounted under `/api` on the backend.

| Group | Example endpoints |
| --- | --- |
| Users and auth | `POST /users`, `POST /users/login`, `GET /profile/view/:id`, `PUT /profile/update/:id`, `DELETE /profile/delete/:id` |
| Gigs | `POST /gigs`, `GET /gigs`, `GET /gigs/seller`, `GET /gigs/:gigId`, `PUT /gigs/update/:gigId` |
| Orders | `POST /orders/create`, `GET /orders`, `GET /orders/:id`, `GET /orders/user/:userId/:role`, `POST /orders/:id/status` |
| Buyer requests | `POST /create-buyer-request`, `GET /buyer-requests`, `GET /buyerRequest/:requestId`, `PUT /buyerRequest/close/:requestId` |
| Proposals | `POST /proposals`, `GET /proposals/:requestId`, `PUT /proposals/status/:proposalId` |
| Ideas | `POST /create-idea`, `GET /ideas`, `GET /idea/:ideaId`, `PUT /idea/close/:ideaId` |
| Shareholder requests | `POST /shareholder-request`, `POST /shareholder-request/upload-pdf`, `GET /shareholder-request/buyer/:buyerId` |
| Chat | `POST /chat`, `POST /chat/file`, `POST /chat/audio`, `GET /chat/:userId1/:userId2` |
| Meetings | `POST /meetings/create`, `GET /meetings/all`, `DELETE /meetings/:meetingId` |
| Wallet | `GET /wallet/summary/:userId`, `GET /wallet/transactions/:userId`, `POST /wallet/process-order` |
| Transactions | `GET /transaction/user/:userId`, `POST /transaction`, `PUT /transaction/:transactionId/status` |
| Payments | `POST /payment/create-payment-intent` |
| Verification | `POST /verification/submit`, `GET /verification/status/:userId`, `GET /verification/all`, `PATCH /verification/:verificationId/update-status` |
| Dashboards | `GET /admin/dashboard/:userId`, `GET /seller/dashboard/:userId`, `GET /buyer/dashboard/:userId` |

Real-time events over Socket.IO: `join_chat`, `send_message`, `receive_message`, `send_audio`, `receive_audio`.

## Screenshots

![Screenshot 1](Assets/image1.png)
![Screenshot 2](Assets/image2.png)
![Screenshot 3](Assets/image3.png)
![Screenshot 4](Assets/image4.png)
![Screenshot 5](Assets/image5.png)
![Screenshot 6](Assets/image6.png)
![Screenshot 7](Assets/image7.png)

## License

No license file is included in this repository.
