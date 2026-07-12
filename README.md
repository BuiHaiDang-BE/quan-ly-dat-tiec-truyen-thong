# 🍱 Traditional Feast Booking Management

A Java Console Application designed to manage traditional feast bookings. The system is built using **Core Java** and strictly follows the **MVC (Model-View-Controller)** architecture to ensure clean code separation, scalability, and maintainability.

## 🚀 Features

- **Customer Management:** Add, update, and validate customer information.
- **Menu Management:** Load and view traditional set menus available for booking.
- **Order Management:** Create new feast orders, process user inputs, and manage order statuses.
- **Data Persistence:** Automatically save and load application data using Java File I/O (`.dat` for object serialization and `.csv` for tabular data).
- **Data Validation:** Strict input validation to prevent system crashes and ensure data integrity.

## 🛠️ Technologies & Architecture

- **Language:** Java (JDK 8 or higher)
- **Architecture:** MVC (Model - View - Controller)
- **Data Storage:** File I/O (`customers.dat`, `feast_order_service.dat`, `feastmenu.csv`)
- **IDE Supported:** IntelliJ IDEA, Eclipse, NetBeans

## 📂 Project Structure

```text
quan-ly-dat-tiec-truyen-thong/
├── src/
│   ├── controller/      # Handles user requests and connects View with Model (customerController, menuController, orderController)
│   ├── model/           # Business logic, entities, and File I/O operations (customer, order, setMenu, fileHandler)
│   │   └── valid/       # Input validation logic (customerValid)
│   └── view/            # Console UI for user interaction (Main, consoleView)
├── feastmenu/           # Contains CSV files for menu data
└── *.dat                # Serialized data files for customers and orders
