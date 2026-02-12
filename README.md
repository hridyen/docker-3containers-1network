🐳 Docker Networking & Volumes Practice Lab

This repository demonstrates hands-on practice with:

Docker Custom Networks
Container-to-Container Communication
Docker DNS Resolution
Docker Volumes for Persistent Storage
MySQL + Backend Multi-Container Setup
The goal of this project is to understand how real-world multi-container architectures work using Docker.

📌 Architecture Overview

We created a simple two-tier setup:
db → MySQL container
backend → Ubuntu container
backend2 → Another backend container

All containers are connected through a custom Docker network:

app-net
│
├── db (MySQL)
├── backend
└── backend2

This simulates how backend services communicate with databases in real production systems.

🚀 What This Project Demonstrates
1️⃣ Custom Docker Network

A user-defined bridge network was created:
docker network create app-net
All containers were attached to this network.

Why custom network?

Automatic internal DNS
Better isolation
Cleaner architecture
Production-style setup

2️⃣ Container-to-Container Communication

Backend containers successfully communicated with the database using:
ping db

Docker automatically resolved:

db → 172.18.0.x

No IP addresses were hardcoded.
This demonstrates Docker’s internal DNS-based service discovery.

3️⃣ MySQL Container Setup

MySQL container was launched with:

docker run -d \
--name db \
--network app-net \
-e MYSQL_ROOT_PASSWORD=root \
mysql


Key Points:

Exposed internally on port 3306
Not published to host (secure internal service)
Connected only inside app-net

4️⃣ Backend Containers

Backend containers were launched using Ubuntu:

docker run -it \
--name backend \
--network app-net \
ubuntu

Inside the container, networking was tested using:
ping db


This confirmed:

Network isolation
DNS resolution
Internal communication working properly

5️⃣ Volume Persistence

The MySQL container uses a Docker-managed volume:
/var/lib/mysql

This ensures:

Data persists even if container is removed
Storage is decoupled from compute
Production-style data management

🔎 Useful Commands Used
Inspect Network
docker network inspect app-net

Inspect Container
docker inspect db

Enter Container
docker exec -it backend /bin/bash

Restart Service
docker restart db

🔐 Security Note

The MySQL container is not exposed using -p.

This means:

It is not accessible from the host machine.
Only containers inside app-net can communicate with it.

This mirrors real production architecture:
Backend is public.
Database remains private.

📈 Future Improvements

Planned enhancements:

Add Docker Compose setup
Convert setup into a 3-tier architecture (Frontend + Backend + DB)
Add Nginx reverse proxy
Add environment variables using .env
Implement health checks
Add persistent named volume explicitly
Add application container instead of Ubuntu

🧠 Key Concepts Learned

Containers are isolated processes
Custom networks enable automatic DNS resolution
Service names are more reliable than IP addresses
Volumes decouple storage from container lifecycle
Production systems rely on network isolation

🛠️ Next Step

In the next phase, this manual setup will be converted into a docker-compose.yml file to automate:

Network creation
Service creation
Volume management
Dependency handling

📚 Learning Focus

This project focuses on building strong foundational understanding of:

Docker Networking
Docker Volumes
Multi-Container Architecture
Service Discovery