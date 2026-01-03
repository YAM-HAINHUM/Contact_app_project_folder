# Contact Management Web App

A full-stack MERN application for managing contacts with form validation, responsive design, and CRUD operations.

## Features

- ✅ Contact form with validation (Name, Email, Phone required)
- ✅ MongoDB database integration
- ✅ Real-time contact display without page reload
- ✅ Responsive design
- ✅ Delete contacts functionality
- ✅ Success messages
- ✅ Basic sorting (by name, email, date)
- ✅ Contact counter

## Tech Stack

- **Frontend**: React.js, Axios
- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **Styling**: CSS3 with responsive design

## Setup Instructions

### Prerequisites
- Node.js installed
- MongoDB installed and running

### Backend Setup
1. Navigate to backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start MongoDB service

4. Start the backend server:
   ```bash
   npm start
   ```
   Server runs on http://localhost:5000

### Frontend Setup
1. Navigate to frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the React app:
   ```bash
   npm start
   ```
   App runs on http://localhost:3000

## API Endpoints

- `GET /api/contacts` - Fetch all contacts
- `POST /api/contacts` - Create new contact
- `DELETE /api/contacts/:id` - Delete contact

## Database Schema

```javascript
{
  name: String (required),
  email: String (required),
  phone: String (required),
  message: String (optional),
  timestamps: true
}
```