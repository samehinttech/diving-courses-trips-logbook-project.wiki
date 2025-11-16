## Backend Technology
This Web application is built using Spring Boot and includes the following key dependencies:

- **Java 21**: The programming language used for backend development.
- **H2 Database**: AS file database for development and production.
- **Spring Boot**: A framework for building Java applications with ease.
- **Spring Boot Starter Web**: For building web applications, including RESTful services.
- **Spring Boot Starter Data JPA**: For database access and ORM support.
- **Spring Boot Starter Security**: For securing the application with authentication and authorization.

## Frontend Technology
- **Thymeleaf**: A modern server-side Java template engine for web and standalone environments.
- **CSS**: For styling the Web application.
- **JavaScript**: For client-side scripting and interactivity.

## Dependencies (pom.xml examples)
```xml
<!-- Spring Boot Starter Web -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- Spring Boot Starter Data JPA -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<!-- Spring Boot Starter Security -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<!-- H2 Database -->
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>

<!-- Swagger for API documentation -->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
</dependency>
````
## API Endpoints (examples)
```java
Path: /api/dive-logs
Methods: GET, POST, PUT, DELETE
Security: Requires user authentication and ownership validation

Path: /api/auth/user/register
Methods: POST

Path: /api/auth/user/login
Methods: POST
````

## Swagger
- API documentation and testing is provided via **Swagger**.  
- Access the Swagger UI at:  
  `http://localhost:8080/swagger-ui.html` (for local testing).  

## Notes
- All backend endpoints require authentication unless explicitly stated.  
- Ensure that API consumers provide valid JSON requests when creating or updating resources.  
- For local development, H2 is used as an in-memory/file database; in production, you may switch to a more robust DB.

