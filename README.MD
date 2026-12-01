# Sales System - ASP.NET Core MVC and Entity Framework Core

The application is a guided learning project based on the course
exercises and concepts.

The project applies C# and Object-Oriented Programming concepts to the
development of a web application using ASP.NET Core MVC, Entity
Framework Core, and MySQL.

## About the Project

The Sales System is a web application designed to manage sales-related
information. It allows users to manage departments and sellers, as well
as search for sales records using different search methods.

The main goal of this project was to gain practical experience with
ASP.NET Core MVC architecture, database integration, and the development
of CRUD operations.

### Features

-   **Department Management:** Create, list, edit, view, and delete
    departments.
-   **Seller Management:** Manage sellers and their relationships with
    departments.
-   **Sales Records:** View sales records associated with sellers.
-   **Simple Search:** Search for sales records by date.
-   **Grouping Search:** Search and group sales records by date.

## Technologies

-   **C#** - Main programming language.
-   **.NET 10** - Application development platform.
-   **ASP.NET Core MVC** - Web application framework.
-   **Entity Framework Core 10** - Object-Relational Mapper (ORM).
-   **MySQL** - Relational database.
-   **Razor Views** - Dynamic web page rendering.
-   **HTML, CSS and JavaScript** - Front-end development.

## Project Structure

The application follows the Model-View-Controller (MVC) architectural
pattern.

-   **Models:** Represent the application's domain entities and data
    structures.
-   **Views:** Handle the presentation layer and user interface.
-   **Controllers:** Process user requests and coordinate application
    operations.
-   **Services:** Contain business logic and database operations.
-   **Data:** Contains the Entity Framework database context and related
    components.

## How to Run

### Prerequisites

Before running the application, make sure you have installed:

-   [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
-   [MySQL Server](https://dev.mysql.com/downloads/mysql/)

### 1. Clone the Repository

``` bash
git clone https://github.com/RenanTelini/Sales-System-ASP-.NET-Core-and-Entity-Framework-in-CSharp.git
```

### 2. Navigate to the Application Directory

``` bash
cd Sales-System-ASP-.NET-Core-and-Entity-Framework-in-CSharp/SalesWebMVC/SalesWebMVC
```

### 3. Configure the Database

Make sure your MySQL server is running and create a database named
`saleswebmvcappdb`.

The application uses .NET User Secrets to store the database connection
string during local development, keeping sensitive information out of
the source code.

Configure your connection string using the following command:

``` bash
dotnet user-secrets set "ConnectionStrings:SalesWebMVCContext" "server=localhost;port=3306;database=saleswebmvcappdb;user=YOUR_USER;password=YOUR_PASSWORD"
```

Replace `YOUR_USER` and `YOUR_PASSWORD` with your MySQL credentials.

### 4. Install Entity Framework Core Tools

If you do not already have the EF Core command-line tools installed,
run:

``` bash
dotnet tool install --global dotnet-ef --version 10.0.15
```

### 5. Restore Dependencies

``` bash
dotnet restore
```

### 6. Apply Database Migrations

Run the following command to create or update the database schema:

``` bash
dotnet ef database update
```

### 7. Run the Application

``` bash
dotnet run
```

Once the application starts, open the local URL displayed in the
terminal, usually:

``` text
https://localhost:5001
```

The actual URL may differ depending on your local configuration.

## Learning Objectives

This project provided practical experience with:

-   Applying Object-Oriented Programming concepts in a real application.
-   Understanding the ASP.NET Core MVC architecture.
-   Working with Controllers, Views, Models, and ViewModels.
-   Implementing CRUD operations.
-   Integrating Entity Framework Core with MySQL.
-   Managing database relationships and migrations.
-   Using Dependency Injection.
-   Implementing asynchronous operations with `async` and `await`.
-   Handling exceptions and data validation.
-   Implementing database queries and search operations.

## Acknowledgements

This project was developed as part of the course: [C# COMPLETO - Programação Orientada a Objetos + Projetos](https://www.udemy.com/course/programacao-orientada-a-objetos-csharp/)

Instructor: **Nelio Alves**.

This is a guided project designed to apply C# concepts, techniques, and functions covered throughout the course.