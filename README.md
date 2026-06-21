# Live Classes Platform

A full-stack live video classroom platform built using the MERN stack and ZEGO Cloud integration.

## Features

* User Authentication (Register/Login with JWT)
* Create Live Sessions
* Join Sessions using Room ID
* Real-time Video Conferencing with ZEGO Cloud
* Session Management
* Protected Routes
* MongoDB Database Integration
* Responsive User Interface

## Tech Stack

### Frontend

* React.js
* Context API
* Axios
* Tailwind CSS

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT Authentication
* bcryptjs

### Video Conferencing

* ZEGO Cloud Video SDK

## Project Structure

live-class/
├── client/
│ ├── src/
│ └── public/
├── server/
│ ├── controllers/
│ ├── middleware/
│ ├── models/
│ ├── routes/
│ └── config/

## Installation

### Clone Repository

git clone <repository-url>

### Install Dependencies

Frontend:

cd client
npm install

Backend:

cd server
npm install

### Environment Variables

Create `.env` files in both client and server folders.

Server:

PORT=5000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret
JWT_EXPIRES_IN=7d

Client:

REACT_APP_API_URL=http://localhost:5000
REACT_APP_ZEGO_APP_ID=your_zego_app_id

### Run Application

Backend:

npm run dev

Frontend:

npm start

## Future Improvements

* Screen Sharing
* Chat System
* Session Recording
* Attendance Tracking
* Teacher Dashboard

## Author

Abhinav Chaudhary
B.Tech IT Student | MERN Stack Developer
