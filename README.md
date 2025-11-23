# 🎉 Event Reminder Application

A modern, full-stack web application for creating, managing, and receiving real-time push notifications for events. Built with React, Node.js, MongoDB, and Web Push API.

[![Live Demo](https://img.shields.io/badge/demo-live-success)](https://event-reminder-frontend.vercel.app/)
[![Backend](https://img.shields.io/badge/backend-render-blue)](https://github.com/Satyamjha12/Event-Reminder-Backend)
[![Frontend](https://img.shields.io/badge/frontend-vercel-black)](https://github.com/Satyamjha12/Event-Reminder-Frontend)

## 🌐 Live Demo

- **Live Application**: [https://event-reminder-frontend.vercel.app/](https://event-reminder-frontend.vercel.app/)
- **Frontend Repository**: [https://github.com/Satyamjha12/Event-Reminder-Frontend](https://github.com/Satyamjha12/Event-Reminder-Frontend)
- **Backend Repository**: [https://github.com/Satyamjha12/Event-Reminder-Backend](https://github.com/Satyamjha12/Event-Reminder-Backend)

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [How We Built It](#-how-we-built-it)
- [Push Notifications](#-push-notifications)
- [Deployment](#-deployment)
- [API Documentation](#-api-documentation)
- [Screenshots](#-screenshots)

## ✨ Features

- 🔐 **User Authentication**: Secure JWT-based authentication with signup/login
- 📅 **Event Management**: Create, view, and manage events with dates and times
- 🔔 **Push Notifications**: Receive browser notifications 30 minutes before events
- 📊 **Dashboard**: View event statistics and upcoming events at a glance
- 🎨 **Modern UI**: Beautiful, responsive design with Framer Motion animations
- 🌤️ **Weather Widget**: Real-time weather information integration
- ⏰ **Time Widget**: Live clock display
- 📱 **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- 🖼️ **Image Upload**: Add custom images to events (base64 encoding)
- 🔄 **Real-time Updates**: Automatic event status tracking (upcoming/completed)

## 🛠️ Tech Stack

### Frontend
- **Framework**: React 19 with TypeScript
- **Build Tool**: Vite 7
- **Routing**: React Router DOM v7
- **Styling**: Tailwind CSS v4
- **Animations**: Framer Motion v12
- **HTTP Client**: Axios
- **State Management**: React Context API
- **Service Worker**: Web Push API for notifications

### Backend
- **Runtime**: Node.js with Express.js
- **Language**: TypeScript
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Push Notifications**: web-push (VAPID protocol)
- **CORS**: Enabled for cross-origin requests
- **Environment**: dotenv for configuration

### Database
- **Primary Database**: MongoDB Atlas (Cloud)
- **ODM**: Mongoose
- **Collections**: Users, Events, Push Subscriptions

### DevOps & Deployment
- **Frontend Hosting**: Vercel
- **Backend Hosting**: Render
- **Database Hosting**: MongoDB Atlas
- **Containerization**: Docker & Docker Compose (for local development)
- **Version Control**: Git & GitHub

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Client Layer                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   React UI   │  │Service Worker│  │ Push Manager │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTPS/REST API
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      Application Layer                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Auth Service │  │Event Service │  │ Notification │      │
│  │              │  │              │  │   Service    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                               │
│  ┌──────────────────────────────────────────────────┐       │
│  │         Notification Scheduler (5 min)           │       │
│  └──────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ Mongoose ODM
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                        Data Layer                            │
│                      MongoDB Atlas                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │    Users     │  │    Events    │  │Subscriptions │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

## 📁 Project Structure

```
event-reminder/
├── backend/                      # Backend application
│   ├── src/
│   │   ├── config/              # Configuration files
│   │   │   └── database.ts      # MongoDB connection
│   │   ├── controllers/         # Route controllers
│   │   │   ├── authController.ts
│   │   │   ├── eventController.ts
│   │   │   └── notificationController.ts
│   │   ├── middleware/          # Express middleware
│   │   │   └── auth.ts          # JWT authentication
│   │   ├── models/              # Mongoose models
│   │   │   ├── User.ts
│   │   │   └── Event.ts
│   │   ├── routes/              # API routes
│   │   │   ├── authRoutes.ts
│   │   │   ├── eventRoutes.ts
│   │   │   └── notificationRoutes.ts
│   │   ├── services/            # Business logic
│   │   │   └── notificationScheduler.ts
│   │   ├── utils/               # Utility functions
│   │   │   └── vapidKeys.ts
│   │   └── index.ts             # Entry point
│   ├── .env.example
│   ├── package.json
│   ├── tsconfig.json
│   └── Dockerfile
│
├── frontend/                     # Frontend application
│   ├── public/
│   │   ├── sw.js                # Service Worker
│   │   └── vite.svg
│   ├── src/
│   │   ├── components/          # React components
│   │   │   ├── CreateEventModal.tsx
│   │   │   ├── EventCard.tsx
│   │   │   ├── TimeWidget.tsx
│   │   │   └── WeatherWidget.tsx
│   │   ├── contexts/            # React contexts
│   │   │   └── AuthContext.tsx
│   │   ├── lib/                 # Libraries & utilities
│   │   │   └── axios.ts         # Axios configuration
│   │   ├── pages/               # Page components
│   │   │   ├── Home.tsx
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Login.tsx
│   │   │   └── Signup.tsx
│   │   ├── utils/               # Utility functions
│   │   │   └── serviceWorker.ts
│   │   ├── App.tsx              # Root component
│   │   └── main.tsx             # Entry point
│   ├── .env.example
│   ├── package.json
│   ├── tailwind.config.js
│   ├── vite.config.ts
│   └── Dockerfile
│
├── docker-compose.yml            # Docker orchestration
└── README.md                     # This file
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- MongoDB (local or MongoDB Atlas account)
- npm or yarn
- Git

### Local Development Setup

#### 1. Clone the Repositories

```bash
# Clone backend
git clone https://github.com/Satyamjha12/Event-Reminder-Backend.git
cd Event-Reminder-Backend

# Clone frontend (in a separate directory)
git clone https://github.com/Satyamjha12/Event-Reminder-Frontend.git
cd Event-Reminder-Frontend
```

#### 2. Backend Setup

```bash
cd Event-Reminder-Backend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Generate VAPID keys for push notifications
npm run generate-vapid

# Update .env with your configuration
# Add MongoDB URI, JWT secret, and VAPID keys

# Run development server
npm run dev
```

**Backend .env Configuration:**
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/event-reminder
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRES_IN=7d
VAPID_PUBLIC_KEY=your-generated-public-key
VAPID_PRIVATE_KEY=your-generated-private-key
VAPID_SUBJECT=mailto:your-email@example.com
FRONTEND_URL=http://localhost:5173
```

#### 3. Frontend Setup

```bash
cd Event-Reminder-Frontend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Update .env with your configuration

# Run development server
npm run dev
```

**Frontend .env Configuration:**
```env
VITE_API_URL=http://localhost:5000
VITE_VAPID_PUBLIC_KEY=your-vapid-public-key
VITE_WEATHER_API_KEY=your-openweather-api-key
```

#### 4. Access the Application

- Frontend: http://localhost:5173
- Backend API: http://localhost:5000

### Docker Setup (Alternative)

```bash
# Build and start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## 🔨 How We Built It

### Phase 1: Backend Development

1. **Project Setup**
   - Initialized Node.js project with TypeScript
   - Configured Express.js server
   - Set up MongoDB connection with Mongoose

2. **Authentication System**
   - Implemented JWT-based authentication
   - Created User model with password hashing (bcryptjs)
   - Built signup/login endpoints with validation

3. **Event Management**
   - Designed Event model with status tracking
   - Created CRUD operations for events
   - Implemented user-specific event filtering

4. **Push Notification System**
   - Generated VAPID keys for Web Push
   - Implemented subscription management
   - Built notification scheduler (runs every 5 minutes)
   - Created notification service with web-push library
   - Added automatic cleanup of invalid subscriptions

5. **API Development**
   - Structured RESTful API endpoints
   - Added authentication middleware
   - Implemented error handling
   - Configured CORS for frontend communication

### Phase 2: Frontend Development

1. **Project Setup**
   - Initialized React project with Vite
   - Configured TypeScript and Tailwind CSS
   - Set up React Router for navigation

2. **UI/UX Design**
   - Created responsive layouts with Tailwind CSS
   - Implemented Framer Motion animations
   - Designed glassmorphism effects
   - Built reusable component library

3. **Authentication Flow**
   - Created AuthContext for state management
   - Built Login and Signup pages
   - Implemented protected routes
   - Added JWT token management

4. **Event Features**
   - Built Dashboard with event statistics
   - Created EventCard component with animations
   - Implemented CreateEventModal with form validation
   - Added image upload with base64 encoding

5. **Push Notifications**
   - Registered Service Worker
   - Implemented push subscription flow
   - Added notification permission handling
   - Created notification click handlers

6. **Additional Features**
   - Integrated Weather API widget
   - Built real-time clock widget
   - Added responsive navigation
   - Implemented loading states and error handling

### Phase 3: Database Design

**MongoDB Collections:**

1. **Users Collection**
```javascript
{
  _id: ObjectId,
  email: String (unique, indexed),
  password: String (hashed),
  pushSubscriptions: [{
    endpoint: String,
    keys: {
      p256dh: String,
      auth: String
    }
  }],
  createdAt: Date,
  updatedAt: Date
}
```

2. **Events Collection**
```javascript
{
  _id: ObjectId,
  title: String,
  date: Date (indexed),
  time: String,
  imageUrl: String (base64),
  status: String (enum: 'upcoming', 'completed'),
  notificationSent: Boolean,
  createdBy: ObjectId (ref: User),
  createdAt: Date,
  updatedAt: Date
}
```

**Design Decisions:**
- Embedded push subscriptions in User model for atomic updates
- Indexed date field for efficient notification queries
- Used base64 for images to avoid file storage complexity
- Added notificationSent flag to prevent duplicate notifications

## 🔔 Push Notifications

### How It Works

1. **User Subscription**
   - User grants notification permission
   - Service Worker registers with browser's push service
   - Subscription details sent to backend
   - Stored in user's pushSubscriptions array

2. **Notification Scheduler**
   - Runs every 5 minutes on the backend
   - Queries events starting in 25-35 minutes
   - Filters events not yet notified
   - Sends push notifications to all user subscriptions
   - Marks events as notified

3. **Notification Delivery**
   - Backend sends notification via Web Push API
   - Browser's push service delivers to client
   - Service Worker displays notification
   - Click opens Dashboard page

### Implementation Details

**Service Worker (sw.js):**
```javascript
self.addEventListener('push', (event) => {
  const data = event.data.json();
  self.registration.showNotification(data.title, {
    body: data.body,
    icon: data.icon,
    badge: data.badge,
    data: { url: data.url }
  });
});

self.addEventListener('notificationclick', (event) => {
  event.notification.close();
  event.waitUntil(
    clients.openWindow(event.notification.data.url)
  );
});
```

**Backend Scheduler:**
```typescript
// Runs every 5 minutes
setInterval(async () => {
  const now = new Date();
  const notificationWindow = {
    start: new Date(now.getTime() + 25 * 60000),
    end: new Date(now.getTime() + 35 * 60000)
  };
  
  const events = await Event.find({
    date: { $gte: notificationWindow.start, $lte: notificationWindow.end },
    notificationSent: false
  }).populate('createdBy');
  
  // Send notifications...
}, 5 * 60 * 1000);
```

## 🚢 Deployment

### Backend Deployment (Render)

1. **Platform**: Render.com
2. **Configuration**:
   - Build Command: `npm install && npm run build`
   - Start Command: `npm start`
   - Environment: Node.js

3. **Environment Variables**:
   ```
   PORT=5000
   MONGODB_URI=mongodb+srv://...
   JWT_SECRET=production-secret
   VAPID_PUBLIC_KEY=...
   VAPID_PRIVATE_KEY=...
   VAPID_SUBJECT=mailto:...
   FRONTEND_URL=https://event-reminder-frontend.vercel.app
   ```

4. **Database**: MongoDB Atlas
   - Created cluster on MongoDB Atlas
   - Configured network access (0.0.0.0/0 for Render)
   - Created database user with read/write permissions

### Frontend Deployment (Vercel)

1. **Platform**: Vercel
2. **Configuration**:
   - Framework Preset: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`

3. **Environment Variables**:
   ```
   VITE_API_URL=https://your-backend.onrender.com
   VITE_VAPID_PUBLIC_KEY=...
   VITE_WEATHER_API_KEY=...
   ```

4. **Deployment Process**:
   - Connected GitHub repository
   - Automatic deployments on push to main
   - Preview deployments for pull requests

### Deployment Challenges & Solutions

**Challenge 1**: TypeScript compilation errors on Vercel
- **Solution**: Fixed type imports and Framer Motion variants typing

**Challenge 2**: CORS issues between frontend and backend
- **Solution**: Configured CORS middleware with production frontend URL

**Challenge 3**: Service Worker not registering on HTTPS
- **Solution**: Ensured both frontend and backend use HTTPS in production

**Challenge 4**: MongoDB connection timeout
- **Solution**: Whitelisted Render IP ranges in MongoDB Atlas

## 📚 API Documentation

### Authentication Endpoints

#### POST /api/auth/signup
Register a new user.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response:**
```json
{
  "token": "jwt-token",
  "user": {
    "id": "user-id",
    "email": "user@example.com"
  }
}
```

#### POST /api/auth/login
Login existing user.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response:**
```json
{
  "token": "jwt-token",
  "user": {
    "id": "user-id",
    "email": "user@example.com"
  }
}
```

### Event Endpoints

#### GET /api/events
Get all events for authenticated user.

**Headers:**
```
Authorization: Bearer <jwt-token>
```

**Response:**
```json
{
  "events": [
    {
      "_id": "event-id",
      "title": "Team Meeting",
      "date": "2024-12-01T14:00:00Z",
      "time": "14:00",
      "imageUrl": "data:image/jpeg;base64,...",
      "status": "upcoming",
      "createdBy": "user-id"
    }
  ]
}
```

#### POST /api/events
Create a new event.

**Headers:**
```
Authorization: Bearer <jwt-token>
```

**Request:**
```json
{
  "title": "Team Meeting",
  "date": "2024-12-01",
  "time": "14:00",
  "imageUrl": "data:image/jpeg;base64,..."
}
```

#### DELETE /api/events/:id
Delete an event.

**Headers:**
```
Authorization: Bearer <jwt-token>
```

### Notification Endpoints

#### GET /api/notifications/public-key
Get VAPID public key for push subscription.

**Response:**
```json
{
  "publicKey": "BJ_aV8uPDNA0iD-4FMM6..."
}
```

#### POST /api/notifications/subscribe
Subscribe to push notifications.

**Headers:**
```
Authorization: Bearer <jwt-token>
```

**Request:**
```json
{
  "endpoint": "https://fcm.googleapis.com/...",
  "keys": {
    "p256dh": "...",
    "auth": "..."
  }
}
```

#### POST /api/notifications/test
Send test notification.

**Headers:**
```
Authorization: Bearer <jwt-token>
```

## 🎨 Design Choices

### Frontend Architecture
- **Component-Based**: Modular, reusable components
- **Context API**: Lightweight state management for auth
- **TypeScript**: Type safety and better developer experience
- **Tailwind CSS**: Utility-first styling for rapid development
- **Framer Motion**: Smooth, performant animations

### Backend Architecture
- **MVC Pattern**: Separation of concerns (Models, Controllers, Routes)
- **Middleware**: Reusable authentication and error handling
- **Service Layer**: Business logic separated from controllers
- **TypeScript**: Type safety across the entire backend

### Database Design
- **NoSQL (MongoDB)**: Flexible schema for rapid iteration
- **Embedded Documents**: Push subscriptions embedded in User model
- **Indexes**: Optimized queries for date-based event lookups
- **Mongoose ODM**: Schema validation and middleware support

### Security Considerations
- **JWT Authentication**: Stateless, scalable authentication
- **Password Hashing**: bcryptjs with salt rounds
- **CORS Configuration**: Restricted to frontend domain
- **Environment Variables**: Sensitive data not in code
- **HTTPS Only**: Secure communication in production

## 📸 Screenshots

### Home Page
Beautiful landing page with gradient background and animated elements.

### Dashboard
Event management interface with statistics and upcoming events.

### Create Event Modal
Intuitive form with image upload and validation.

### Push Notifications
Browser notifications 30 minutes before events.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Satyam Jha**
- GitHub: [@Satyamjha12](https://github.com/Satyamjha12)
- Email: satyamjha847101@gmail.com

## 🙏 Acknowledgments

- OpenWeather API for weather data
- Web Push API for notifications
- Vercel for frontend hosting
- Render for backend hosting
- MongoDB Atlas for database hosting

---

**Built with ❤️ using React, Node.js, and MongoDB**
