# CoreTech-Task-4
This is a Mini Blog web application built using PHP, MySQL, and Bootstrap . It includes user authentication and full CRUD functionality so that registered users can create, edit, and delete their own blog posts.
✨ Features
🔑 Authentication

Register with name, email, and password (hashed using password_hash()).

Login & Logout using PHP sessions.

Only logged-in users can create, edit, and delete their own posts.

📰 Blog Posts

Create a new post (title + content).

Read posts on the public home page.

Update and Delete only your own posts.

Public feed lists the latest posts (excerpt shown for long content).

🎨 UI

Built with Bootstrap 5.

Royal Purple + Platinum Silver VVIP color theme.

Sticky footer across all pages.

Responsive layout with navbar.

🛠️ Technologies Used

Frontend: HTML, CSS, Bootstrap 5

Backend: PHP (Procedural)

Database: MySQL

Security: password_hash() / password_verify(), prepared statements

Session Handling for protected routes

📂 Folder Structure
mini_blog/
│── config/
│   └── db.php
│── partials/
│   ├── header.php
│   └── footer.php
│── style.css
│── index.php        # Public feed
│── register.php     # User registration
│── login.php        # User login
│── logout.php       # End session
│── dashboard.php    # My posts
│── create.php       # Create new post
│── edit.php         # Edit post
│── delete.php       # Delete post

🗄️ Database Setup

Run these SQL commands in phpMyAdmin or MySQL CLI:

CREATE DATABASE mini_blog;

USE mini_blog;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL
);

CREATE TABLE posts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

🚀 Installation & Running Locally

Clone this repository

git clone https://github.com/yourusername/mini_blog.git


Move the project to your XAMPP/WAMP htdocs folder.

Start Apache & MySQL from the control panel.

Create the database using the above SQL commands.

Open in browser:
