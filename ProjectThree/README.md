# Warehouse Inventory Management System

A robust Android application designed for real-time warehouse inventory tracking, user management, and automated low-stock notifications. This project was developed as part of the CS 360 course at Southern New Hampshire University.

## 🚀 Features

### Inventory Management
*   **Real-time Tracking**: Add, update, and delete inventory items with ease.
*   **Detailed Logging**: Automatic logging of all inventory changes (additions, deletions, and adjustments) including the user responsible and timestamps.
*   **Inventory Reports**: Generate comprehensive logs showing the history of items in the warehouse.

### User & Security
*   **Role-Based Access Control (RBAC)**: Supports three distinct user roles:
    *   **Administrator**: Full system access, including user management and password resets.
    *   **Manager**: Can view reports and delete items.
    *   **Standard User**: Can view inventory and adjust stock levels.
*   **Secure Authentication**: PIN-based login system with session persistence (except for administrative accounts).

### Notifications & Alerts
*   **SMS Low-Stock Alerts**: Automated SMS notifications sent to a designated number when inventory levels drop below a critical threshold (5 units).
*   **Permission Management**: Integrated system for checking and requesting necessary telephony permissions.

## 🛠 Tech Stack

*   **Language**: Java / Kotlin
*   **Local Database**: SQLite (managed via custom `DatabaseHelper`)
*   **UI Components**: Material Design 3, CoordinatorLayout, ConstraintLayout, RecyclerView
*   **Architecture**: Model-View-Controller (MVC)
*   **Theme**: Support for Light and Dark modes with custom theme attributes (`attrs.xml`)

## 📦 Database Schema

The application utilizes a local SQLite database (`warehouse.db`) with three primary tables:

1.  **Users**: Stores user credentials, profile information, and roles.
2.  **Inventory**: Stores item details, including name, quantity, and descriptions.
3.  **Inventory Logs**: Maintains an audit trail of all transactions and adjustments.

## ⚙️ Setup & Installation

1.  Clone the repository to your local machine.
2.  Open the project in **Android Studio**.
3.  Wait for the Gradle sync to complete.
4.  Run the application on an emulator or a physical device with telephony support.

**Note**: The first time the app runs, it will automatically create a default administrator account:
*   **Username**: `admin`
*   **PIN**: `1111`

## 👤 Author

Developed by **Danny Newkirk**  
Southern New Hampshire University  
CS 360 - Mobile Architecture & Programming

---

*This project was developed for educational purposes as part of the SNHU CS 360 curriculum.*
