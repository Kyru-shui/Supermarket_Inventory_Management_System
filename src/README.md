# **Inventory Management System**
Course: CPSC 471 — Database Management Systems

Instructor: Dr. Leanne Wu

T02: Group 2

Group Members: Taha Ghumman, Leonie Mertens, Adhira John

## **Overview**
This project is an inventory management system designed for supermarket companies that operate one or more branches. The system supports efficient tracking of stock levels, organization of items by overlapping categories (such as Home Goods, Food, and Toiletries), and streamlined re-ordering when supplies run low.

System users are supermarket employees, categorized as:

Branch Managers: Can manage branch and global inventory, and place orders with suppliers when stock is low.

Cashiers: Can bill customers, with the system automatically updating inventory quantities.

This project was designed and built from the ground up to practice foundational database concepts. The development process began with an Entity-Relationship (ER) diagram and a Relational Schema, which guided the database implementation.


## **Features Implemented**
User Login System: Authenticates employees as Branch Managers or Cashiers.

Inventory Adjustment: Automatic incrementing and decrementing of stock both globally and per branch.

Ordering: Branch Managers can order more stock with automatic inventory updates.

Billing: Cashiers can process customer purchases with automatic inventory updates.

Inventory Display: Detailed views of stock levels per branch and globally.


## **Technologies Used**

- Database: SQL (Relational Database)
  
- Backend: Python, Flask, SQLAlchemy
  
- Frontend: HTML, CSS

- Tools / Frameworks: Flask, SQLAlchemy

## **How to Run**
- pip install -r requirements.txt

- mysql -u root -p -e "DROP DATABASE IF EXISTS inventory_db;"

- mysql -u root -p -e "CREATE DATABASE inventory_db;"

- python app.py