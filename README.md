# 🏥 Hospital Management System

A backend-focused **Hospital Management System** built with **Spring Boot REST APIs** to streamline healthcare operations.

The application provides APIs for managing people, hospitals and branches, patient encounters, medication orders, and medication items.

---

## ✨ Features

- **Person Management** – Manage patients, doctors, and staff records.
- **Hospital & Branch Management** – Handle hospitals and their branches.
- **Encounter Management** – Track admissions, consultations, and patient stays.
- **Medication Orders** – Create and manage prescriptions.
- **Medication Item Tracking** – Maintain medicine details associated with medication orders.

---

## 🛠️ Tech Stack

- **Language:** Java 17
- **Framework:** Spring Boot 2.7.14
- **Database:** MySQL
- **Data Access:** Spring Data JPA + Hibernate
- **Query Language:** JPQL
- **Validation:** Spring Boot Validation
- **API Documentation:** Swagger UI
- **Build Tool:** Maven
- **Code Simplification:** Lombok
- **API Testing:** Postman

The Java version and Spring Boot version above match the versions configured in `pom.xml`. fileciteturn0file0

---

## 🏗️ Architecture

The project follows a layered **MVC-style Spring Boot architecture**:

```text
Client / Postman / Swagger UI
            |
            v
      REST Controllers
            |
            v
        Service Layer
            |
            v
      Repository Layer
            |
            v
         MySQL DB
```

Typical responsibilities are:

- **Controller:** Exposes REST endpoints and handles HTTP requests.
- **Service:** Contains application/business logic.
- **Repository:** Handles persistence using Spring Data JPA.
- **Entity/Model:** Represents the hospital management domain objects.

---

## ✅ Prerequisites

Install the following before running the project:

- **Java JDK 17**
- **MySQL 8.x** (or a compatible MySQL server)
- **Maven** (optional because the repository includes Maven Wrapper scripts)
- **Git**

Verify Java:

```bash
java -version
```

Verify Maven when using a system installation:

```bash
mvn -version
```

---

## 🚀 Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/prachi911/Hospital_Management_springboot.git
cd Hospital_Management_springboot
```

### 2. Create the MySQL database

Open MySQL and create a database for the application:

```sql
CREATE DATABASE hospitalmanagement;
```

You can choose another database name, but make sure the application configuration uses the same name.

### 3. Configure MySQL connection

Configure the application's Spring datasource properties with your local MySQL credentials.

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/hospitalmanagement
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
```

> **Important:** Do not commit real database passwords or other secrets to GitHub. Use environment variables or a local, ignored configuration file for credentials.

If the repository's current application configuration uses different property names or database settings, keep those existing names and values and update only the credentials/database name as required.

### 4. Build the project

Using Maven Wrapper on Windows:

```bash
mvnw.cmd clean install
```

Using Maven Wrapper on Linux/macOS:

```bash
./mvnw clean install
```

Or, when Maven is installed globally:

```bash
mvn clean install
```

### 5. Run the application

Windows:

```bash
mvnw.cmd spring-boot:run
```

Linux/macOS:

```bash
./mvnw spring-boot:run
```

Or with Maven:

```bash
mvn spring-boot:run
```

The project uses the Spring Boot Maven plugin and includes Maven Wrapper scripts in the repository. fileciteturn0file0

---

## 🔌 API Documentation

The project includes **Springfox Swagger 2.9.2** and Swagger UI dependencies. fileciteturn0file0

After starting the application, Swagger UI is typically available at:

```text
http://localhost:8080/swagger-ui/
```

If your local Springfox setup exposes the UI under the legacy path, try:

```text
http://localhost:8080/swagger-ui.html
```

Use Swagger UI to explore and test the available REST endpoints without manually constructing requests.

---

## 🧪 API Testing with Postman

You can also test the REST APIs using Postman.

Typical workflow:

1. Start the Spring Boot application.
2. Open Postman.
3. Send requests to `http://localhost:8080` using the endpoint paths defined by the controllers.
4. Verify request bodies, HTTP status codes, and response payloads.

---

## 📂 Project Structure

A typical Spring Boot structure for this project is:

```text
Hospital_Management_springboot/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── ...
│   │   └── resources/
│   │       └── ...
│   └── test/
├── pom.xml
├── mvnw
├── mvnw.cmd
├── HELP.md
└── README.md
```

The exact package and class names should be reviewed in the source tree when extending the application.

---

## 🗄️ Database

The application uses **MySQL** with **Spring Data JPA/Hibernate** for persistence.

Before starting the application, ensure that:

- MySQL is running.
- The configured database exists.
- The configured username has permission to access the database.
- The JDBC URL points to the correct host and port.

---

## 🧰 Development Tools

The project can be developed using any Java IDE. **Eclipse** was used during development, but IntelliJ IDEA or VS Code with Java/Spring support can also be used.

Useful tools:

- **Eclipse / IntelliJ IDEA** – Development
- **Maven** – Build and dependency management
- **MySQL** – Database
- **Swagger UI** – API exploration
- **Postman** – API testing
- **Git/GitHub** – Version control

---

## 🐛 Troubleshooting

### MySQL connection error

Check that MySQL is running and that the datasource URL, username, password, database name, host, and port are correct.

### Java version error

This project is configured for **Java 17**. Check your installed version with:

```bash
java -version
```

### Maven command not found

Use the Maven Wrapper included in the repository instead:

```bash
# Windows
mvnw.cmd spring-boot:run

# Linux/macOS
./mvnw spring-boot:run
```

### Swagger UI not opening

Make sure the application starts successfully first, then try:

```text
http://localhost:8080/swagger-ui/
```

or:

```text
http://localhost:8080/swagger-ui.html
```

---

## 📌 Notes

- Do not store production credentials in source control.
- Update the README configuration examples when the datasource configuration changes.
- The project currently uses Springfox Swagger 2.9.2 as defined in `pom.xml`. fileciteturn0file0

---

## 📄 License

This project is available for educational and development purposes.
