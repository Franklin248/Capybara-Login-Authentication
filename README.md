# 🦫 Capybara Login Authentication

A full-stack authentication system built with **Next.js** and **NestJS**, featuring a custom backend API, MySQL database integration, JWT-based authentication, and role-based access control.

Capybara Login Authentication combines a modern user interface with a secure backend architecture. It also includes a personalized dashboard, account management, an admin panel, and an interactive Capybara Arcade.

## ✨ Features

### 🔐 Authentication
- User registration and login
- JWT-based authentication
- Password validation
- Protected routes
- User profile retrieval
- Secure logout functionality

### 👤 User Dashboard
- Personalized user dashboard
- Display of account information
- Update account details
- Delete user account
- Access to Capybara Arcade

### 🛡️ Admin Panel
- Role-based access control
- Admin-only dashboard features
- View registered user accounts
- Edit user information
- Delete user accounts
- Administrative account management

### 🕹️ Capybara Arcade
An interactive gaming section integrated into the dashboard.

- **Capybara Snake** — A capybara-themed take on the classic Snake game
- **Flappy-Bara** — A capybara-inspired flying game
- Leaderboards for tracking player scores

### 🎨 User Interface
- Modern and responsive design
- Reusable UI components
- Dashboard navigation
- Interactive elements and animations

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Next.js | Frontend framework |
| React | User interface |
| TypeScript | Frontend development |
| Tailwind CSS | Styling |
| shadcn/ui | UI components |
| NestJS | Backend framework |
| MySQL | Database |
| TypeORM | Database management |
| JWT | Authentication |
| REST API | Frontend-backend communication |

## 🏗️ Project Architecture

The application is divided into two main parts:

```text
Capybara-Login-Authentication/
│
├── frontend/
│   └── Next.js Application
│
└── backend/
    └── NestJS API
```

**Frontend:** Handles the user interface, authentication forms, dashboard, admin panel, and arcade games.

**Backend:** Handles authentication, user management, authorization, database operations, and API endpoints.

## 🌐 Live Deployment

| Component | Platform | Link |
|---|---|---|
| Frontend | Vercel | https://log-in-authentication.vercel.app/ |
| Backend API | Render | https://capybara-login-authentication.onrender.com/ |

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- Git
- MySQL database

### 1. Clone the Repository

```bash
git clone https://github.com/Franklin248/Capybara-Login-Authentication.git
cd Capybara-Login-Authentication
```

### 2. Set Up the Backend

```bash
cd backend
npm install
```

Configure the backend environment variables for your MySQL database connection, JWT secret, and application settings.

Start the backend development server:

```bash
npm run start:dev
```

### 3. Set Up the Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Configure the frontend environment variables to point to your backend API.

Start the frontend development server:

```bash
npm run dev
```

### 4. Open the Application

Visit:

```text
http://localhost:3000
```

Make sure both the frontend and backend servers are running.

## 🔑 Authentication Overview

The application uses JSON Web Tokens (JWT) to authenticate users.

- Users receive an authentication token after successful login.
- Protected endpoints require valid authentication.
- User roles determine access to administrative functionality.
- The backend validates requests before performing protected operations.

## 🗄️ Database

The backend uses MySQL with TypeORM for database management.

The user model includes:

- ID
- Full name
- Username
- Email
- Password
- Role
- Account creation date

User roles include:

- `admin`
- `user`

## 👨‍💻 Developer

**Franklin R. Saludes**

Developed as a full-stack authentication project using Next.js, NestJS, and MySQL.

---

*Secure your account. Explore your dashboard. Enter the Capybara Arcade.* 🦫
