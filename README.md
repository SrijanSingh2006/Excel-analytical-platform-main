Excel Analytics Platform
A powerful, full-stack MERN (MongoDB, Express.js, React, Node.js) application designed for uploading, analyzing, and visualizing data from Excel spreadsheets. This platform provides a secure, interactive, and modern UI for users to gain insights from their data by generating dynamic 2D and 3D charts.

Live Demo
Frontend (Vercel): https://your-vercel-frontend-url.vercel.app

Backend API (Render): https://your-render-backend-url.onrender.com

(Note: Please replace the placeholder URLs above with your actual deployed links.)

Key Features
Secure User & Admin Authentication: JWT-based authentication for secure access.

Excel File Upload: Supports .xls and .xlsx file uploads using Multer.

Dynamic Data Parsing: Uses SheetJS (xlsx) to parse and read spreadsheet data in the browser.

Interactive Chart Generation:

Users can dynamically select columns for the X and Y axes.

Support for multiple 2D chart types (Bar, Line, Pie, Doughnut) via Chart.js.

Interactive 3D bar chart rendering using Three.js.

Downloadable Charts: Functionality to download charts as PNG or PDF files.

Persistent History:

Maintains a history of all uploaded files for each user.

Allows users to save their created charts to their account.

Admin Panel: A dedicated dashboard for administrators to view platform statistics and manage all users and files.

Modern & Responsive UI: A sleek, dark-themed interface built with Tailwind CSS that works seamlessly on all devices.

Tech Stack & Tools
Frontend

Backend

Database

React (with Vite)

Node.js

MongoDB

TypeScript

Express.js



Tailwind CSS

JWT (for auth)



Chart.js

Multer (for uploads)



Three.js

Mongoose



Framer Motion





Axios





Getting Started
To get a local copy up and running, follow these simple steps.

Prerequisites
Node.js (v18 or later)

npm

A MongoDB Atlas account (or a local MongoDB instance)

Local Setup
Clone the repository:

git clone [https://github.com/Shlok0005/Excel-analytical-platform.git](https://github.com/Shlok0005/Excel-analytical-platform.git)
cd Excel-analytical-platform

Setup the Backend (server):

cd server
npm install

Create a .env file in the server directory.

Add your MongoDB connection string and a JWT secret:

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

Start the backend server:

npm start

The server will be running on http://localhost:5000.

Setup the Frontend (client):

Open a new terminal.

cd client
npm install

Start the frontend development server:

npm start

The application will open in your browser at http://localhost:5173.

Deployment
This application is configured for deployment on the following platforms:

Frontend: Deployed on Vercel, which connects to the live backend via an environment variable (VITE_API_URL).

Backend: Deployed on Render as a Node.js web service. It is configured with environment variables for the database connection, JWT secret, and the allowed frontend origin (CORS).
