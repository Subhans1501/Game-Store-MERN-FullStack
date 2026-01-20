# 🎮 Game Store: Full-Stack MERN Application
### BSAI Student at FAST-NUCES | Database Systems Final Project

This project is a comprehensive e-commerce platform for digital gaming products. It demonstrates the integration of a NoSQL database with a modern full-stack web architecture, focusing on secure data persistence and modular backend logic.

---

# Key Features

## # Security & Access Control
* **JWT Authentication**: Implemented secure, token-based user sessions for persistent login.
* **RBAC (Role-Based Access Control)**: Distinct interfaces for **Admins** to manage inventory and **Customers** to browse/purchase.
* **Password Hashing**: Utilized industry-standard hashing methods to ensure user data security in the database.

## # E-Commerce Engine
* **Dynamic Game Catalog**: Features interactive filtering by categories such as Action, Adventure, and Strategy.
* **Inventory Automation**: Real-time stock tracking that updates automatically in the database when orders are finalized.
* **Order Lifecycle**: Full shopping cart functionality with dynamic total calculation and order status tracking.

## #  Database Design
* **Normalization**: Designed the schema up to **3rd Normal Form (3NF)** to ensure zero data redundancy.
* **Relational Mapping**: Established structured relationships between Users, Games, Orders, and Payments.



---

# Technical Toolbox
* **Frontend**: React.js (Responsive Design, Hooks, Context API).
* **Backend**: Node.js & Express.js (RESTful APIs).
* **Database**: MongoDB (NoSQL) with Mongoose / SQL Best Practices.
* **Security**: JavaScript (ES6+), JWT, Bcrypt.

---

#  Project Structure
* **`/models`**: MongoDB schemas defining the structured data for Users, Games, and Orders.
* **`/routes`**: Secure API endpoints for system functionality and authentication.
* **`/controllers`**: Backend logic handlers for database operations and business rules.
* **`app.js`**: Central server entry point and middleware configuration.
* **`package.json`**: Comprehensive list of project dependencies and metadata.

---

# Course Details
* **University**: National University of Computer and Emerging Sciences (FAST-NU).
* **Course**: Database Systems (Project Manual April 2025).
* **Developer**: Muhammad Subhan Shahid.