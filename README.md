#  Customer Support Ticket System

A full-stack **real-time customer support ticket management platform** that enables users to create, track, and manage support requests with secure authentication, live updates, and automated notifications.

Built with **React.js, Node.js, Express.js, MySQL, Prisma ORM, and Socket.IO** to provide a scalable and efficient support workflow solution.

---

# Features

###  Authentication & Security
- User registration and login system
- JWT-based authentication
- Password encryption using bcrypt
- Protected routes for authenticated users

### Ticket Management
- Create support tickets with:
  - Title
  - Description
  - Priority level (Low / Medium / High)
- Track ticket status:
  - Open
  - In Progress
  - Closed
- Update and delete tickets
- User-specific ticket dashboard

###  Real-Time Updates
- Implemented **Socket.IO** for real-time ticket status updates
- Changes reflect instantly without page refresh

###  Email Notifications
- Automated email alerts using **Nodemailer**
- Users receive notifications when:
  - A ticket is created
  - A ticket is closed

###  Dashboard
- User-friendly dashboard
- Ticket statistics and management view
- Integrated programming joke API for dashboard interaction

---

#  Tech Stack

## Frontend
- React 18
- Vite
- Tailwind CSS
- React Router DOM
- Axios

## Backend
- Node.js
- Express.js
- REST API

## Database
- MySQL
- Prisma ORM

## Authentication & Security
- JWT
- bcryptjs

## Real-Time Communication
- Socket.IO

## Email Service
- Nodemailer
- Gmail SMTP

## Development Tools
- Git
- Postman
- Nodemon
- dotenv

---

#  Project Architecture

```
Customer Support Ticket System

Frontend (React + Vite)
        |
        |
REST API + Socket.IO
        |
        |
Backend (Node.js + Express)
        |
        |
Prisma ORM
        |
        |
MySQL Database
```

---

#  Project Structure

```
ticket-system/

├── backend/
│   ├── controllers/
│   ├── middleware/
│   ├── prisma/
│   ├── routes/
│   ├── socket/
│   ├── utils/
│   └── server.js
│
└── frontend/
    ├── src/
    │   ├── components/
    │   ├── context/
    │   ├── pages/
    │   ├── services/
    │   └── App.jsx
    └── main.jsx
```

---

#  Installation & Setup

## Prerequisites

Make sure you have installed:

- Node.js v18+
- MySQL
- Git


## 1. Clone Repository

```bash
git clone https://github.com/your-username/customer-support-ticket-system.git

cd customer-support-ticket-system
```

---

# Backend Setup

```bash
cd backend

npm install
```

Create `.env` file:

```env
PORT=5000

DATABASE_URL="mysql://username:password@localhost:3306/ticketdb"

JWT_SECRET=your_secret_key

FRONTEND_URL=http://localhost:5173

EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
```

Run Prisma migration:

```bash
npx prisma generate

npx prisma migrate dev --name init
```

Start backend:

```bash
npm run dev
```

Backend runs on:

```
http://localhost:5000
```

---

# Frontend Setup

Open another terminal:

```bash
cd frontend

npm install
```

Create `.env`:

```env
VITE_API_URL=http://localhost:5000/api

VITE_SOCKET_URL=http://localhost:5000
```

Start frontend:

```bash
npm run dev
```

Frontend runs on:

```
http://localhost:5173
```

---

#  API Endpoints

## Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register user |
| POST | `/api/auth/login` | User login |
| GET | `/api/auth/me` | Get user details |


## Tickets

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/tickets` | Create ticket |
| GET | `/api/tickets` | Get user tickets |
| GET | `/api/tickets/:id` | Get ticket details |
| PATCH | `/api/tickets/:id` | Update ticket |
| DELETE | `/api/tickets/:id` | Delete ticket |

---

#  Future Improvements

- Admin dashboard for support agents
- Role-based access control
- Ticket assignment system
- File attachments for tickets
- Advanced analytics dashboard
- Deployment with CI/CD pipeline

---

#  Author

**Your Name**

Full Stack Developer | React.js | Node.js | Backend Development

---

#  Support

If you find this project useful, consider giving it a on GitHub.
# customer-support-ticket-system
A full-stack real-time Customer Support Ticket Management System with secure authentication, ticket tracking, and automated notifications. Built using React.js, Node.js, Express.js, MySQL, Prisma ORM, Socket.IO, JWT, and Tailwind CSS.
