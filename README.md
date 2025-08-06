<img width="1018" height="358" alt="image" src="https://github.com/user-attachments/assets/6d88d501-80ba-4384-a29d-dedec0b13cd4" />

<img width="436" height="413" alt="image" src="https://github.com/user-attachments/assets/20d33474-22b8-4bfe-976b-241a891771eb" />

📘 MERN Stack CRUD Application

A full-stack CRUD web application built with MongoDB, Express, React, and Node.js (MERN stack). This app allows users to create, read, update, and delete (CRUD) entries in a MongoDB database via a simple React-based frontend

 Technologies Used
🔹 Frontend:

    React.js

    Axios

    React Icons

    Vite or Create React App

    CSS

🔹 Backend:

    Node.js

    Express.js

    MongoDB (with Mongoose)

    CORS

🚀 Features

    Create new users with name, email, and mobile

    Read/display all users in a table

    Update existing user details

    Delete users from the database

    MongoDB for persistent storage


⚙️ Backend Setup (Express + MongoDB)

    Navigate to the server folder:

cd server

    Install dependencies:

npm install express mongoose cors

    Start MongoDB (if not already running):

# for local MongoDB
mongod

    Run the server:

node index.js

You should see:

connect to DB
Server is running

    Backend runs on: http://localhost:8080
📡 API Endpoints
Method	Endpoint	Description
GET	/	Get all users
POST	/create	Create a new user
PUT	/update	Update a user
DELETE	/delete/:id	Delete a user by ID

    All endpoints accept/return JSON.

💻 Frontend Setup (React)

    Navigate to the client folder:

cd ../client

    Install dependencies:

npm install

    Run the React app:

npm run dev  # If using Vite
# or
npm start    # If using Create React App

    Frontend runs on: http://localhost:3000
