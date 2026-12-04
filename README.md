# Student Registration Application – AWS EC2 & Docker

A three-tier Student Registration Application deployed on an AWS EC2 Ubuntu instance using Docker.

## Project Overview

This project allows students to register through a web-based application. It consists of three services running in separate Docker containers.

### Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, Vite, Apache HTTP Server |
| Backend | Java, Spring Boot |
| Database | MariaDB 11 |
| Containerization | Docker |
| Cloud Platform | AWS EC2 |
| Container Networking | Docker Network |

## Architecture

The application uses a three-tier architecture:

1. **Frontend:** Provides the student registration interface and is served through Apache.
2. **Backend:** Spring Boot REST API handles registration requests.
3. **Database:** MariaDB stores student registration information.

### Application Flow

```text
              User Browser
                   |
                   | HTTP :80
                   v
             Frontend Container
                   |
                   | API :8080
                   v
             Backend Container
                   |
                   | MariaDB :3306
                   v
             Database Container
```

The backend connects to the database using Docker networking and the hostname `database`.

## Project Structure

```text
student-registration-docker-project/
│
├── Docker/
│   ├── Readme.md
│   └── docker-compose.md
│
├── aws/
│   ├── readme.md
│   └── script.sh
│
├── backend/
│   ├── Dockerfile
│   ├── pom.xml
│   ├── mvnw
│   └── src/
│
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── src/
│   └── public/
│
├── docker-compose.yaml
├── README.md
└── .gitignore
```

## Docker Deployment

The application was deployed on an Ubuntu EC2 instance using Docker containers.

The deployment includes:

- Frontend container running on port `80`.
- Backend container running on port `8080`.
- MariaDB container using internal port `3306`.
- Docker network named `app-network` for container communication.

### Deployment Steps

1. Launch an Ubuntu EC2 instance.
2. Connect to the instance using SSH.
3. Install Git and Docker.
4. Clone the project repository.
5. Configure the backend database connection and frontend API URL.
6. Build the frontend and backend Docker images.
7. Create and configure the Docker network.
8. Start the database, backend, and frontend containers.
9. Access the application through the EC2 public IP address.

## Application Access

After successful deployment, open:

```text
http://<EC2_PUBLIC_IP>/
```

Replace `<EC2_PUBLIC_IP>` with your EC2 instance's public IP address.

## Important Notes

- MariaDB port `3306` should not be exposed publicly.
- Keep database credentials and other secrets out of GitHub.
- Configure the frontend API URL with the correct backend address.
- Rebuild the Vite frontend image after changing its build-time API URL.
- The repository also contains a Docker Compose configuration as an alternative deployment approach.

## Author

**Sujal Gulhane**

GitHub: [sujal-gulhane](https://github.com/sujal-gulhane)
