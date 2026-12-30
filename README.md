# Product Management

A small Spring Boot web application for account registration and login, with a dashboard for viewing and adding products. Product and user records are persisted in MySQL.

## Features

- Register and log in with an application account
- View the product inventory after logging in
- Add products with a name, category, price, and quantity
- Log out and invalidate the current session

## Technology

- Java 17+
- Spring Boot 4.2.1
- Spring MVC and Thymeleaf
- Spring Data JPA / Hibernate
- MySQL
- Maven (Maven Wrapper included)

## Prerequisites

- JDK 17 or newer
- MySQL Server

The application connects to a local MySQL server and creates the `product_db` database if it does not already exist. The MySQL account needs permission to create/use that database.

## Configure and run

1. Start MySQL.
2. Set the database account in the environment. For PowerShell, for example:

   ```powershell
   $env:DB_USERNAME = "root"
   $env:DB_PASSWORD = "your-local-mysql-password"
   ```

   `DB_USERNAME` defaults to `root`; `DB_PASSWORD` defaults to an empty value. Set values appropriate for your local MySQL installation. Do not commit credentials.

3. From the project directory, start the application:

   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

4. Open [http://localhost:8090](http://localhost:8090), register an account, and sign in.

The application listens on port `8090` by default. Database connection settings and the port can be overridden with Spring Boot configuration/environment variables.

## Build and test

```powershell
.\mvnw.cmd test
.\mvnw.cmd package
```

## Project layout

```text
src/main/java/com/product/
  controller/   Web request handlers
  model/        JPA entities
  repository/   Spring Data repositories
  service/      Application services
src/main/resources/
  templates/    Thymeleaf pages
  application.properties
src/test/       Automated tests
```

## Security note

This project is intended as a learning/demo application. Review authentication, password storage, validation, and deployment configuration before using it with real users or production data.
