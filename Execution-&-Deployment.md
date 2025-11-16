## Execution
### Local Setup
1- Clone the repository:
```bash
git clone https://github.com/samehinttech/diving-courses-trips-logbook-project.git
```
2- Add your own credentials to the `application.properties` file if needed.
3- Navigate to the project directory:
```bash
cd diving-courses-trips-logbook-project
```
4- Build the project using Maven:
```bash
mvn clean install
```
5- Run the application:
```bash
mvn spring-boot:run
```
6- Access the application in your web browser `http://localhost:8080`.
7- Swagger UI for API testing, visit `http://localhost:8080/swagger-ui.html`.



## Deployment to a PaaS
The application has been successfully deployed to [Render](https://render.com/), though, with some limitations and challenges encountered during the deployment process.

**Successfully Deployed**:
- Application builds and starts correctly on Render
- Basic Web server functionality is working
- Database connections are established

**Challenges**:
- Some features are not working as intended in the production environment
- Potential CORS configuration issues affecting frontend functionality
- Database persistence limitations with an H2 file database
- Static resource serving may have path resolution issues

- **WEBSITE URL**: [OceanDive on Render](https://oceandive.onrender.com/) (Note: May experience cold start delays on free tier)

- **Deployment Details**:
    - **Service Type**: Web Service
    - **Environment**: Java
    - **Build Command**: `mvn clean install`
    - **Start Command**: `java -jar target/*.jar`
    - **Port**: 8080 (fixed port)
    - **Health Check Path**: `api/actuator/health` or `api/health`
  
- **Deployment configuration** `Dockerfile` (Optional):

```docker
# Build stage
FROM maven:3.9.9-eclipse-temurin-21 AS build

WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src
RUN mvn clean package -DskipTests

# Runtime stage
FROM eclipse-temurin:21

WORKDIR /app

# Install curl for health checks
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*

# Copy JAR
COPY --from=build /app/target/*.jar app.jar

# Create upload directory
RUN mkdir -p /app/uploads

# Expose port 8080 (your fixed port)
EXPOSE 8080

# Health check on port 8080 - try actuator endpoint
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8080/actuator/health || curl -f http://localhost:8080/ || exit 1

# Start application
ENTRYPOINT ["java", "-jar", "app.jar"]
```