# ShopEase - Complete E-commerce Platform

A modern, full-stack e-commerce platform built with React, Node.js, Express, and MongoDB. Features both customer-facing frontend and comprehensive admin backend.

## 🚀 Features

### Frontend (Customer Experience)
- **User Registration & Login**: Secure authentication with JWT tokens
- **Product Browsing**: Advanced search, filtering, and categorization
- **Shopping Cart**: Persistent cart with localStorage
- **Order Management**: Place orders, track shipments, cancel orders
- **User Profiles**: Manage personal information and order history
- **Responsive Design**: Mobile-first approach with modern UI

### Backend (Admin Panel)
- **Product Management**: Add, edit, delete products with image uploads
- **Stock Control**: Real-time inventory management
- **Order Management**: Process orders, update status, handle refunds
- **User Management**: View and manage customer accounts
- **Analytics Dashboard**: Sales reports, revenue tracking, user statistics
- **Content Management**: Update banners, promotional content

## 🛠️ Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **Multer** - File uploads
- **bcryptjs** - Password hashing
- **express-validator** - Input validation

### Frontend
- **React** - UI library
- **React Router** - Navigation
- **React Query** - Data fetching
- **React Hook Form** - Form handling
- **Axios** - HTTP client
- **React Icons** - Icon library
- **React Hot Toast** - Notifications

## 📦 Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud)
- npm or yarn

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ecommerce-platform
   ```

2. **Install dependencies**
   ```bash
   # Install backend dependencies
   npm install

   # Install frontend dependencies
   cd client
   npm install
   cd ..
   ```

3. **Environment Setup**
   Create a `.env` file in the root directory:
   ```env
   MONGODB_URI=mongodb://localhost:27017/ecommerce
   JWT_SECRET=your-secret-key-here
   PORT=5000
   NODE_ENV=development
   ```

4. **Start the development servers**
   ```bash
   # Start both frontend and backend
   npm run dev

   # Or start them separately:
   # Backend only
   npm run server

   # Frontend only
   cd client && npm start
   ```

5. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

## 🗄️ Database Setup

The application uses MongoDB. Make sure MongoDB is running locally or update the connection string in `.env` to point to your MongoDB instance.

### Sample Data
You can add sample products and users through the admin panel or by running database seeds.

## 🔐 Authentication

### Customer Registration
- Navigate to `/register`
- Fill in name, email, and password
- Account is created with 'customer' role

### Admin Access
- Create an admin user by updating the role in the database
- Or register normally and change role to 'admin' in MongoDB

## 📱 Usage

### Customer Features
1. **Browse Products**: Visit `/products` to see all available products
2. **Search & Filter**: Use search bar and category filters
3. **Add to Cart**: Click the cart icon on product cards
4. **Checkout**: Go to `/cart` and proceed to checkout
5. **Track Orders**: View order history at `/orders`

### Admin Features
1. **Dashboard**: Overview of sales, orders, and analytics
2. **Product Management**: Add/edit products at `/admin/products`
3. **Order Management**: Process orders at `/admin/orders`
4. **User Management**: Manage customers at `/admin/users`

## 🚀 Deployment

### Backend Deployment
1. Set `NODE_ENV=production` in environment variables
2. Update MongoDB connection string for production
3. Deploy to platforms like Heroku, Vercel, or AWS

### Frontend Deployment
1. Build the React app: `cd client && npm run build`
2. Deploy the `build` folder to static hosting services

## 📁 Project Structure

```
ecommerce-platform/
├── server/
│   ├── models/          # Database models
│   ├── routes/          # API routes
│   ├── middleware/      # Custom middleware
│   └── uploads/         # File uploads
├── client/
│   ├── src/
│   │   ├── components/  # Reusable components
│   │   ├── pages/       # Page components
│   │   ├── contexts/    # React contexts
│   │   └── utils/       # Utility functions
│   └── public/          # Static assets
├── package.json
└── README.md
```

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update profile

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create product (admin)
- `PUT /api/products/:id` - Update product (admin)

### Orders
- `POST /api/orders` - Create order
- `GET /api/orders/my-orders` - Get user orders
- `GET /api/orders/admin/all` - Get all orders (admin)

### Admin
- `GET /api/admin/dashboard` - Dashboard statistics
- `GET /api/admin/analytics/*` - Analytics endpoints

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support, please open an issue in the GitHub repository or contact the development team.

---

**Note**: This is a comprehensive e-commerce solution. Make sure to implement proper security measures, SSL certificates, and payment gateway integration for production use.
