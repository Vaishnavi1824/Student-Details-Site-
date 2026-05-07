# Student-Details-Site-
# Three-Tier Application Deployment Using Docker on AWS EC2

## Project Overview

This project demonstrates the deployment of a Three-Tier Web Application using Docker containers on an AWS EC2 instance with Amazon RDS as the database service.

The application is divided into three layers:

1. **Frontend Layer** – User interface developed for client interaction.
2. **Backend Layer** – Handles business logic and API communication.
3. **Database Layer** – MySQL database hosted on Amazon RDS.

The complete application is containerized using Docker and deployed on an Ubuntu-based AWS EC2 instance.

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Architecture of the Project

## Components Used

| Component          | Purpose                   |
| ------------------ | ------------------------- |
| AWS EC2            | Hosting Docker containers |
| Amazon RDS MySQL   | Managed database service  |
| Docker             | Containerization platform |
| GitHub             | Source code repository    |
| Ubuntu Linux       | Operating system on EC2   |
| Frontend Container | User interface            |
| Backend Container  | API and business logic    |

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Project Architecture Flow

User → Frontend Container → Backend Container → Amazon RDS MySQL Database

1. User accesses the application through the EC2 Public IP.
2. Frontend container serves the UI.
3. Frontend communicates with backend APIs.
4. Backend container connects with Amazon RDS MySQL database.
5. Data is fetched/stored in the database and returned to the frontend.

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Prerequisites

Before starting the deployment, the following services and tools were prepared:

* AWS Account
* EC2 Instance (Ubuntu)
* Amazon RDS MySQL Database
* Security Groups configured properly
* Docker installed on EC2
* Git installed
* Internet connectivity

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# AWS Services Used

## 1. Amazon EC2

Amazon EC2 instance is used to host Docker containers for both frontend and backend applications.

### Configuration:

* Operating System: Ubuntu
* Instance Type: t2.micro
* Region: eu-north-1

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## 2. Amazon RDS MySQL

Amazon RDS is used as the managed database service.

### Database Configuration:

* Database Engine: MySQL
* Port: 3306
* Username: admin

The backend container communicates with this database using the RDS endpoint.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Security Group Configuration

The following inbound rules were added:

| Port | Purpose              |
| ---- | -------------------- |
| 22   | SSH Access           |
| 80   | Frontend Application |
| 8080 | Backend Application  |
| 3306 | MySQL Database       |

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Step-by-Step Deployment Process

# Step 1: Launch EC2 Instance

1. Login to AWS Console.
2. Open EC2 Dashboard.
3. Launch a new Ubuntu instance.
4. Configure security groups.
5. Allow ports 22, 80, 8080, and 3306.
6. Connect to the instance using EC2 Instance Connect or SSH.

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Step 2: Install MySQL Client

Update the packages and install MySQL client.

-sudo apt update
-sudo apt install mysql-client -y
-mysql --version

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Step 3: Install Docker

Install Docker on the EC2 instance.

-sudo apt install docker.io -y
-docker --version

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Step 4: Connect EC2 with Amazon RDS

Connect the EC2 instance to the MySQL RDS database.

-mysql -h database-2.cxe42y06uqyk.eu-north-1.rds.amazonaws.com -u admin -p
  (Enter the database password when prompted)
If the connection is successful, the EC2 instance is successfully connected to Amazon RDS.

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Step 5: Clone the GitHub Repository

Clone the application source code from GitHub.

-git clone https://github.com/Rohit-1920/EasyCRUD-Updated.git

Move inside the project directory:

-cd EasyCRUD-Updated

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Step 6: Configure Backend Application

Move to the backend directory:
cd backend

Open the application properties file:
-nano src/main/resources/application.properties

Update the following database details:
spring.datasource.url=jdbc:mysql://<RDS-ENDPOINT>:3306/<DATABASE_NAME>
spring.datasource.username=admin
spring.datasource.password=<PASSWORD>

Save the file.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Step 7: Build Backend Docker Image

Check the Dockerfile:
cat Dockerfile

Build the backend Docker image:
-docker build . -t backend:v1 

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Step 8: Run Backend Container

Run the backend container on port 8080.
docker run -d -p 8080:8080 --name backend backend:v1

Check running containers:
docker ps

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Step 9: Configure Frontend Application

Move to frontend directory:
cd ../frontend

Open the environment file:
-nano .env

Update the backend API URL using the EC2 public IP.
Example:
REACT_APP_API_URL=http://<EC2-PUBLIC-IP>:8080

Save the file.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Step 10: Build Frontend Docker Image

Check the Dockerfile:
-cat Dockerfile

Build the frontend Docker image:
-docker build -t frontend:v1 .

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Step 11: Run Frontend Container

Run the frontend container on port 80.

-docker run -d -p 80:80 --name frontend frontend:v1

Verify containers:

-docker ps

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Step 12: Access the Application

Open the browser and access the application using:

http://<EC2-PUBLIC-IP>

The frontend communicates with the backend API, and the backend stores/retrieves data from Amazon RDS.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Docker Commands Used in the Project

## Check Running Containers

-docker ps

## Check All Containers

-docker ps -a

## Check Docker Images

-docker images

## Stop Container

-docker stop <container-name>

## Start Container

-docker start <container-name>

## Remove Container

docker rm <container-name>

## Remove Docker Image

-docker rmi <image-name>

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Challenges Faced During the Project

During the deployment process, several practical issues were faced:

1. Configuring security groups correctly for database connectivity.
2. Connecting EC2 instance with Amazon RDS.
3. Managing frontend and backend communication.
4. Handling Docker container port mappings.
5. Updating environment variables correctly.
6. Troubleshooting container startup issues.

These issues helped improve understanding of cloud deployment and containerization concepts.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Learning Outcomes

Through this project, the following concepts were learned:

* Docker containerization
* Docker image creation
* Docker container management
* AWS EC2 setup and management
* Amazon RDS configuration
* Linux command-line operations
* Application deployment process
* Frontend and backend integration
* Cloud networking basics

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Future Improvements

The project can be enhanced further by implementing:

* Docker Compose
* Kubernetes deployment
* CI/CD pipeline using Jenkins or GitHub Actions
* Nginx reverse proxy
* HTTPS using SSL certificates
* Monitoring using CloudWatch
* Auto Scaling implementation

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Conclusion

This project successfully demonstrates the deployment of a Three-Tier Application using Docker containers on AWS infrastructure.

The frontend and backend services were containerized using Docker, while Amazon RDS was used for database management. AWS EC2 served as the hosting environment for the application containers.

This project provided practical experience in:

* Cloud computing
* Docker containerization
* Linux administration
* AWS services
* Real-time deployment practices

The implementation improved understanding of modern application deployment strategies used in the industry.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# GitHub Repository

Repository Used:

[https://github.com/Rohit-1920/EasyCRUD-Updated](https://github.com/Rohit-1920/EasyCRUD-Updated)

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Author

Vaishnavi Joshi

