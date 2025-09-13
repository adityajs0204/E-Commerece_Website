# E-commerce Store

A full-stack e-commerce application built with React, Node.js, and MongoDB.

## Features

- User Authentication and Authorization
- Product Management
- Category Management
- Shopping Cart Functionality
- Order Processing
- Admin Dashboard
- Responsive Design with Tailwind CSS

## Tech Stack

### Frontend
- React
- Vite
- Tailwind CSS
- Context API for state management

### Backend
- Node.js
- Express.js
- MongoDB
- JSON Web Tokens (JWT) for authentication

## Project Structure

```
EDUBOT-Ecom/
├── frontend (src/)
│   ├── components/
│   ├── contexts/
│   ├── pages/
│   └── App.jsx
└── backend/
    ├── controllers/
    ├── middleware/
    ├── models/
    └── routes/
```

## Setup and Installation

1. Clone the repository
2. Install dependencies:

```bash
# Install frontend dependencies
cd EDUBOT-Ecom
npm install

# Install backend dependencies
cd backend
npm install
```

3. Set up environment variables:
   - Create `.env` file in the backend directory
   - Add necessary environment variables:
     - `MONGODB_URI`
     - `JWT_SECRET`
     - `PORT`

4. Start the development servers:

```bash
# Start backend server
cd backend
npm start

# Start frontend development server
cd ..
npm run dev
```

## Features Overview

### User Features
- User registration and authentication
- Browse products by categories
- Add products to cart
- Checkout process
- Order history
- Profile management

### Admin Features
- Product management (CRUD operations)
- Category management
- Order management
- User management
- Dashboard analytics

## API Endpoints

### Products
- `GET /api/products` - Get all products
- `POST /api/products` - Create new product (Admin)
- `PUT /api/products/:id` - Update product (Admin)
- `DELETE /api/products/:id` - Delete product (Admin)

### Categories
- `GET /api/categories` - Get all categories
- `POST /api/categories` - Create new category (Admin)
- `PUT /api/categories/:id` - Update category (Admin)
- `DELETE /api/categories/:id` - Delete category (Admin)

### Users
- `POST /api/users/register` - Register new user
- `POST /api/users/login` - User login
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile

### Orders
- `POST /api/orders` - Create new order
- `GET /api/orders` - Get user orders
- `GET /api/orders/:id` - Get order details
- `PUT /api/orders/:id` - Update order status (Admin)

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.
