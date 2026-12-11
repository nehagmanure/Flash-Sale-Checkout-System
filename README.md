# Flash-Sale-Checkout-System
A Python-based Flash Sale Checkout System that manages customer orders, limited product inventory, and checkout requests using Data Structures, Algorithms, OOP, SQLite, and Operating System concepts such as multithreading and synchronization.
 
# Flash Sale Checkout System

## 1. Project Overview

The **Flash Sale Checkout System** is a Python-based application designed to manage customer purchases during limited-time sales events. During flash sales, many customers may try to purchase the same product at the same time, even when only a few items are available.

This project simulates that situation by managing customer checkout requests, maintaining product inventory, processing orders, and preventing products from being oversold.

The system uses **Data Structures, Algorithms, Object-Oriented Programming (OOP), DBMS, and Operating System concepts** to demonstrate how a basic e-commerce checkout process works.

## 2. Objectives

- Manage product details, prices, discounts, and available stock.
- Register customers and accept checkout requests.
- Process customer requests using a FIFO queue.
- Prevent overselling through thread synchronization.
- Allow customers to cancel their most recent order.
- Search and sort products using different algorithms.
- Store customer, product, order, and transaction details in an SQLite database.
- Generate a sales report.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| SQLite | Storing customer, product, order, and transaction details |
| Threading | Simulating concurrent checkout requests |
| OOP | Organising the system into reusable classes |
| Python Collections | Implementing queue and stack operations |

## 4. Concepts Implemented

### A. Data Structures

- **Queue:** Processes checkout requests in First In, First Out (FIFO) order.
- **Stack:** Stores order IDs and supports Last In, First Out (LIFO) order cancellation.
- **Dictionary:** Helps manage product and request information.
- **List:** Stores and handles collections of records.

### B. Algorithms

- **Linear Search:** Searches for a product by its name.
- **Binary Search:** Searches for a product using its ID after sorting the products by ID.
- **Bubble Sort:** Sorts products based on their prices.

### C. Database Management System (DBMS)

SQLite is used to store and manage application data.

The database contains tables for:
- Customers
- Products
- Orders
- Transactions

SQL operations such as INSERT, SELECT, UPDATE, JOIN, and aggregate functions are used to manage and retrieve information.

### D. Operating System Concepts

- **Multithreading:** Allows multiple checkout requests to be simulated using separate threads.
- **Synchronization:** A thread lock protects inventory updates so that two threads cannot simultaneously modify the same stock during the critical section.

### E. Object-Oriented Programming

The project uses:
- **Encapsulation:** Keeps product price information inside the Product class.
- **Inheritance:** The FlashSaleProduct class inherits properties and methods from Product.
- **Polymorphism:** The FlashSaleProduct class overrides the price calculation method.
- **Abstraction:** An abstract Payment class defines a common payment method for different payment types.

## 5. Main Features

1. Display available products and their stock.
2. Add new products.
3. Register customers.
4. Add customer requests to the checkout queue.
5. Process checkout requests in FIFO order.
6. Simulate concurrent checkout requests.
7. Update inventory after successful purchases.
8. Cancel the most recent order.
9. Search for products by name or ID.
10. Sort products by price.
11. Generate a sales report.

## 6. How to Run the Project

**Requirements:**
- Python 3
- SQLite (included with Python through the `sqlite3` module)

**Steps:**

1. Download or clone the repository.
2. Open the project folder in a terminal.
3. Run the Python program:

```bash
python flash_sale.py
```

4. Follow the menu displayed in the terminal to use the system.

The SQLite database is created automatically when the program runs for the first time.

## 7. Learning Outcomes

Through this project, we understand how data structures and algorithms can be applied to a real-world checkout scenario. It also demonstrates how databases manage transaction records and how multithreading with synchronization helps protect shared inventory.

## 8. Conclusion

The Flash Sale Checkout System demonstrates a simplified e-commerce checkout workflow. By combining Python, DSA, OOP, SQLite, and operating system concepts, the project provides practical experience in managing orders, inventory, and concurrent customer requests.

**Note:** This is an educational simulation. Payments are not processed through a real payment gateway.
