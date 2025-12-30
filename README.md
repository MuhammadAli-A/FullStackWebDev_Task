# Student Feedback Tracker - MERN Stack Application

A full-stack web application built with MongoDB, Express.js, React, and Node.js that allows students to submit and view feedback comments.

## 🌟 Features

- ✅ Submit feedback with name and message
- ✅ View all submitted feedbacks in real-time
- ✅ Beautiful and responsive UI design
- ✅ Data persistence with MongoDB
- ✅ RESTful API with Express.js
- ✅ Error handling and validation
- ✅ Modern React with hooks (useState, useEffect)

## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- [Node.js](https://nodejs.org/) (v14 or higher)
- [MongoDB](https://www.mongodb.com/try/download/community) (local installation) OR [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (cloud database)
- npm or yarn package manager

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd student-feedback-tracker
```

### 2. Backend Setup

```bash
# Navigate to backend folder
cd backend

# Install dependencies
npm install

# Configure environment variables
# Edit the .env file and update MongoDB connection string if using MongoDB Atlas
# For local MongoDB: mongodb://localhost:27017/feedbackDB
# For Atlas: mongodb+srv://<username>:<password>@cluster.mongodb.net/feedbackDB

# Start the backend server
npm start

# OR for development with auto-reload
npm run dev
```

The backend server will run on `http://localhost:5000`

### 3. Frontend Setup

Open a new terminal window:

```bash
# Navigate to frontend folder
cd frontend

# Install dependencies
npm install

# Start the React development server
npm start
```

The frontend will automatically open in your browser at `http://localhost:3000`

## 📁 Project Structure

```
student-feedback-tracker/
│
├── backend/
│   ├── models/
│   │   └── Feedback.js          # Mongoose schema/model
│   ├── .env                      # Environment variables
│   ├── package.json              # Backend dependencies
│   └── server.js                 # Express server & API routes
│
├── frontend/
│   ├── public/
│   │   └── index.html           # HTML template
│   ├── src/
│   │   ├── App.js               # Main React component
│   │   ├── App.css              # Styling
│   │   └── index.js             # React entry point
│   └── package.json             # Frontend dependencies
│
└── README.md                    # Project documentation
```

## 🔌 API Endpoints

### Base URL: `http://localhost:5000/api`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/feedback` | Retrieve all feedbacks |
| POST | `/feedback` | Submit new feedback |

### POST /api/feedback
**Request Body:**
```json
{
  "name": "John Doe",
  "message": "Great class! Learned a lot."
}
```

**Response:**
```json
{
  "success": true,
  "message": "Feedback submitted successfully",
  "data": {
    "_id": "...",
    "name": "John Doe",
    "message": "Great class! Learned a lot.",
    "createdAt": "2025-12-30T..."
  }
}
```

### GET /api/feedback
**Response:**
```json
{
  "success": true,
  "count": 5,
  "data": [
    {
      "_id": "...",
      "name": "John Doe",
      "message": "Great class!",
      "createdAt": "2025-12-30T..."
    }
  ]
}
```

## 🎨 Features Implemented

### Task 1: UI/UX Design - React Frontend ✅
- [x] Form with name and message input fields
- [x] Submit button with loading state
- [x] Dynamic feedback display below form
- [x] React hooks: useState for state management, useEffect for data fetching
- [x] Beautiful CSS styling with gradients and animations

### Task 2: Backend API - Node.js + Express ✅
- [x] Express server setup with proper middleware
- [x] POST route for receiving new feedback
- [x] GET route for returning all feedback
- [x] express.json() middleware for parsing requests
- [x] Frontend-backend connection via axios

### Task 3: Database Integration - MongoDB ✅
- [x] Mongoose schema/model for feedback
- [x] Save functionality to MongoDB
- [x] Fetch data from MongoDB
- [x] Display retrieved data in frontend
- [x] Comprehensive error handling with try-catch

## 🎯 Usage

1. **Submit Feedback:**
   - Enter your name (minimum 2 characters)
   - Write your feedback message (minimum 5 characters)
   - Click "Submit Feedback"
   - See success notification

2. **View Feedback:**
   - All submitted feedbacks appear below the form
   - Shows student name, message, and submission date
   - Automatically updates after new submission

## 🛠️ Technologies Used

- **Frontend:**
  - React 18
  - Axios for HTTP requests
  - CSS3 for styling

- **Backend:**
  - Node.js
  - Express.js
  - MongoDB with Mongoose
  - CORS for cross-origin requests
  - dotenv for environment variables

## 🌐 MongoDB Setup Options

### Option 1: Local MongoDB
1. Install MongoDB Community Edition
2. Start MongoDB service
3. Use connection string: `mongodb://localhost:27017/feedbackDB`

### Option 2: MongoDB Atlas (Cloud)
1. Create free account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Get your connection string
4. Update `.env` file in backend folder:
   ```
   MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/feedbackDB?retryWrites=true&w=majority
   ```

## 🐛 Troubleshooting

**MongoDB Connection Error:**
- Ensure MongoDB is running (local) or connection string is correct (Atlas)
- Check firewall settings
- Verify network access in MongoDB Atlas

**CORS Error:**
- Make sure backend server is running on port 5000
- Check that CORS is enabled in server.js

**Port Already in Use:**
- Change PORT in backend/.env file
- Update API_URL in frontend/src/App.js

## 📝 License

This project is created for educational purposes.

## 👤 Author

Muhammad Ali - 233510

## 🙏 Acknowledgments

- MERN Stack Tutorial Resources
- MongoDB Documentation
- React Documentation
- Express.js Documentation
