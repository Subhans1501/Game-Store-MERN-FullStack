Game Store: Full-Stack MERN Application
Developed for the Database Systems course at FAST-NUCES (Spring 2025).

Project Overview
This project is a comprehensive e-commerce platform for video games built using the MERN (MongoDB, Express, React, Node.js) stack. It demonstrates a complete software development lifecycle, from relational database design and normalization to the implementation of a responsive user interface and secure backend APIs.
+3

Key Features

User Authentication & RBAC: Secure signup and login system featuring Role-Based Access Control to distinguish between Customers and Administrators.
+2


Dynamic Game Catalog: Browse games with real-time filtering by category (Action, Adventure, Strategy) and view detailed product specifications.
+2


E-Commerce Engine: A fully functional shopping cart that calculates totals dynamically and manages the order lifecycle.
+2


Inventory Management: Integrated inventory tracking that automatically updates stock levels when orders are placed via database triggers.
+3


Order History: Customers can track their order status (Processing, Shipped, Delivered) in real-time.

Database Architecture
The database was designed with strict 3rd Normal Form (3NF) principles to ensure data integrity and eliminate redundancy.


Users Table: Handles credentials and roles.


Games & Inventory: Manages product details and stock quantities.



Orders & Payments: Tracks transactions and payment statuses (Success/Pending).

Tech Stack

Frontend: React.js (Responsive Design).


Backend: Node.js & Express.js.
+1

Database: MongoDB (NoSQL) with Mongoose ODM.


Security: Password hashing and back-end validation using stored logic.
+1

Project Structure

/client: Frontend React components and UI logic.


/server: Backend API routes, controllers, and database models.
+1


/Documentation: Includes the database schema, SQL queries, and normalization reports.
+1

Course: Database Systems (CS3001)

University: National University of Computer & Emerging Sciences (FAST-NU)


Developer: Muhammad Subhan Shahid 