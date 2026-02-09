# E-Commerce MVP Application

A complete E-Commerce web application built with **Spring Boot 3** (backend) and **Vanilla HTML/CSS/JavaScript** (frontend).

## 🚀 Features

- **User Authentication**: Register and login functionality
- **Product Catalog**: Browse products by category (Electronics, Fashion, Home)
- **Shopping Cart**: Add/remove products, view cart total
- **Checkout**: Complete orders with order history
- **Responsive Design**: Modern Deep Blue & White theme
- **RESTful API**: Complete backend API with Spring Boot

## 📋 Prerequisites

- **Java 17** or higher
- **Maven 3.6+**
- **PostgreSQL 12+**
- A web browser

## 🛠️ Setup Instructions

### 1. Database Setup

**Start PostgreSQL** and create the database:

```sql
CREATE DATABASE ecommerce_db;
```

**Run the schema** to create tables:

```bash
psql -U postgres -d ecommerce_db -f database/schema.sql
```

**Seed the database** with sample products:

```bash
psql -U postgres -d ecommerce_db -f database/seed.sql
```

> **Note**: Update the database credentials in `src/main/resources/application.properties` if using different username/password.

### 2. Run the Application

Navigate to the project directory and run:

```bash
mvn spring-boot:run
```

The application will start on **http://localhost:8080**

### 3. Access the Application

Open your browser and navigate to:

```
http://localhost:8080/index.html
```

## 📱 Pages

1. **Home Page** (`/index.html`) - Hero banner and featured products
2. **Products** (`/products.html`) - Full product catalog with category filters
3. **Login/Register** (`/login.html`) - User authentication
4. **Cart** (`/cart.html`) - Shopping cart management
5. **Profile** (`/profile.html`) - User dashboard with order history

## 🔌 API Endpoints

### Products
- `GET /api/products` - Get all products
- `GET /api/products/{id}` - Get product by ID
- `GET /api/products/category/{category}` - Filter by category

### Authentication
- `POST /api/register` - Register new user
- `POST /api/login` - Login user
- `GET /api/user/{userId}` - Get user details

### Cart & Orders
- `GET /api/cart/{userId}` - Get user's cart
- `POST /api/cart` - Add item to cart
- `DELETE /api/cart/{id}` - Remove item from cart
- `POST /api/cart/checkout` - Checkout and create order
- `GET /api/cart/orders/{userId}` - Get order history

## 🧪 Test Credentials

Two test users are pre-seeded in the database:

- **Email**: `test@example.com` | **Password**: `password123`
- **Email**: `john@example.com` | **Password**: `john123`

## 🎨 Design

- **Theme**: Deep Blue & White
- **Layout**: Responsive Grid/Flexbox
- **Components**: Modern cards, buttons, forms
- **Animations**: Smooth transitions and hover effects

## 📂 Project Structure

```
ecommerce/
├── src/
│   ├── main/
│   │   ├── java/com/example/ecommerce/
│   │   │   ├── controller/     # REST Controllers
│   │   │   ├── service/        # Business Logic
│   │   │   ├── repository/     # Data Access
│   │   │   ├── entity/         # JPA Entities
│   │   │   ├── dto/            # Data Transfer Objects
│   │   │   └── EcommerceApplication.java
│   │   └── resources/
│   │       ├── static/         # Frontend Files
│   │       │   ├── css/
│   │       │   ├── js/
│   │       │   └── *.html
│   │       └── application.properties
├── database/
│   ├── schema.sql              # Database Schema
│   └── seed.sql                # Sample Data
└── pom.xml
```

## 🔧 Technologies Used

### Backend
- Spring Boot 3.2.0
- Spring Data JPA
- PostgreSQL
- Lombok
- Maven

### Frontend
- HTML5
- CSS3 (Vanilla)
- JavaScript (ES6+)
- Fetch API

## ⚠️ Important Notes

- This is an **MVP** with plain text passwords. For production, implement BCrypt password hashing.
- Session management uses `localStorage` - consider JWT tokens for production.
- CORS is enabled for all origins (`*`) - restrict this in production.

## 📝 License

This project is for educational purposes.

---

**Happy Shopping! 🛍️**
