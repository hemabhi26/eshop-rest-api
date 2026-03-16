# Eshop RESTful API

A **Node.js backend REST API** for an E-Commerce application that provides endpoints for managing products, users, and other e-commerce related services.
The API follows a **modular architecture** and is designed to integrate with a **React frontend application**.

This project uses **Express.js for building APIs and MongoDB for data storage**.

---

# Features

* Modular REST API architecture
* MongoDB database integration
* Product management APIs
* Middleware support
* Utility helpers for reusable logic
* Backend service for React Eshop frontend
* Environment-based configuration

---

# Tech Stack

* **Node.js**
* **Express.js**
* **MongoDB**
* **Mongoose**
* **CORS**
* **Nodemon**

---

# Project Structure

```
src/
├─ api/            # API routes, controllers, models
├─ config/         # Database configuration
├─ middleware/     # Custom middleware (authentication, error handling)
├─ utils/          # Helper / utility functions
└─ server.js       # Entry point of the application
```

---

# Setup and Installation

## Prerequisites

Make sure the following tools are installed:

* **Node.js 18+**
* **npm**
* **MongoDB**
* **Postman or Insomnia (for API testing)**

---

# Clone the Repository

```
git clone <your-repository-url>
cd eshop-rest-api
```

---

# Install Dependencies

```
npm install
```

---

# Database Configuration

Make sure **MongoDB is running locally**.

Default MongoDB connection example:

```
mongodb://localhost:27017/eshop
```

Database configuration is usually defined inside:

```
src/config/
```

---

# Run the Application

Start the development server using **nodemon**:

```
npm run dev
```

or

```
nodemon src/server.js
```

If successful, the terminal should display something similar to:

```
MongoDB Connected
Server running on port 5000
```

---

# API Base URL

```
http://localhost:5000/api
```

---

# Example API Endpoints

## Products

Base endpoint

```
/api/products
```

Example: Get all products

```
GET /api/products
```

Example: Create product

```
POST /api/products
```

Headers

```
Content-Type: application/json
```

Body

```
{
  "name": "Laptop",
  "price": 50000,
  "description": "High performance laptop",
  "category": "Electronics"
}
```

---

# Middleware

Custom middleware is stored in:

```
src/middleware
```

Examples may include:

* Authentication middleware
* Error handling middleware
* Request validation

---

# Utility Functions

Reusable helper functions are stored in:

```
src/utils
```

These utilities help keep the application modular and maintainable.

---

# Frontend Integration

This API is designed to work with the **Eshop React frontend**.

Typical local setup:

Frontend

```
http://localhost:3000
```

Backend

```
http://localhost:5000
```

The frontend communicates with the backend through API requests.

---

# Future Improvements

* User authentication (JWT)
* Admin product management
* Order management system
* Payment gateway integration
* Image upload for products
* API documentation with Swagger

---

# Author

**Hemanth Abhinav**

