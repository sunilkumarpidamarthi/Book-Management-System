\# 📚 Book Management System



A web-based Book Management System developed using Java and Spring Boot, with Spring Data JPA, Hibernate, Thymeleaf, and a MySQL-compatible database.



The application supports book management and personal book-list functionality. It is deployed on Render and connected to TiDB Cloud for cloud-based database persistence.



\## 🌐 Live Application



\*\*Live Demo:\*\* https://book-management-system-cyvw.onrender.com



\*\*GitHub Repository:\*\* https://github.com/sunilkumarpidamarthi/Book-Management-System



> Note: The application is hosted on Render's free service. After inactivity, the service may spin down. The first request after inactivity can take additional time to start the application.



\---



\## 📌 Table of Contents



1\. Project Overview

2\. Project Objectives

3\. Features

4\. Application Screenshots

5\. Technology Stack

6\. Application Architecture

7\. Project Structure

8\. Application Workflow

9\. Database Design

10\. Prerequisites

11\. Local Installation and Setup

12\. Application Configuration

13\. Running the Application

14\. Testing

15\. Docker Configuration

16\. Cloud Deployment Architecture

17\. Render Deployment

18\. TiDB Cloud Integration

19\. Environment Variables

20\. Troubleshooting

21\. Limitations and Future Enhancements

22\. Author



\---



\## 1. Project Overview



The Book Management System is a Java-based web application developed using the Spring Boot framework.



It provides a web interface for managing book records and maintaining a separate personal book list.



The application follows a layered architecture, separating responsibilities into:



\- Controller layer

\- Service layer

\- Repository layer

\- Entity layer

\- Presentation layer



Spring Data JPA and Hibernate handle database persistence, while Thymeleaf renders dynamic HTML pages.



\### Deployment Overview



The application was initially configured for local development using MySQL Server.



It was subsequently deployed using:



\- \*\*GitHub:\*\* Source code management

\- \*\*Docker:\*\* Application containerization

\- \*\*Render:\*\* Cloud application hosting

\- \*\*TiDB Cloud:\*\* Cloud database hosting



The deployed application connects to TiDB Cloud through a secure JDBC connection.



\---



\## 2. Project Objectives



The main objectives of this project are:



\- Develop a web-based book management application.

\- Implement CRUD operations for book records.

\- Understand the Spring Boot MVC architecture.

\- Integrate Java applications with relational databases.

\- Implement persistence using Spring Data JPA.

\- Separate application responsibilities into layers.

\- Configure database connectivity using environment variables.

\- Package the application using Docker.

\- Deploy the application to a cloud hosting platform.

\- Integrate a cloud-hosted database with a deployed application.



\---



\## 3. Features



\### 3.1 Home Page



Provides the main navigation interface for accessing the application's modules.



\### 3.2 Available Books



Displays the available book records, including their identifying information, author, and price.



Users can perform the available book-management actions through the interface.



\### 3.3 Add New Book



Provides a registration form to enter book information, including:



\- Book name

\- Author

\- Price



\### 3.4 My Books



Provides a separate personal book-list section.



Users can maintain their selected book records independently of the main available-books listing.



\### 3.5 Database Persistence



Book records are stored in the relational database using Spring Data JPA and Hibernate.



\### 3.6 Cloud Deployment



The application is publicly accessible through Render and uses TiDB Cloud as its database.



\---



\## 4. Application Screenshots



\### 4.1 Home Page



The home page provides navigation to the main application modules.



!\[Book Management System Home Page](screenshots/homepage.png)



\### 4.2 Available Books



Displays available book records with their details and associated actions.



!\[Available Books](screenshots/Available\_books.png)



\### 4.3 Add New Book



Allows users to register new books by entering the required book information.



!\[Book Registration](screenshots/Book\_Register.png)



\### 4.4 My Books



Displays the personal book-list section.



!\[My Books](screenshots/my\_books.png)



\---



\## 5. Technology Stack



| Technology | Purpose |

|---|---|

| Java 17 | Backend programming language |

| Spring Boot 3.3.1 | Application framework |

| Spring MVC | Web request handling |

| Spring Data JPA | Database persistence |

| Hibernate 6 | Object-relational mapping |

| MySQL Connector/J | JDBC connectivity |

| MySQL 8 | Local development database |

| TiDB Cloud | Cloud database |

| Thymeleaf | Server-side HTML rendering |

| HTML and CSS | Frontend presentation |

| Maven | Dependency management and build |

| Docker | Containerization |

| Render | Application hosting |

| Git | Version control |

| GitHub | Source code repository |



\---



\## 6. Application Architecture



The application follows a layered MVC architecture.



\### Architecture Diagram



```text

&#x20;             USER

&#x20;               |

&#x20;               v

&#x20;        THYMELEAF UI

&#x20;               |

&#x20;               v

&#x20;          CONTROLLER

&#x20;          (Spring MVC)

&#x20;               |

&#x20;               v

&#x20;            SERVICE

&#x20;         (Application Logic)

&#x20;               |

&#x20;               v

&#x20;           REPOSITORY

&#x20;         (Spring Data JPA)

&#x20;               |

&#x20;               v

&#x20;            HIBERNATE

&#x20;               |

&#x20;               v

&#x20;            DATABASE

&#x20;          (MySQL / TiDB)

```



\### Layer Responsibilities



\*\*Controller Layer\*\*



Handles incoming HTTP requests and coordinates communication between the presentation and service layers.



Files:



\- BookController.java

\- MyBookListController.java



\*\*Service Layer\*\*



Contains service classes that coordinate application operations.



Files:



\- BookService.java

\- MyBookListService.java



\*\*Repository Layer\*\*



Provides database access using Spring Data JPA.



Files:



\- BookRepository.java

\- MyBookRepository.java



\*\*Entity Layer\*\*



Defines Java entity classes representing the application's database records.



Files:



\- Book.java

\- MyBookList.java



\*\*Presentation Layer\*\*



Contains Thymeleaf templates used to render dynamic web pages.



\---



\## 7. Project Structure



```text

BOOK-MANAGEMENT-SYSTEM/

│

├── README.md

│

├── screenshots/

│   ├── homepage.png

│   ├── Available\_books.png

│   ├── Book\_Register.png

│   └── my\_books.png

│

└── bookstore/

&#x20;   │

&#x20;   ├── Dockerfile

&#x20;   ├── pom.xml

&#x20;   ├── mvnw

&#x20;   ├── mvnw.cmd

&#x20;   │

&#x20;   └── src/

&#x20;       │

&#x20;       ├── main/

&#x20;       │   │

&#x20;       │   ├── java/

&#x20;       │   │   └── com/bookstore/

&#x20;       │   │       │

&#x20;       │   │       ├── BookstoreApplication.java

&#x20;       │   │       │

&#x20;       │   │       ├── controller/

&#x20;       │   │       │   ├── BookController.java

&#x20;       │   │       │   └── MyBookListController.java

&#x20;       │   │       │

&#x20;       │   │       ├── entity/

&#x20;       │   │       │   ├── Book.java

&#x20;       │   │       │   └── MyBookList.java

&#x20;       │   │       │

&#x20;       │   │       ├── repository/

&#x20;       │   │       │   ├── BookRepository.java

&#x20;       │   │       │   └── MyBookRepository.java

&#x20;       │   │       │

&#x20;       │   │       └── service/

&#x20;       │   │           ├── BookService.java

&#x20;       │   │           └── MyBookListService.java

&#x20;       │   │

&#x20;       │   └── resources/

&#x20;       │       │

&#x20;       │       ├── application.properties

&#x20;       │       ├── templates/

&#x20;       │       └── static/

&#x20;       │           └── images/

&#x20;       │

&#x20;       └── test/

&#x20;           └── java/

```



\---



\## 8. Application Workflow



The general application workflow is:



1\. The user accesses the application through a web browser.

2\. The user selects an available application function.

3\. The browser sends an HTTP request to the relevant controller.

4\. The controller communicates with the service layer.

5\. The service layer calls the appropriate repository.

6\. Spring Data JPA and Hibernate execute the database operation.

7\. The result is returned to the controller.

8\. Thymeleaf renders the response as an HTML page.



\---



\## 9. Database Design



The application uses two Java entity classes:



\- `Book`

\- `MyBookList`



These entities are managed through Spring Data JPA repositories.



\### Database Information



| Setting | Local Environment | Cloud Environment |

|---|---|---|

| Database | MySQL | TiDB Cloud |

| Database Name | bookmanagement | bookmanagement |

| Connection Port | 3306 | 4000 |

| Connectivity | Local JDBC | Secure JDBC |



\### Create Database



Execute the following SQL statement before starting the application:



```sql

CREATE DATABASE bookmanagement;

```



Select the database:



```sql

USE bookmanagement;

```



\### Hibernate Schema Configuration



The application uses:



```properties

spring.jpa.hibernate.ddl-auto=update

```



This allows Hibernate to update the database schema based on the mapped entity classes.



The exact table names, columns, and relationships depend on the entity mappings.



\---



\## 10. Prerequisites



Install the following software for local development:



| Software | Requirement |

|---|---|

| Java JDK | 17 |

| Maven | 3.x |

| MySQL Server | 8.x |

| Git | Latest stable version |

| IDE | IntelliJ IDEA, Eclipse, or VS Code |

| Docker | For container-based deployment |



Verify Java:



```powershell

java -version

```



Verify Maven:



```powershell

mvn -version

```



Verify Git:



```powershell

git --version

```



\---



\## 11. Local Installation and Setup



\### Step 1: Clone the Repository



```bash

git clone https://github.com/sunilkumarpidamarthi/Book-Management-System.git

```



\### Step 2: Navigate to the Application Directory



```bash

cd Book-Management-System/bookstore

```



\### Step 3: Create the Database



Open MySQL and execute:



```sql

CREATE DATABASE bookmanagement;

```



\### Step 4: Configure Environment Variables



For Windows PowerShell:



```powershell

$env:DB\_URL="jdbc:mysql://localhost:3306/bookmanagement"

$env:DB\_USERNAME="root"

$env:DB\_PASSWORD="YOUR\_MYSQL\_PASSWORD"

```



Replace the password placeholder with your local MySQL password.



\### Step 5: Build the Application



Using Maven Wrapper:



```powershell

.\\mvnw.cmd clean package

```



Alternatively:



```bash

mvn clean package

```



\---



\## 12. Application Configuration



The application's `application.properties` file uses environment-based configuration.



```properties

spring.application.name=bookstore



server.port=${PORT:8084}



spring.datasource.url=${DB\_URL:jdbc:mysql://localhost:3306/bookmanagement}

spring.datasource.username=${DB\_USERNAME:root}

spring.datasource.password=${DB\_PASSWORD}



spring.jpa.show-sql=true

spring.jpa.generate-ddl=true

spring.jpa.hibernate.ddl-auto=update

```



\### Configuration Explanation



| Property | Description |

|---|---|

| `spring.application.name` | Application name |

| `server.port` | Uses hosting platform port or local default 8084 |

| `spring.datasource.url` | Database JDBC URL |

| `spring.datasource.username` | Database username |

| `spring.datasource.password` | Database password |

| `spring.jpa.show-sql` | Displays SQL statements in application logs |

| `spring.jpa.generate-ddl` | Enables DDL generation |

| `spring.jpa.hibernate.ddl-auto` | Updates mapped database schema |



Environment variables allow the application to use different database settings for local and cloud environments without modifying the source code.



\---



\## 13. Running the Application



Run the application using Maven Wrapper:



```powershell

.\\mvnw.cmd spring-boot:run

```



The application uses port 8084 by default when the `PORT` environment variable is not supplied.



Open the following URL:



```text

http://localhost:8084

```



\---



\## 14. Application Testing



The application should be tested for the following functionality:



\- \[ ] Application starts successfully.

\- \[ ] Home page loads.

\- \[ ] Available books page displays records.

\- \[ ] New book records can be registered.

\- \[ ] Existing book information can be updated.

\- \[ ] Book records can be deleted.

\- \[ ] My Books functionality works.

\- \[ ] Database records persist after application restart.



\### Database Verification



To inspect available tables:



```sql

SHOW TABLES;

```



To inspect records, use the actual table names shown by the database:



```sql

SELECT \* FROM your\_table\_name;

```



\---



\## 15. Docker Configuration



The project uses a multi-stage Dockerfile to build and run the Spring Boot application.



\### Dockerfile



```dockerfile

\# Stage 1: Build the Spring Boot application

FROM maven:3.9.9-eclipse-temurin-17 AS build



WORKDIR /app



COPY pom.xml .

COPY src ./src



RUN mvn clean package -DskipTests



\# Stage 2: Run the application

FROM eclipse-temurin:17-jre



WORKDIR /app



COPY --from=build /app/target/bookstore-0.0.1-SNAPSHOT.jar app.jar



EXPOSE 8080



ENTRYPOINT \["java", "-jar", "app.jar"]

```



\### Docker Build Process



\*\*Build Stage\*\*



\- Uses Maven and Java 17.

\- Copies the project source files.

\- Resolves project dependencies.

\- Builds the executable Spring Boot JAR.



\*\*Runtime Stage\*\*



\- Uses the Java 17 runtime image.

\- Copies the generated JAR.

\- Starts the application using the Java command.



The multi-stage approach keeps the final runtime image separate from the Maven build environment.



\---



\## 16. Cloud Deployment Architecture



The application uses GitHub, Render, Docker, and TiDB Cloud.



\### Deployment Flow



```text

&#x20;            USER

&#x20;              |

&#x20;              v

&#x20;         WEB BROWSER

&#x20;              |

&#x20;              v

&#x20;         RENDER URL

&#x20;              |

&#x20;              v

&#x20;        RENDER SERVICE

&#x20;              |

&#x20;              v

&#x20;         DOCKER IMAGE

&#x20;              |

&#x20;              v

&#x20;      SPRING BOOT APPLICATION

&#x20;              |

&#x20;              v

&#x20;          JDBC / TLS

&#x20;              |

&#x20;              v

&#x20;          TIDB CLOUD

&#x20;              |

&#x20;              v

&#x20;        bookmanagement

```



\### Cloud Platform Responsibilities



| Platform | Responsibility |

|---|---|

| GitHub | Source code storage |

| Docker | Application packaging |

| Render | Application hosting |

| TiDB Cloud | Cloud database hosting |



\---



\## 17. Render Deployment



\### Step 1: Push the Source Code



Ensure the project and Dockerfile are pushed to the GitHub repository.



\### Step 2: Create a Web Service



1\. Log in to Render.

2\. Select New → Web Service.

3\. Connect your GitHub account.

4\. Select the Book-Management-System repository.



\### Step 3: Configure Deployment



| Setting | Value |

|---|---|

| Service Name | Book-Management-System |

| Runtime | Docker |

| Branch | main |

| Region | Singapore |

| Root Directory | bookstore |

| Docker Build Context | `.` |

| Dockerfile Path | Dockerfile |

| Compute Plan | Free |



\### Step 4: Add Environment Variables



Configure the following variables in Render:



| Key | Purpose |

|---|---|

| `DB\_URL` | TiDB JDBC connection URL |

| `DB\_USERNAME` | TiDB-generated username |

| `DB\_PASSWORD` | TiDB-generated password |



\### Step 5: Deploy



Select \*\*Deploy Web Service\*\*.



Render builds the Docker image, packages the Spring Boot application, and starts the application container.



\### Step 6: Verify Deployment



Check the Render logs for successful application startup.



The public application URL is:



https://book-management-system-cyvw.onrender.com



\---



\## 18. TiDB Cloud Integration



TiDB Cloud provides the cloud-hosted database used by the deployed application.



The application connects to TiDB using MySQL Connector/J and a secure JDBC connection.



\### Database Connection Information



| Setting | Value |

|---|---|

| Database Provider | TiDB Cloud |

| Database Name | bookmanagement |

| Endpoint Type | Public Endpoint |

| Port | 4000 |

| Connection Protocol | JDBC |

| TLS | Enabled |



\### JDBC Connection Format



```text

jdbc:mysql://YOUR\_TIDB\_HOST:4000/bookmanagement?sslMode=VERIFY\_IDENTITY

```



Replace `YOUR\_TIDB\_HOST` with the public endpoint of your TiDB cluster.



\### Integration Workflow



1\. Create a TiDB Cloud Starter cluster.

2\. Create the `bookmanagement` database.

3\. Generate database credentials.

4\. Obtain the public endpoint.

5\. Configure the JDBC connection URL.

6\. Add the database credentials to Render.

7\. Deploy the application.

8\. Verify the connection.

9\. Test database operations.

10\. Confirm that application changes are reflected in TiDB Cloud.



\*\*Deployment Verification:\*\* The application was successfully deployed, connected to the new TiDB Cloud cluster, and tested for database persistence.



\---



\## 19. Environment Variables



Environment variables separate configuration values and credentials from application source code.



| Variable | Description |

|---|---|

| `PORT` | Hosting platform application port |

| `DB\_URL` | Database JDBC connection URL |

| `DB\_USERNAME` | Database username |

| `DB\_PASSWORD` | Database password |



\### Security Practices



\- Do not hardcode production database credentials.

\- Do not commit passwords to GitHub.

\- Configure cloud credentials through Render Environment settings.

\- Keep local and production database credentials separate.

\- Rotate credentials if they are exposed.



\---



\## 20. Troubleshooting



\### Database Connection Failure



Possible causes:



\- Incorrect database hostname.

\- Incorrect database name.

\- Incorrect credentials.

\- Incorrect JDBC URL.

\- TLS configuration issues.

\- Network connectivity problems.



Check the Render environment variables and TiDB connection settings.



\### Hibernate Dialect Error



Example:



```text

Unable to determine Dialect without JDBC metadata

```



This may occur when Hibernate cannot retrieve database metadata because the database connection failed.



Verify the JDBC URL, credentials, TLS configuration, and database accessibility before modifying Hibernate settings.



\### Docker Deployment Failure



Check:



\- Root directory.

\- Dockerfile path.

\- Docker build output.

\- Maven dependencies.

\- Java version.

\- Application startup logs.



\### Slow Initial Page Load



Render's free service may spin down after inactivity. The first request after spin-down can take longer because the application needs to start again.



\---



\## 21. Limitations and Future Enhancements



\### Current Deployment Considerations



\- The free Render service may spin down after inactivity.

\- The first request after inactivity may have a startup delay.

\- The application currently uses a relational database for persistence.

\- Additional authentication and authorization features can be implemented.



\### Future Enhancements



\- User authentication and registration.

\- Role-based access control.

\- Book search by title and author.

\- Book category management.

\- Pagination and sorting.

\- Improved input validation.

\- REST API development.

\- Expanded unit and integration testing.

\- Application monitoring and logging.

\- Automated CI/CD deployment.

\- Database migration management.

\- Responsive UI improvements.



\---



\## 22. Author



\*\*Project:\*\* Book Management System



\*\*GitHub:\*\* https://github.com/sunilkumarpidamarthi/Book-Management-System



\*\*Live Application:\*\* https://book-management-system-cyvw.onrender.com



\---



\## Acknowledgements



This project demonstrates the development and deployment of a Java Spring Boot web application with relational database persistence and cloud hosting.



\*\*Project Status:\*\* Successfully deployed



\*\*Application Hosting:\*\* Render



\*\*Cloud Database:\*\* TiDB Cloud



\*\*Backend:\*\* Java 17 / Spring Boot 3.3.1

