# BugTracker - Full Stack Application

A comprehensive issue tracking system built with Spring Boot (backend) and React (frontend).

## Project Structure

```
bugtracker/
├── bugtracker/          # Spring Boot Backend (Java)
│   ├── src/
│   ├── pom.xml
│   └── target/bugtracker-0.0.1-SNAPSHOT.jar
│
└── bugtracker-ui/       # React Frontend (Vite)
    ├── src/
    ├── package.json
    └── vite.config.js
```

## Quick Start

### Backend (Spring Boot)
```bash
cd bugtracker
mvn clean package -DskipTests
java -jar target/bugtracker-0.0.1-SNAPSHOT.jar
```

Backend runs on: `http://localhost:8080`

### Frontend (React)
```bash
cd bugtracker-ui
npm install
npm run dev
```

Frontend runs on: `http://localhost:5173`

## Deployment

### Backend Deployment (Render)
- Environment: Java
- Build Command: `mvn clean package -DskipTests`
- Start Command: `java -jar target/bugtracker-0.0.1-SNAPSHOT.jar`
- Environment Variables: `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`

### Frontend Deployment (Vercel/Netlify)
- Build Command: `npm run build`
- Output Directory: `dist`

## Features
- User Authentication (JWT)
- Project Management
- Issue Tracking
- Real-time Comments
- Role-based Access Control
- Kanban Board View

## Tech Stack
- **Backend:** Spring Boot 3.5, PostgreSQL, JWT, Swagger
- **Frontend:** React 18, Vite, Tailwind CSS, Axios
