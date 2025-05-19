# My App - Docker Compose Setup

This project runs a Node.js application alongside MongoDB and Mongo Express using Docker Compose.

## 🧱 Services

### 1. `my-app`
- Custom Node.js application.
- Exposes port **3000**.

### 2. `mongodb`
- MongoDB database server.
- Username: `admin`
- Password: `password`
- Exposes port **27017**.

### 3. `mongo-express`
- Web-based MongoDB admin interface.
- Accessible at: [http://localhost:8080](http://localhost:8080)
- Login:
  - Username: `admin`
  - Password: `password`

## 🚀 Getting Started

1. Clone this repository or copy the files.

2. Make sure you have Docker and Docker Compose installed.

3. Build and start the containers:

   ```bash
   docker-compose up -d
Visit the services:

App: http://localhost:3000

Mongo Express: http://localhost:8080

📂 Volumes
MongoDB data is stored in a Docker volume: mongo-data

🧹 Stopping the Stack
To stop and remove all containers and volumes:

bash
Copy
Edit
docker-compose down -v
📦 Docker Images
App: aboads/my-app:1.0

MongoDB: mongo

Mongo Express: mongo-express

Built by Mohamed Hany Abo-Ads as part of an end-to-end CI/CD pipeline practice.
