# CafeFlow - Cafe Shop Management System
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/4d8ea830-b720-40d3-b9b1-b661c60676fa" />

A comprehensive command-line cafe shop management application built with Dart. This application demonstrates interactive CLI development, collection management, order processing, inventory tracking, and business analytics for modern cafe operations. 
## Project Focus

CafeFlow provides a complete cafe business management solution with:
- **Menu Management**: Manage cafe menu items with pricing, stock levels, and categories
- **Order Processing**: Create and track customer orders with real-time stock updates
- **Customer Management**: Register and track customer information and purchase history
- **Sales Analytics**: View revenue metrics, order distribution, and customer spending analysis
- **Command-line Interface**: User-friendly interactive menu for all cafe operations

## Features

### Menu Item Inventory
- Add and manage cafe menu items (Coffee, Pastries, Sandwiches, Beverages)
- Organize items by category (Coffee, Tea, Pastry, Sandwich, Beverage, etc.)
- Real-time stock updates on order placement
- View complete menu with availability status

### Customer Management
- Register cafe customers with contact information
- Track customer purchase history and total spending
- Automatic customer registration on first order
- View all registered customers and their metrics

### Order Processing
- Create orders with automatic stock validation
- Prevent overselling with inventory checks
- Support multiple orders per customer
- Track order status

### Sales Analytics & Reporting
- Calculate total revenue from completed orders
- Analyze average order value
- View order status distribution
- Track customer spending patterns
- Generate comprehensive daily sales reports

## Project Structure

```
cafe/
├── bin/
│   └── main.dart              # Application entry point
├── lib/
│   └── src/
│       ├── constants.dart      # Application constants and messages
│       └── internal.dart       # Domain models and helper functions
├── test/
│   └── cafe_test.dart         # Unit tests for models and functions
├── pubspec.yaml               # Project configuration
└── README.md                  # This file
```

## Data Models

### MenuItem (Product)
Represents a cafe menu item:
```dart
Product(
  id: 101,
  name: 'Espresso',
  price: 3.50,
  stock: 200,
  category: 'Coffee',
  dateAdded: DateTime.now(),
)
```

### Customer
Represents a cafe customer:
```dart
Customer(
  id: 1001,
  name: 'Emma Williams',
  phone: '555-1234',
  email: 'emma.w@email.com',
  registeredDate: DateTime.now(),
  totalSpent: 125.50,
)
```

### Order
Represents a cafe order:
```dart
Order(
  id: 5001,
  customerId: 1001,
  productId: 101,
  quantity: 2,
  totalPrice: 7.00,
  status: 'Ready',
  orderDate: DateTime.now(),
)
```

## How to Run the Project Locally

### 1. Get Dependencies
First, fetch all project dependencies:

```bash
dart pub get
```

### 2. Run the Application
Execute the main application with:

```bash
dart run bin/main.dart
```

Or alternatively:

```bash
dart run
```

The application will start an interactive command-line menu where you can:
- Manage products and inventory with real-time stock updates
- Create and process customer orders
- View all placed orders with status tracking
- Register and manage customer profiles
- Generate comprehensive sales reports and analytics
- Exit the application

## How to Launch Tests Locally

### Run All Tests
Execute the complete test suite:

```bash
dart test
```

### Run Tests with Verbose Output
For detailed test execution information:

```bash
dart test -v
```

### Run Specific Test File
To run only the cafe management tests:

```bash
dart test test/cafe_test.dart
```

## Dependencies

- **lints**: ^6.0.0 - Dart linting rules for code quality
- **test**: ^1.25.6 - Testing framework for Dart

## License

This project is open source and available under the MIT License.

