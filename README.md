# OG1640 TeamProject

## Project Overview

OG1640 TeamProject is a full-stack eTutoring application with separate frontend and backend codebases.
The frontend is built with React and modern UI libraries, while the backend uses Node.js, Express, and MongoDB.
The app supports user authentication, meetings scheduling, blog management, comments, tasks, tutor allocation, and analytics.

## Repository Layout

- `client/` - React frontend application
- `server/` - Express backend API server

## Frontend Tech Stack

- React
- React Router
- Material UI and Ant Design
- Tailwind CSS and Emotion
- Axios for API requests
- react-query for state and data fetching
- Cloudinary integration for media handling

## Backend Tech Stack

- Node.js
- Express
- MongoDB with Mongoose
- JWT authentication
- Multer file uploads
- Nodemailer email service
- Pug templates for server-side views

## Getting Started

### 1. Install dependencies

From the project root, install backend dependencies:

```bash
cd server
npm install
```

Then install frontend dependencies:

```bash
cd ../client
npm install
```

### 2. Configure environment variables

Create a `.env` file inside `server/` with values similar to:

```env
MONGO_URI=<your-mongodb-uri>
JWT_SECRET=<your-jwt-secret>
EMAIL_USER=<your-email-address>
EMAIL_PASS=<your-email-password-or-app-password>
CLIENT_URL=http://localhost:3000
PORT=5000
NODE_ENV=development
```

### 3. Run the backend server

```bash
cd server
npm run dev
```

### 4. Run the frontend app

```bash
cd client
npm start
```

## Available Scripts

### Backend
- `npm run dev` - Start the server with `nodemon`
- `npm start` - Start the server with Node

### Frontend
- `npm start` - Run the React development server
- `npm run build` - Build the React app for production

## API Summary

The backend provides endpoints for:
- Users and authentication
- Meeting scheduling and meeting room links
- Blogs and comments
- Tutor allocation and tasks
- Stats and analytics

## Notes

- The meeting feature generates Jitsi room links for video calls, but the actual call happens on the Jitsi service.
- CORS is configured to allow requests from `http://localhost:3000`.

## License

ISC
