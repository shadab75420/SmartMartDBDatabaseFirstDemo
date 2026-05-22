# SmartMartDB Database First Demo

## Project Overview

SmartMartDB Database First Demo is an ASP.NET Core MVC application developed using the Database First Approach with Entity Framework Core and SQL Server. The project demonstrates CRUD (Create, Read, Update, Delete) operations for managing products in a SmartMart database.

---

# Technologies Used

- ASP.NET Core MVC
- C#
- Entity Framework Core
- SQL Server
- Bootstrap
- Visual Studio

---

# Features

- Product Management System
- Database First Approach
- CRUD Operations
- SQL Server Integration
- Entity Framework Core ORM
- MVC Architecture
- Responsive User Interface

---

# Project Structure

```text
SmartMartDBDatabaseFirstDemo
│
├── Controllers
│   ├── HomeController.cs
│   └── ProductsController.cs
│
├── Models
│   ├── Product.cs
│   └── SmartMartDbContext.cs
│
├── Views
├── wwwroot
├── appsettings.json
├── Program.cs
└── databsefirstDemo.sql
```

---

# Database Information

## Database Name

```sql
SmartMartDB
```

## Main Table

```sql
Products
```

## Product Table Columns

| Column Name | Data Type |
|-------------|------------|
| ProductId   | int |
| ProductName | varchar |
| Price       | decimal |
| Quantity    | int |

---

# How Database First Approach Works

1. Create database and tables in SQL Server.
2. Use Entity Framework Core Scaffold command.
3. Generate DbContext and Model classes automatically.
4. Use generated models in the MVC application.
5. Perform database operations using Entity Framework Core.

---

# Prerequisites

Before running the project, install the following:

- Visual Studio 2022
- SQL Server
- .NET SDK
- Entity Framework Core Packages

---

# Required NuGet Packages

Install the following packages using Package Manager Console:

```powershell
Microsoft.EntityFrameworkCore
Microsoft.EntityFrameworkCore.SqlServer
Microsoft.EntityFrameworkCore.Tools
Microsoft.VisualStudio.Web.CodeGeneration.Design
```

---

# Database Setup

## Create Database

```sql
CREATE DATABASE SmartMartDB;
```

## Use Database

```sql
USE SmartMartDB;
```

## Create Products Table

```sql
CREATE TABLE Products
(
    ProductId INT PRIMARY KEY IDENTITY(1,1),
    ProductName VARCHAR(100),
    Price DECIMAL(10,2),
    Quantity INT
);
```

---

# Scaffold Database

Run the following command in Package Manager Console:

```powershell
Scaffold-DbContext "Server=YOUR_SERVER_NAME;Database=SmartMartDB;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models
```

---

# Configure Connection String

Add the connection string inside `appsettings.json`.

Example:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=YOUR_SERVER_NAME;Database=SmartMartDB;Trusted_Connection=True;TrustServerCertificate=True;"
}
```

---

# Run the Project

1. Open the project in Visual Studio.
2. Restore NuGet packages.
3. Build the solution.
4. Run the application.
5. Open the browser and access the application.

---

# CRUD Operations Included

- Create Product
- View Product List
- Edit Product
- Delete Product
- Display Product Details

---

# MVC Architecture

## Model
Handles database entities and business logic.

## View
Displays the user interface.

## Controller
Handles requests and controls application flow.

---

# Advantages of Database First Approach

- Faster development for existing databases
- Automatic model generation
- Reduces manual coding
- Easy database integration
- Suitable for database-driven applications

---

# Future Improvements

- Add Authentication and Authorization
- Add Search Functionality
- Add Pagination
- Improve User Interface
- Add API Integration
- Add Validation Features

---

# Conclusion

This project demonstrates how to build an ASP.NET Core MVC application using the Database First Approach with Entity Framework Core and SQL Server. It provides practical understanding of database connectivity, model generation, and CRUD operations using MVC architecture.
