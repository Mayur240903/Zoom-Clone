# LinkRoom — Instant video collaboration tool

A full-stack video conferencing web application that enables real-time video calls, chat functionality, and meeting management. Built with modern web technologies to provide a seamless communication experience.

## Features

- **Real-time Video Calling**: High-quality video conferences using WebRTC
- **Live Chat**: Instant messaging during video calls
- **User Authentication**: Secure login and registration system
- **Meeting History**: Track and view past meetings
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Room-based Meetings**: Create and join meeting rooms with unique codes
- **Socket.IO Integration**: Real-time communication between participants

## Tech Stack

### Frontend
- **React 18.2.0** - Modern UI framework
- **Material-UI (MUI)** - Beautiful React components
- **React Router DOM** - Client-side routing
- **Socket.IO Client** - Real-time client communication
- **Axios** - HTTP client for API requests

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **Socket.IO** - Real-time server communication
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **bcrypt** - Password hashing
- **CORS** - Cross-origin resource sharing

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB database
- Git

## Getting Started

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Zoom
   ```

2. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install frontend dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

### Environment Setup

1. **Configure MongoDB connection**
   - Update the MongoDB connection string in `backend/src/app.js`
   - Replace the existing connection string with your MongoDB credentials

2. **Environment variables (optional)**
   - Create a `.env` file in the backend directory
   - Add your environment variables as needed

### Running the Application

1. **Start the backend server**
   ```bash
   cd backend
   npm run dev
   ```
   The backend will run on `http://localhost:8000`

2. **Start the frontend application**
   ```bash
   cd frontend
   npm start
   ```
   The frontend will run on `http://localhost:3000`

## Project Structure

```
Zoom/
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   │   ├── socketManager.js    # Socket.IO event handlers
│   │   │   └── user.controller.js  # User authentication logic
│   │   ├── models/
│   │   │   ├── user.model.js       # User schema
│   │   │   └── meeting.model.js    # Meeting schema
│   │   ├── routes/
│   │   │   └── users.routes.js     # API routes
│   │   └── app.js                  # Main server file
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── contexts/
│   │   │   └── AuthContext.js      # Authentication context
│   │   ├── pages/
│   │   │   ├── landing.jsx         # Landing page
│   │   │   ├── authentication.jsx  # Login/Register
│   │   │   ├── VideoMeet.jsx       # Video meeting component
│   │   │   ├── home.jsx            # Home dashboard
│   │   │   └── history.jsx         # Meeting history
│   │   ├── utils/
│   │   └── App.js                  # Main app component
│   └── package.json
└── README.md
```

## Available Scripts

### Backend
- `npm start` - Start production server
- `npm run dev` - Start development server with nodemon
- `npm run prod` - Start server with PM2

### Frontend
- `npm start` - Start development server
- `npm run build` - Build for production
- `npm test` - Run tests
- `npm run eject` - Eject from Create React App

## API Endpoints

### User Authentication
- `POST /api/v1/users/register` - Register new user
- `POST /api/v1/users/login` - User login
- `GET /api/v1/users/history` - Get meeting history

### Socket Events
- `join-call` - Join a meeting room
- `signal` - WebRTC signaling
- `chat-message` - Send chat messages
- `user-joined` - Notify when user joins

