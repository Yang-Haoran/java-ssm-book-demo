# SSM Book Management Demo

This is a small Java Web learning project built with the classic SSM stack: Spring, Spring MVC, and MyBatis. I use it to practice backend development basics while preparing for an IT Ausbildung in Germany.

## Features

- List all books
- Add a new book
- Update book information
- Delete a book
- Connect the web layer, service layer, DAO layer, and MySQL database

## Technologies

- Java 8
- Maven
- Spring MVC
- Spring JDBC
- MyBatis
- MySQL
- JSP / JSTL
- Tomcat

## Project Structure

- `src/main/java/com/yang/controller`: Spring MVC controllers
- `src/main/java/com/yang/service`: service layer
- `src/main/java/com/yang/dao`: MyBatis mapper interfaces and XML
- `src/main/java/com/yang/pojo`: Java model classes
- `src/main/resources`: Spring, MyBatis, and database configuration
- `web/WEB-INF/jsp`: JSP views

## Database

The project expects a local MySQL database named `ssmbuild` and a `books` table. Database connection settings are stored in:

```text
src/main/resources/database.properties
```

Update the username and password for your own local environment before running the project.

## Why This Project Matters

Although the SSM stack is older than modern Spring Boot applications, it is useful for understanding how Java web applications are structured:

- MVC request flow
- dependency injection
- database mapping
- layered backend design
- basic CRUD operations

These are important foundations for Ausbildung-level software development.
