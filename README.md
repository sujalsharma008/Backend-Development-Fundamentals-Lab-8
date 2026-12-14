# Backend Development Fundamentals – Lab 8

**Student Name:** Sujal Sharma  
**Roll Number:** 252U1R9152  
**Section:** CSE GEN AI - 2C  
**Module:** 08 – Backend Development Fundamentals

## Overview

This repository contains the implementation and documentation of three practicals from Module 08:

1. User Management
2. Product Inventory
3. Employee Management

The practicals use Node.js, Express.js, MongoDB, Mongoose, and dotenv. Each practical contains its respective server setup and screenshots of the question, test cases, and output.

## Project Structure

```text
Backend Lab 8/
│
├── user_management/
│   ├── controllers/
│   ├── models/
│   │   └── User.js
│   ├── routes/
│   ├── results/
│   └── server.js
│
├── product_inventory/
│   └── server.js
│
├── employee_management/
│   └── server.js
│
├── screenshots/
│   ├── user_management_question.png
│   ├── user_management_testcases.png
│   ├── user_management_output.png
│   ├── product_inventory_question.png
│   ├── product_inventory_testcases.png
│   ├── product_inventory_output.png
│   ├── employee_management_question.png
│   ├── employee_management_testcases.png
│   └── employee_management_output.png
│
└── README.md
```

## Practical 1 – User Management

The User Management practical sets up an Express server and connects it to MongoDB using Mongoose. The user routes are mounted at `/users`, and the User model defines the user schema.

### Question

![User Management Question](screenshots/user_management_question.png)

### Test Cases

![User Management Test Cases](screenshots/user_management_testcases.png)

### Output

![User Management Output](screenshots/user_management_output.png)

---

## Practical 2 – Product Inventory

The Product Inventory practical sets up an Express server, connects to MongoDB using Mongoose, and mounts the product routes at `/products`.

### Question

![Product Inventory Question](screenshots/product_inventory_question.png)

### Test Cases

![Product Inventory Test Cases](screenshots/product_inventory_testcases.png)

### Output

![Product Inventory Output](screenshots/product_inventory_output.png)

---

## Practical 3 – Employee Management

The Employee Management practical sets up an Express server, connects to MongoDB using Mongoose, and mounts the employee routes at `/employees`.

### Question

![Employee Management Question](screenshots/employee_management_question.png)

### Test Cases

![Employee Management Test Cases](screenshots/employee_management_testcases.png)

### Output

![Employee Management Output](screenshots/employee_management_output.png)

---

## Technologies Used

- **Node.js** – JavaScript runtime environment
- **Express.js** – Backend web framework
- **MongoDB** – NoSQL database
- **Mongoose** – MongoDB object modeling library
- **dotenv** – Environment variable management

## Configuration

The server files use the `MONGODB_URL` environment variable for the MongoDB connection string.

## Conclusion

This lab covers three backend practicals: User Management, Product Inventory, and Employee Management. It demonstrates Express server setup, MongoDB connectivity using Mongoose, route integration, and the documentation of questions, test cases, and outputs through screenshots.