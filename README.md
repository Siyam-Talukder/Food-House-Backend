# 🍔 Food_House  
**Food Ordering and Management System**

> **Note:** This is the backend for Food House. The frontend repository can be found [Here](https://github.com/Siyam-Talukder/Food-House-Frontend).

## 📘 Project Information
- **Course:** ADVANCED PROGRAMMING IN WEB TECHNOLOGY
- **Section:** D  
- **Project Type:** Group Project  
- **Project Name:** Food_House  

---

## 👥 Group Members
- **[Siyam Talukder](https://github.com/Siyam-Talukder)**
- **[Shamin Yasser](https://github.com/Mr-Warlock-01)**
- **[Faysal Ahammed Chowdhury](https://github.com/faysal-ahammed-chowdhury)** 

---

## 📝 Project Description
**Food_House** is a full-stack, web-based Food Ordering and Management System that streamlines the food ordering process.  
The system enables customers to securely register, browse menus, and place orders, while allowing restaurant managers to control menu items and admins to oversee the entire platform.

---

## 🎯 Objectives
- Provide a secure, JWT-authenticated user registration and login experience  
- Simplify online food ordering and cart management  
- Efficiently manage restaurant menus and order fulfillment  
- Provide strict role-based access (Customer, Restaurant Owner, Admin)  
- Ensure real-time frontend data validation and smooth UI navigation  

---

## 👤 User Roles & Features

### 🧑‍💻 Customer
- Secure registration with strict data validation (Zod)  
- Email verification workflow (via generated tokens and email links)  
- Login / Logout / Session management  
- View dynamic customer dashboard with Sidebar and Header navigation  
- Search for food items and explore popular categories  
- View restaurant menus and add items to cart  
- Track active order status and view past order history  

### 🧑‍🍳 Restaurant Owner / Manager
- Login / Logout and manage restaurant profile  
- Manage menu items (add, edit, delete food items, set prices)  
- Set item availability (in stock / out of stock)  
- View incoming food orders and update order status (e.g., Preparing, Delivered)  
- View order history and revenue statistics  

### 🛠️ Admin
- Login / Logout and system-wide overview  
- Manage restaurant accounts (add, update, delete, verify)  
- Manage customer accounts and view all system transactions  
- Manage food categories and site-wide settings  
- View overall system statistics and sales reports  

---

## 🗂️ Technologies Used
- **Frontend:** Next.js (App Router), React.js, Tailwind CSS, Zod, Axios, Lucide-React  
- **Backend:** NestJS, TypeScript, TypeORM, JWT (JSON Web Tokens), Nodemailer  
- **Database:** PostgreSQL / MySQL (via TypeORM)  

---

## 🚀 How to Run the Project
Because this project utilizes a modern decoupled architecture, you will need to run the frontend and backend servers concurrently.

### ⚙️ Backend Setup (NestJS)
1. Clone the backend repository.
2. Navigate to the backend directory: `cd Backend`
3. Configure your database settings and email SMTP credentials (App Password) in the configuration files.
4. Install dependencies: `npm install`
5. Start the backend server: `npm run start:dev` *(Typically runs on Port 3000)*

### 💻 Frontend Setup (Next.js)
1. Clone this frontend repository.
2. Navigate to the frontend directory: `cd Frontend`
3. Install frontend dependencies: `npm install`
4. Ensure your API requests (via Axios/Fetch) point to the local backend port (e.g., `http://localhost:3000`).
5. Start the development server: `npm run dev`
6. If Port 3000 is occupied by the backend, Next.js will automatically start on Port 3001. Open your browser and visit: `http://localhost:3001`

---

## 📌 Conclusion
Food_House provides a seamless, efficient, and user-friendly solution for managing online food orders. It demonstrates the practical application of modern full-stack web technologies, strict backend security, and responsive UI design learned in this course.
