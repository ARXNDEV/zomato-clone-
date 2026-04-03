# TOMATO - Food Ordering Website

This repository hosts the source code for TOMATO, a dynamic food ordering website built with the MERN Stack. It offers a user-friendly platform for seamless online food ordering.

## Features

- User Panel
- Admin Panel
- JWT Authentication
- Password Hashing with Bcrypt
- Stripe Payment Integration
- Login/Signup
- Add to Cart
- Place Order
- Order Management
- Products Management
- Filter Food Products
- Role-Based Identification

## Run Locally

Clone the project

```bash
    git clone https://github.com/ARXNDEV/zomato-clone-.git
```
Go to the project directory

```bash
    cd zomato-clone-
```

Install dependencies (frontend, admin, backend)

```bash
    cd frontend
    npm install
    
    cd ../admin
    npm install
    
    cd ../backend
    npm install
```

Setup Environment Variables

Make a `.env` file in the "backend" folder and store your environment variables:
```env
JWT_SECRET=YOUR_SECRET_TEXT
SALT=YOUR_SALT_VALUE
MONGO_URL=YOUR_DATABASE_URL
STRIPE_SECRET_KEY=YOUR_KEY
FRONTEND_URL=http://localhost:5173
```

Make a `.env` file in the "frontend" and "admin" folders:
```env
VITE_BACKEND_URL=http://localhost:4000
```


Start the Backend server

```bash
    cd backend
    npm run server
```

Start the Frontend and Admin servers in separate terminals

```bash
    cd frontend
    npm run dev
```

```bash
    cd admin
    npm run dev
```

## Tech Stack
* [React](https://reactjs.org/)
* [Node.js](https://nodejs.org/en)
* [Express.js](https://expressjs.com/)
* [Mongodb](https://www.mongodb.com/)
* [Stripe](https://stripe.com/)
* [JWT-Authentication](https://jwt.io/introduction)

## Author
* **Arun Kumar (ARXNDEV)**

## Feedback

If you have any feedback, please reach out to me via my GitHub profile.
