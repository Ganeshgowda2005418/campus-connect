# Campus Connect

### A Full-Stack Campus Networking Platform

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Stack](https://img.shields.io/badge/Stack-MERN-blue)

## Overview

Campus Connect is a full-stack web application designed to bring students, faculty and campus communities together through a centralized digital platform.

The project aims to simplify campus communication, event discovery, resource sharing and student collaboration using the MERN stack.

## Project Objectives

- Improve communication within the campus community.
- Provide a centralized platform for campus activities.
- Enable students to discover events and opportunities.
- Encourage collaboration and knowledge sharing.
- Implement secure, role-based access to campus resources.

## Development Roadmap

### Phase 1 — Project Initialization

- [x] Initialize React frontend with Vite
- [x] Configure Node.js and Express backend
- [x] Configure CORS middleware
- [x] Configure environment variables
- [x] Implement backend health-check endpoint
- [x] Configure Git and GitHub repository

### Phase 2 — Authentication and Authorization

- [ ] MongoDB database integration
- [ ] User registration and login
- [ ] JWT-based authentication
- [ ] Password hashing with bcrypt
- [ ] Role-based access control
- [ ] User profile management

### Phase 3 — Core Features

- [ ] Student dashboard
- [ ] Campus announcements
- [ ] Event creation and registration
- [ ] Community discussions
- [ ] Academic resource sharing
- [ ] Search and filtering
- [ ] Admin dashboard

### Phase 4 — Testing and Deployment

- [ ] API testing
- [ ] Frontend validation
- [ ] Responsive UI improvements
- [ ] Docker containerization
- [ ] GitHub Actions CI/CD
- [ ] Cloud deployment

## Tech Stack

| Category | Technologies |
|----------|-------------|
| Frontend | React, JavaScript, HTML5, CSS3 |
| Build Tool | Vite |
| Backend | Node.js, Express.js |
| Database (planned) | MongoDB, Mongoose |
| Authentication (planned) | JWT, bcrypt |
| Middleware | CORS, Express JSON |
| Environment Management | dotenv |
| Development Tools | Nodemon, ESLint |
| Version Control | Git, GitHub |

## Proposed System Architecture

```mermaid
flowchart TD
    A[Users] --> B[React Frontend]
    B --> C[REST API]
    C --> D[Node.js and Express]
    D --> E[Authentication Middleware]
    D --> F[Controllers]
    F --> G[Mongoose Models]
    G --> H[(MongoDB)]
```

## Project Structure

```text
campus-connect/
├── client/
│   └── client/
│       ├── public/
│       ├── src/
│       │   ├── assets/
│       │   ├── App.jsx
│       │   ├── App.css
│       │   ├── index.css
│       │   └── main.jsx
│       ├── index.html
│       ├── package.json
│       └── vite.config.js
│
├── server/
│   ├── app.js
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
│
├── .gitignore
└── Readme.md
```

## Getting Started

### Prerequisites

Install the following software:

- [Node.js 24 LTS](https://nodejs.org/)
- [Git](https://git-scm.com/)
- npm

### 1. Clone the Repository

```bash
git clone https://github.com/Ganeshgowda2005418/campus-connect.git

cd campus-connect
```

### 2. Backend Setup

```bash
cd server

npm ci
```

Optionally, create a `.env` file inside the server directory.

```env
PORT=5000
```

Start the development server.

```bash
npm run dev
```

The backend runs at:

http://localhost:5000

### 3. Frontend Setup

Open another terminal from the project root.

```bash
cd client/client

npm ci

npm run dev
```

Open the URL displayed by Vite, typically:

http://localhost:5173

## API Documentation

### Health Check

Verify that the backend server is running.

| Property | Value |
|----------|-------|
| Method | GET |
| Endpoint | `/api/health` |
| Authentication | None |
| Status Code | 200 OK |

**Request**

```bash
curl http://localhost:5000/api/health
```

**Response**

```json
{
  "success": true,
  "message": "CampusConnect Backend is Running 🚀"
}
```

## Available Scripts

### Frontend

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

### Backend

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the server with Nodemon |
| `npm start` | Start the server with Node.js |

## Security

- Environment variables are managed using dotenv.
- Sensitive configuration files are excluded from version control.
- JWT authentication and password hashing are planned.
- Database credentials should never be committed to GitHub.

## Future Enhancements

- Real-time messaging
- Push notifications
- Campus placement opportunities
- Lost and found portal
- Student club management
- Alumni networking
- Mobile application support

## Project Status

**Currently under development.**

The frontend scaffold, Express server and health-check API are implemented. Database integration, authentication and campus-specific features are planned for upcoming development phases.

## Author

**Ganesha B T**

[![GitHub](https://img.shields.io/badge/GitHub-Ganeshgowda2005418-181717?style=for-the-badge&logo=github)](https://github.com/Ganeshgowda2005418)

---

If you find this project interesting, consider giving it a star.
