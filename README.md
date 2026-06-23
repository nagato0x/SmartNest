Hotel Booking System (MERN Stack Demo)

A full-stack web application designed to demonstrate a hotel room booking workflow using the MERN stack (MongoDB, Express.js, React, Node.js). This project provides a foundation for managing room inventory, user authentication, and booking reservations.
🚀 Key Features

    User Authentication: Secure signup/login using JWT (JSON Web Tokens).

    Room Catalog: View available rooms, filter by availability, and see detailed room features.

    Booking Engine: Real-time reservation capability with date validation.

    User Dashboard: View personal booking history and manage existing reservations.

    Admin Panel (Optional): Manage room listings and view total bookings.

🛠 Tech Stack

    Frontend: React, React Router, Axios, Tailwind CSS (or Bootstrap).

    Backend: Node.js, Express.js.

    Database: MongoDB with Mongoose ODM.

    Authentication: bcryptjs for password hashing, JWT for session management.

📋 Prerequisites

Ensure you have the following installed on your machine:

    Node.js (v18+)

    MongoDB (Local instance or MongoDB Atlas connection string)

    npm or yarn

⚙️ Installation & Setup
1. Clone the Repository
Bash

git clone https://github.com/your-username/hotel-booking-demo.git
cd hotel-booking-demo

2. Backend Setup
Bash

cd backend
npm install
# Create a .env file and add your configuration
touch .env

Environment Variables (.env):
Plaintext

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_key

Bash

npm run dev

