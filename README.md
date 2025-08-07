# Application Manager

Content-based Duplicate Application Manager - IBM Hackathon Project

## Description

This application is a Spring Boot web application that helps manage and detect duplicate files based on content analysis. It provides features for scanning directories, categorizing files, and detecting duplicates using various algorithms.

## Features

- User authentication and registration
- File scanning and analysis
- Duplicate detection using hash comparison
- File categorization based on rules
- Web interface for easy management

## Technologies Used

- Java 17
- Spring Boot 3.2.5
- Spring Security
- Spring Data JPA
- Spring Data MongoDB
- Thymeleaf
- H2 Database
- MongoDB Atlas

## Deployment to Render.com

### Prerequisites

1. A [Render.com](https://render.com/) account
2. A MongoDB Atlas account (or any MongoDB provider)

### Steps to Deploy

1. **Fork or Clone the Repository**

2. **Create a New Web Service on Render.com**
   - Go to your Render dashboard and click "New +" > "Web Service"
   - Connect your GitHub repository
   - Configure the service:
     - Name: `appmanager` (or your preferred name)
     - Environment: `Java`
     - Build Command: `mvn clean package -DskipTests`
     - Start Command: `java -jar target/appmanager-0.0.1-SNAPSHOT.jar`

3. **Set Environment Variables**
   - SPRING_PROFILES_ACTIVE: `prod`
   - SPRING_DATA_MONGODB_URI: Your MongoDB connection string
   - SPRING_DATA_MONGODB_DATABASE: `appsense_users` (or your preferred database name)
   - ADMIN_USERNAME: Your admin username
   - ADMIN_PASSWORD: Your admin password
   - JAVA_OPTS: `-Xmx512m -Xms256m`

4. **Deploy the Service**
   - Click "Create Web Service"
   - Render will automatically build and deploy your application

5. **Access Your Application**
   - Once deployment is complete, you can access your application at the URL provided by Render

### Alternative Deployment Using render.yaml

This repository includes a `render.yaml` file that can be used for Blueprint deployments:

1. Fork this repository to your GitHub account
2. In your Render dashboard, click "New +" > "Blueprint"
3. Connect your GitHub repository
4. Render will automatically detect the `render.yaml` file and configure the services
5. Update the environment variables as needed
6. Deploy the Blueprint

## Local Development

### Prerequisites

- Java 17 or higher
- Maven
- MongoDB (local or Atlas)

### Running Locally

1. Clone the repository
2. Configure MongoDB connection in `application.properties`
3. Run the application:
   ```
   mvn spring-boot:run
   ```
4. Access the application at http://localhost:8080

## License

This project is licensed under the MIT License - see the LICENSE file for details.