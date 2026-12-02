
# Distributed Virtual Machine Management System

A web-based application for monitoring and managing simulated virtual machines across multiple servers from a centralized dashboard.

## Live Demo

[Distributed Virtual Machine Management System](https://projects.jonathanbeals.dev/)

## Self Graded Rubric

https://github.com/JonathanBeals/OOP-Final-Project/blob/main/Self_Graded_rubric.pdf

## Team Members

- Jonathan Beals
- Noah Foli

**Course:** CSCI 375 - Object-Oriented Programming  
**University:** Colorado Mesa University  
**Semester:** Fall 2026

## Project Overview

The Distributed Virtual Machine Management System was developed as our final project for Object-Oriented Programming.

The goal of this project was to create a centralized management system that allows users to monitor and control virtual machines across multiple servers through a web interface.

The application demonstrates object-oriented programming principles, software design patterns, REST API development, automated testing, and containerized deployment.

The current implementation uses simulated servers and virtual machines. This allows the application to demonstrate virtual machine management without requiring direct access to a physical hypervisor.

## Features

- Centralized web dashboard
- Multiple server support
- Virtual machine status monitoring
- Start virtual machines
- Stop virtual machines
- Restart virtual machines
- REST API communication
- Session management
- Simulated virtual machine operations
- Automated unit testing
- Docker development environment
- Continuous integration
- UML architecture documentation
- Public web deployment

## Technologies Used

### Backend

- Python
- Flask
- REST API

### Frontend

- HTML
- CSS
- JavaScript

### Development and Testing

- Docker
- Docker Compose
- Git
- GitHub
- GitHub Actions
- pytest
- Flake8
- mypy
- PlantUML
- pdoc
- Makefile

### Deployment

- Dell PowerEdge R740xd
- VMware ESXi
- Ubuntu
- Docker
- Nginx
- Cloudflare

## System Architecture

The application separates the user interface, backend logic, and virtual machine operations into individual components.

```text
               User
                 |
                 v
           Web Dashboard
         HTML / CSS / JS
                 |
                 v
           Flask REST API
                 |
                 v
             VMManager
                 |
        -------------------
        |                 |
        v                 v
     Server 1          Server 2
        |                 |
        v                 v
 Virtual Machines  Virtual Machines

       Virtual Machine Operations
                 |
                 v
             VMAdapter
                 |
                 v
        SimulatedVMAdapter
```

The frontend communicates with the Flask backend through HTTP requests. The backend manages server and virtual machine information and uses an adapter to perform simulated virtual machine operations.

## Object-Oriented Design

The application uses several classes to separate responsibilities and keep the code organized.

| Class | Responsibility |
|---|---|
| VirtualMachine | Represents a virtual machine and its current state. |
| Server | Represents a server containing virtual machines. |
| VMManager | Coordinates virtual machine management operations. |
| VMFactory | Handles virtual machine creation. |
| VMAdapter | Provides an interface for virtual machine operations. |
| SimulatedVMAdapter | Implements simulated virtual machine operations. |

### Encapsulation

Server and virtual machine data are contained within their respective classes. Methods provide controlled access to data and operations.

### Abstraction

The virtual machine adapter provides an abstraction between the management system and the underlying virtual machine operations.

### Inheritance

Adapter implementations build upon a common adapter abstraction.

### Polymorphism

The management system can work with compatible adapter implementations without needing to know their internal implementation details.

## Design Patterns

### Factory Pattern

The `VMFactory` class centralizes virtual machine creation. This separates object creation from the rest of the application.

### Adapter Pattern

The `VMAdapter` and `SimulatedVMAdapter` separate virtual machine operations from the management system.

This design makes it possible to add support for other virtualization platforms in the future without significantly changing the application.

### Separation of Responsibilities

The frontend, REST API, management logic, and virtual machine models are separated into individual components to improve maintainability and testability.

## 4+1 Architectural View Model

The project uses the 4+1 architectural view model to document the system from multiple perspectives.

| View | Description |
|---|---|
| Logical View | Represents the classes and relationships within the application. |
| Development View | Shows how the source code is organized into modules and components. |
| Process View | Describes communication and operations during application execution. |
| Physical View | Shows how the application is deployed. |
| Use-Case View | Describes how users interact with the system. |

The UML diagrams are available in the [uml](./uml) directory.

## Project Structure

```text
OOP-Final-Project/
├── .devcontainer/
├── .githooks/
├── .github/
│   └── workflows/
├── .vscode/
├── app/
├── frontend/
├── tests/
├── uml/
├── .env
├── .flake8
├── .gitignore
├── .mypy.ini
├── abstract.txt
├── ci-cd-requirements.txt
├── docker-compose.yml
├── Dockerfile
├── Makefile
├── requirements.txt
├── run-docker.sh
├── script.sh
├── setup.sh
└── README.md
```

| Directory | Description |
|---|---|
| `app/` | Backend application and object-oriented classes. |
| `frontend/` | Web dashboard files. |
| `tests/` | Automated unit tests. |
| `uml/` | UML architecture and design diagrams. |
| `.github/workflows/` | GitHub Actions workflows. |

## Installation and Setup

### Prerequisites

- Git
- Docker
- Docker Compose

### Clone the Repository

```bash
git clone https://github.com/JonathanBeals/OOP-Final-Project.git
cd OOP-Final-Project
```

### Build and Start the Docker Container

```bash
docker compose up --build -d
```

### Enter the Docker Container

```bash
docker exec -it oop-final zsh
```

### Install Python Dependencies

If the dependencies are not already installed:

```bash
python -m pip install -r requirements.txt
```

### Stop the Docker Container

```bash
docker compose down
```

## REST API

The frontend communicates with the Flask backend through REST API endpoints.

The API provides functionality for retrieving server information, retrieving virtual machine information, and performing virtual machine management operations.

### Example Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/servers` | Retrieve available servers. |
| GET | `/api/vms` | Retrieve virtual machines. |

Virtual machine management operations include:

- Start
- Stop
- Restart

The backend updates the virtual machine state, allowing the dashboard to display the updated information.

## Virtual Machine Simulation

The application includes simulated servers and virtual machines that demonstrate how the management system operates.

| Virtual Machine | VM ID |
|---|---|
| Ubuntu-Web | 101 |
| Database | 102 |
| Kali-Linux | 103 |
| Windows-Server | 104 |

The simulation allows virtual machine operations to be demonstrated without affecting physical infrastructure.

## Automated Testing

The project uses pytest to verify application functionality.

Tests cover components including:

- Virtual machine creation
- Virtual machine state management
- Server management
- Virtual machine factory
- Virtual machine adapter
- Virtual machine manager
- Backend functionality
- Invalid operations

### Run All Unit Tests

```bash
make run-test
```

Unit tests can also be executed directly:

```bash
python -m pytest tests/ -v
```

### Run Test Coverage

```bash
make run-test-coverage
```

The HTML coverage report is generated in:

```text
docs/htmlcov/
```

## Code Quality

The project uses automated tools to maintain consistent coding standards.

### Check Code Style

```bash
make check-style
```

### Fix Code Style

```bash
make fix-style
```

### Run Static Type Checking

```bash
make check-types
```

### Run All Makefile Tasks

```bash
make all
```

This runs formatting, style checking, type checking, unit testing, coverage reporting, documentation generation, and UML generation.

## Documentation

### Generate Code Documentation

```bash
make create-docs
```

Generated documentation is located in:

```text
docs/code-docs/
```

### Generate UML Diagrams

```bash
make create-uml
```

The generated UML diagrams are located in the `uml/` directory.

### Clean Development Files

```bash
make clean
```

This removes generated Python caches and testing artifacts.

## Continuous Integration

GitHub Actions is used to automate development checks and help maintain code quality throughout the project.

Automated testing helps identify problems before changes are merged into the main branch.

[View GitHub Actions](https://github.com/JonathanBeals/OOP-Final-Project/actions)

## Project Management

GitHub was used to manage project development and collaboration.

The development workflow included:

- GitHub Issues
- Individual feature branches
- Pull requests
- Git commits
- Branch merging
- Automated testing
- Team collaboration

Project responsibilities were divided between both team members throughout development.

[View Project Issues](https://github.com/JonathanBeals/OOP-Final-Project/issues)

## Deployment

The application is deployed on a Dell PowerEdge R740xd physical server running VMware ESXi.

An Ubuntu virtual machine hosts the application using Docker. Nginx operates as a reverse proxy, and Cloudflare provides public access to the application.

```text
             Internet
                 |
                 v
             Cloudflare
                 |
                 v
         Dell PowerEdge R740xd
                 |
            VMware ESXi
                 |
                 v
            Ubuntu VM
                 |
                 v
          Nginx Reverse Proxy
                 |
                 v
          Docker Application
                 |
        -------------------
        |                 |
        v                 v
     Frontend         Flask API
```

Although the managed virtual machines are simulated, the application itself is deployed on real server infrastructure.

## Team Contributions

### Jonathan Beals

- VirtualMachine class
- Server unit tests
- Web dashboard
- Virtual machine factory
- REST API endpoints
- Virtual machine adapter
- Server deployment and hosting

### Noah Foli

- VirtualMachine unit tests
- Server class
- Flask backend
- Frontend and backend integration
- Virtual machine manager
- Session management

Both team members contributed to project planning, architecture, documentation, testing, and the final presentation.

## Future Improvements

Possible future improvements include:

- VMware ESXi integration
- Proxmox integration
- Real virtual machine management
- User authentication and authorization
- CPU and memory utilization monitoring
- Virtual machine creation and deletion
- Persistent database storage
- Server health monitoring
- Improved logging and reporting

The adapter-based architecture provides a foundation for adding these features without requiring a complete redesign of the application.

## Project Status

Completed for the Fall 2026 Object-Oriented Programming final project.

The application demonstrates a centralized virtual machine management system using object-oriented programming, software design patterns, automated testing, and a publicly hosted web interface.

## Authors

**Jonathan Beals**  
**Noah Foli**

Colorado Mesa University  
Department of Computer Science  
CSCI 375 - Object-Oriented Programming  
Fall 2026
