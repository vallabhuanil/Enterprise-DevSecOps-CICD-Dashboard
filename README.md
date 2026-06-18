# Enterprise DevSecOps CI/CD Dashboard

A full-stack **DevSecOps automation platform** that enables users to upload a GitHub repository and execute a complete secure CI/CD pipeline through an interactive dashboard.

The system automates **Build → Test → Security Scan → Deploy** workflows and provides real-time pipeline visibility.

---

## Features

* Upload and process GitHub repositories
* Automated CI/CD execution
* Build and test orchestration
* Integrated security scanning
* Deployment automation
* Real-time pipeline monitoring
* Dashboard-based execution control
* REST API communication
* WebSocket-based live updates

---

## Workflow

```text
User Uploads Repository
        ↓
Repository Cloning
        ↓
BUILD
        ↓
TEST
        ↓
SECURITY SCAN
        ↓
DEPLOY
        ↓
Dashboard Status + Logs
```

---

## Architecture

### Frontend

* React.js
* Tailwind CSS

### Backend

* Java 17
* Spring Boot
* Spring Security
* JWT Authentication
* Hibernate

### Database

* PostgreSQL

### DevSecOps Tools

* Jenkins / CI Orchestration
* SonarQube
* OWASP Dependency Check
* Trivy

### Communication

* REST APIs
* WebSockets

---

## Build Stage

Responsible for compiling and packaging the application.

Example:

```bash
mvn clean package
```

or

```bash
npm run build
```

---

## Test Stage

Executes automated tests to validate functionality.

Example:

```bash
mvn test
```

---

## Security Scan Stage

Integrated security validation includes:

* Dependency vulnerability analysis
* Static code analysis
* Container security scanning
* Secure pipeline enforcement

---

## Deployment Stage

Deploys successfully validated builds to target environments.

Examples:

* Docker Containers
* Cloud Deployment
* Render
* Virtual Machines

---

## Installation

### Clone Repository

```bash
git clone <repo-url>
cd Enterprise-DevSecOps-CICD-Dashboard
```

### Backend Setup

```bash
cd backend
mvn clean install
mvn spring-boot:run
```

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

---

## Environment Variables

Create `.env`

```env
DB_URL=
DB_USERNAME=
DB_PASSWORD=
JWT_SECRET=
SONAR_TOKEN=
TRIVY_PATH=
```

---

## Future Improvements

* Multi-stage deployment support
* Kubernetes integration
* Role-based access control
* Advanced monitoring dashboards
* AI-assisted deployment recommendations

---

## Author

**Anil Sai Vallabhu**
📧 [vallabhuanilsai@gmail.com](mailto:vallabhuanilsai@gmail.com)

LinkedIn:
https://www.linkedin.com/in/vallabhu-anil-sai-70a5a1366/
