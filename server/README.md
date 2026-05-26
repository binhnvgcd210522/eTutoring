# OG1640 TeamProject Backend

## Overview

This repository contains the backend server for the OG1640 TeamProject application. It is built with Node.js, Express, and MongoDB, and provides REST APIs for user authentication, meeting scheduling, blog management, comments, tasks, tutor allocation, and analytics.

## Key Features

- User authentication and authorization with JWT
- MongoDB data persistence via Mongoose
- Meeting scheduling with generated Jitsi room links
- Blog and comment management
- Task and tutor allocation support
- File upload static serving for user assets
- Email integration for account confirmation and password reset
- Logging and CORS middleware for production-style request handling

## Tech Stack

- Node.js
- Express
- MongoDB
- Mongoose
- JSON Web Tokens (`jsonwebtoken`)
- Bcrypt (`bcryptjs`)
- Multer for file uploads
- Nodemailer for email delivery
- CORS and Morgan middleware
- Pug templating engine for server-side views

## Prerequisites

- Node.js 16+ or later
- npm
- MongoDB database

## Setup

1. Clone the repository:

   ```bash
   git clone <your-repo-url>
   cd OG1640_TeamProject/server
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the `server` folder with the following variables:

   ```env
   MONGO_URI=<your-mongodb-connection-string>
   JWT_SECRET=<your-jwt-secret>
   EMAIL_USER=<your-email-address>
   EMAIL_PASS=<your-email-password-or-app-password>
   CLIENT_URL=http://localhost:3000
   PORT=5000
   NODE_ENV=development
   ```

4. Start the server:

   ```bash
   npm run dev
   ```

   Or run in production mode:

   ```bash
   npm start
   ```

## Available Scripts

- `npm run dev` - Starts the server with `nodemon` for local development.
- `npm start` - Starts the server with Node.

## API Endpoints

The backend exposes the following route groups:

- `POST /api/users` - User registration and management
- `POST /api/users/login` - User login
- `GET /api/users/:id` - Fetch user details
- `GET /api/meetings` - List meetings for signed-in user
- `POST /api/meetings` - Schedule a new meeting
- `GET /api/meetings/:meetingId` - Get meeting details
- `DELETE /api/meetings/:meetingId` - Delete a meeting
- `GET /api/blogs` - List blog posts
- `POST /api/blogs` - Create blog post
- `GET /api/blogs/:id` - Retrieve blog post details
- `PUT /api/blogs/:id` - Update blog post
- `DELETE /api/blogs/:id` - Delete blog post
- `GET /api/blogs/:blogId/comments` - List comments for a blog
- `POST /api/blogs/:blogId/comments` - Create a comment
- `GET /api/allocations` - Tutor allocation routes
- `GET /api/tasks` - Task management routes
- `GET /api/comments` - Comment management routes
- `GET /api/me` - Current authenticated user info
- `GET /api/stats` - Analytics and statistics data

> Note: Some endpoints require authentication and authorization. Requests must send a valid JWT token in the `Authorization` header.

## Meeting Video Call Behavior

This backend generates meeting records and a Jitsi room identifier for scheduled meetings. The actual video call experience is handled externally through Jitsi via the client application.

## Project Structure

- `server.js` - Application entry point
- `src/config` - Database and configuration helpers
- `src/controllers` - Request handlers for each domain
- `src/models` - Mongoose schema definitions
- `src/routes` - API router definitions
- `src/services` - Business logic and reusable utilities
- `src/middlewares` - Authentication and request middleware
- `uploads/` - Public static storage for file uploads

## Notes

- CORS is configured to allow requests from `http://localhost:3000`.
- Static upload files are served from the `/uploads` path.
- The backend expects a React frontend to be running separately.

## License

This project is licensed under ISC.
