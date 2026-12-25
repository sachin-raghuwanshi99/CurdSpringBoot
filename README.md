# Student CRUD Application

A Student Management CRUD application built using Spring Boot and MySQL. This project demonstrates a layered architecture and RESTful API development.

## Tech Stack

- Java
- Spring Boot
- Spring Data JPA
- MySQL
- Maven

## Project Structure

- **Controller:** Handles HTTP requests.
- **Entity:** Defines the Student data model.
- **Repository:** Manages database interactions.
- **Service:** Contains business logic.

## Database Configuration

This application uses MySQL for data persistence.

Database credentials are managed through environment variables to keep sensitive information out of version control.

1. Create a `.env` file in the project root.
2. Configure your database credentials using `.env.example`.
3. Make sure your MySQL database is running before starting the application.

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/sachin-raghuwanshi99/CurdSpringBoot
   ```

2. Navigate to the project directory.

3. Configure your `.env` file.

4. Run the application using IntelliJ IDEA or Maven:

   ```bash
   ./mvnw spring-boot:run
   ```

   On Windows:

   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

## Features

- Student management
- CRUD operations
- MySQL database integration
- Layered application architecture

## Security

Actual database credentials are stored locally in `.env`, which is excluded from Git using `.gitignore`.