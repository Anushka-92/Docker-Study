# Docker Basics

This folder contains the fundamental concepts of Docker required to build a strong base in containerization. It is designed for learning, revision, and interview preparation for DevOps, Cloud, and Infrastructure-related roles.

---

## Objective

The purpose of this section is to:

- understand what Docker is
- learn why Docker is used
- understand the difference between containers and virtual machines
- learn Docker architecture and core components
- understand images, containers, volumes, and networks
- build a strong conceptual foundation before moving to advanced Docker topics

---

# 1. What is Docker?

Docker is an open-source containerization platform that allows developers and operations teams to build, package, ship, and run applications inside lightweight environments called containers.

A container includes:
- application code
- runtime
- system tools
- libraries
- dependencies

This makes the application portable and consistent across different environments such as:
- local machine
- test environment
- staging environment
- production environment

### Simple Meaning

Docker helps us package an application with everything it needs so that it runs the same way everywhere.

---

# 2. Why Docker is Used

Docker is used because traditional application deployment often causes environment-related problems such as:

- application works on developer machine but not on server
- dependency conflicts
- inconsistent runtime versions
- difficult scaling and migration
- slow setup of environments

Docker solves these problems by providing a standard unit called a container.

### Benefits of Docker

- consistency across environments
- fast deployment
- lightweight compared to virtual machines
- easy scaling
- better resource utilization
- simplified dependency management
- portable applications
- useful in DevOps and CI/CD pipelines

---

# 3. What is a Container?

A container is a lightweight, standalone, executable package that contains everything needed to run an application.

It includes:
- code
- libraries
- binaries
- dependencies
- runtime

Containers share the host operating system kernel, which makes them lightweight and fast.

### Key Features of Containers

- isolated environment
- portable
- fast startup
- efficient resource usage
- easy to create and destroy

---

# 4. What is an Image?

A Docker image is a read-only template used to create containers.

It contains:
- application code
- dependencies
- environment setup
- runtime instructions

An image becomes a container when it is executed.

### Simple Example

- **Image** is like a class or blueprint
- **Container** is like a running object created from that blueprint

### Examples of Docker Images

- nginx
- ubuntu
- redis
- mysql
- python
- node

---

# 5. Image vs Container

| Image | Container |
|------|-----------|
| Read-only template | Running instance of an image |
| Used to create containers | Created from image |
| Static | Dynamic |
| Cannot run by itself | Executes application |
| Stored in local system or registry | Runs as an isolated process |

---

# 6. Docker vs Virtual Machine

Both Docker and virtual machines provide isolated environments, but they work differently.

| Docker Containers | Virtual Machines |
|------------------|------------------|
| Share host OS kernel | Each VM has its own guest OS |
| Lightweight | Heavyweight |
| Start quickly | Slower startup |
| Use fewer resources | Use more CPU and memory |
| Good for microservices and app packaging | Good for full OS-level isolation |

### Explanation

A virtual machine includes:
- application
- libraries
- binaries
- full guest operating system

A Docker container includes:
- application
- libraries
- binaries
- dependencies

Since containers do not need a full guest OS, they are much faster and more efficient.

---

# 7. Why Containers Are Lightweight

Containers are lightweight because they share the host operating system kernel instead of running a separate operating system for each instance.

This reduces:
- memory usage
- storage overhead
- startup time

---

# 8. Docker Architecture

Docker works using a client-server architecture.

### Main Components

- Docker Client
- Docker Daemon
- Docker Host
- Docker Registry

### 8.1 Docker Client

The Docker client is the command-line interface used by the user to interact with Docker.

8.2 Docker Daemon

-The Docker daemon is the background service that manages:

images,containers,volumes,networks

-It listens for Docker API requests and performs the required actions.

8.3 Docker Host

-The Docker host is the machine where Docker is installed and where containers run.

8.4 Docker Registry

A Docker registry stores Docker images.

Examples:

Docker Hub,Amazon ECR, Google Container Registry , Azure Container Registry

Docker pulls images from a registry and can also push images to it.

9. Basic Docker Workflow

The basic Docker workflow is:

1.Write application code
2.Create a Dockerfile
3.Build a Docker image
4.Run a container from the image
5.Test and manage the container
6.Push the image to a registry if needed
7.Deploy it anywhere Docker is available

Example Flow--
`docker build -t myapp .`
`docker run -d -p 8080:80 myapp`

10. Docker Lifecycle

Common Lifecycle Commands
   `docker pull nginx`
   `docker run -d nginx`
   `docker stop <container_id>`
   `docker start <container_id>`
   `docker rm <container_id>`
11. Docker Engine

Docker Engine is the main runtime that allows Docker to work.

It includes :Docker daemon,REST API,Docker CLI

It is responsible for building and running containers.

12. Dockerfile defines:

base image ,working directory,files to copy,dependencies to install,command to run application

Example Dockerfile
```FROM nginx
COPY . /usr/share/nginx/html```

13. Common Docker Objects

Docker mainly works with the following objects:

13.1 Images-Templates used to create containers.

13.2 Containers-Running instances of images.

13.3 Volumes-Used for persistent data storage.

13.4 Networks-Used for container communication.

13.5 Dockerfile-Used to define how an image should be built.

14. Docker Registries-A Docker registry is a place where Docker images are stored and shared.

15. Port Mapping-Applications inside containers run on internal container ports. To access them from outside, port mapping is used.

Example
`docker run -d -p 8080:80 nginx `
Meaning:
8080 = host machine port
80 = container port
Now the application can be accessed through the host machine on port 8080.

16. Data Persistence in Docker-By default, container data may be lost when the container is removed.

To preserve data, Docker uses:volumes ,bind mounts

17. Docker Networking Basics-Containers can communicate with:

host machine
internet
other containers

Docker provides networking support for this communication.

Common Network Types

bridge,host,none

Custom networks can also be created for better communication and isolation.

18. Isolation in Docker

Docker provides isolation using:

namespaces,control groups, filesystem isolation

This helps containers run separately even on the same host.

Practical Meaning

One container usually does not directly interfere with another container unless explicitly connected.

19. Docker Use Cases

Docker is commonly used for:
-application packaging
-microservices architecture
-CI/CD pipelines
-development environment setup
-testing
-cloud-native deployments
-running stateless services
-containerized web applications

20. Advantages of Docker
-lightweight
-portable
-fast startup
-easy deployment
-environment consistency
-simplified dependency management
-efficient resource utilization
-works well with DevOps practices

21. Limitations of Docker

not the same level of isolation as full virtual machines

requires careful security practices

data persistence needs planning

troubleshooting can become complex in large environments

containers are not ideal for every workload

22. Docker in DevOps

Docker is an important tool in DevOps because it supports:

consistent build and deployment process

easy movement from development to production

faster testing and release cycles

better support for automation

integration with CI/CD tools

easier scaling and orchestration

Docker is often used with:

GitHub Actions,Jenkins,Kubernetes,Ansible,AWS services,Terraform

24. Important Terms to Remember
Term	Meaning
Docker	Containerization platform
Image	Read-only template used to create a container
Container	Running instance of an image
Dockerfile	File containing image build instructions
Registry	Storage location for Docker images
Volume	Persistent storage for containers
Network	Communication layer for containers
Daemon	Background service managing Docker objects
Client	Command-line interface used to interact with Docker
25. Interview-Oriented Summary

Important points to remember for interviews:
-Docker is a containerization platform
-Containers are lightweight because they share the host OS kernel
-Docker images are templates used to create containers
-Containers provide consistency across environments
-Docker is faster and lighter than virtual machines
-Docker uses client-server architecture
-Docker Hub is a common image registry
-Volumes are used for persistent storage
-Port mapping exposes container applications externally
-Docker is widely used in DevOps and CI/CD workflows

26. Conclusion

Docker basics form the foundation for all advanced Docker concepts such as Dockerfile creation, image optimization, networking, volumes, Compose, Kubernetes, and container orchestration.

27. Quick Revision
-Docker packages applications into containers
-Containers are lightweight and portable
-Images are templates, containers are running instances
-Docker is faster and lighter than virtual machines
-Docker architecture includes client, daemon, host, and registry
-Volumes are used for persistence
-Networks are used for communication