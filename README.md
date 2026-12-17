



A scalable, real-time ride-hailing platform connecting passengers with drivers—featuring live GPS tracking, dynamic fare estimation, automated driver matching, and secure in-app payments.



------------------------------------------------------------------------

FEATURES

------------------------------------------------------------------------

* Passenger App: OTP/Email authentication, interactive map booking, vehicle selection (Bike, Auto, Sedan, SUV), live driver tracking, fare estimation, and digital receipts.

* Driver App: Onboarding & document verification, online/offline availability toggle, turn-by-turn navigation, and an earnings dashboard.

* Admin Panel: User & driver management, base fare and surge pricing configuration, and real-time analytics.

* Real-Time Updates: Low-latency location streaming and ride status updates via WebSockets.



------------------------------------------------------------------------

TECH STACK

------------------------------------------------------------------------

* Frontend: React.js / React Native

* Backend: Node.js, Express.js

* Real-Time: Socket.io

* Database: PostgreSQL (PostGIS)

* Caching & Geo-Lookup: Redis

* Maps: Google Maps API / Mapbox

* Payments: Razorpay / Stripe



------------------------------------------------------------------------

PROJECT STRUCTURE

------------------------------------------------------------------------

ride-booking-system/

  client/                 - Frontend (Web/Mobile)

    src/

      components/         - Reusable UI components

      pages/              - Booking, Tracking, Profile pages

      services/           - API & Socket clients

    package.json

  server/                 - Backend API & WebSocket server

    src/

      controllers/        - Route handlers

      models/             - Database schemas

      routes/             - REST API endpoints

      sockets/            - Real-time location & matching logic

    .env.example

    package.json

  docs/                   - Project documentation

  README.md



------------------------------------------------------------------------

GETTING STARTED

------------------------------------------------------------------------

Prerequisites:

* Node.js (v18 or higher)

* PostgreSQL & Redis

* A Google Maps or Mapbox API Key




This project is licensed under the MIT License. See the LICENSE file for details.
