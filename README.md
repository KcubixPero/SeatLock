# SeatLock --- Project Overview & Technology Stack

## 1. Project Overview

SeatLock is a concurrency-safe seat reservation and booking system.

The primary objective is to build a reservation system that can handle
hundreds or thousands of simultaneous booking attempts without allowing
two users to book the same seat.

The first implementation will follow a railway-ticket booking model,
similar to IRCTC. **The only difference is that it won't crash like IRCTC when like 10 people click Book :)**

Challenge :
1) Ensuring data consistency 
2) Preventing double bookings.

bacially ACID properties...

## 2. Technology Stack

  Component              Technology
  ---------------------- -----------------------------
  Runtime                Node.js
  Backend Framework      Express.js
  Programming Language   JavaScript (ES Modules)
  Database               PostgreSQL
  ORM                    Prisma
  Authentication         JWT
  Password Hashing       bcrypt
  Frontend               React + Vite (later)
  API Testing            Postman
  Containerisation       Docker (optional initially)

## 3. Backend Architecture

Following a modular monolithic architecture

We will organise the backend into separate modules:

-   Controllers
-   Routes
-   Middleware
-   Database configuration
-   Prisma schema
-   Utilities
-   Services (where required)

I'll also use a centralised error-handling mechanism and consistent API response
structures.

## 4. Core Features

### Authentication

-   User registration and login.
-   JWT-based authentication.
-   Secure password hashing.
-   Protected routes.

### Event Management

-   Create and manage events.
-   Store event details, dates, venues and seat configurations.
-   Retrieve available events.

### Seat Management

-   Display seat layouts.
-   Retrieve seat availability.
-   Distinguish between available, temporarily held and booked seats.

### Seat Reservation

-   Allow users to temporarily hold a seat.
-   Implement a configurable hold duration (initially 5 minutes).
-   Prevent multiple users from holding or booking the same seat
    simultaneously.
-   Automatically release expired holds.

### Booking Management

-   Create bookings.
-   Track booking status.
-   Allow users to view their bookings.
-   Maintain booking history.

### Payment Integration

-   Integrate Razorpay in test mode.
-   Create payment orders.
-   Verify payment signatures.
-   Handle payment success and failure.
-   Confirm bookings only after trusted payment verification.
-   Handle duplicate payment notifications safely through idempotency.

## 5. Testing Requirements

I will use Postman for manual API testing.

Eventually, implement concurrency testing to simulate 100--1,000
simultaneous users attempting to reserve the same seat.

Expected result:

-   Only one user successfully reserves the seat.
-   No duplicate confirmed bookings.
-   Database consistency is maintained.
-   Failed and expired reservations release seats correctly.

## 6. Development Roadmap

1.  Project initialisation and backend setup.
2.  PostgreSQL and Prisma configuration.
3.  Database schema design and migrations.
4.  Authentication and user management.
5.  Event and seat management.
6.  Temporary seat-hold implementation.
7.  Concurrency-safe reservation logic.
8.  Booking management.
9.  Razorpay payment integration.
10. Expired-hold handling.
11. Concurrent request testing.
12. React frontend and deployment.

