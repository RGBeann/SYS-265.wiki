
#  Mini Guestbook – Docker Multi-Container Application

## 📌 Project Overview

This project demonstrates a multi-container Docker application using Docker Compose. The application consists of:

* A **PHP + Apache web container**
* A **MySQL database container**
* A custom **Dockerfile**
* Persistent storage using Docker volumes

The application functions as a simple guestbook where users can submit messages that are stored in a MySQL database and displayed on the webpage.

---

# 🏗 Architecture

```
Client Browser
      ↓
Web Container (PHP + Apache)
      ↓
Database Container (MySQL)
```

The containers communicate over the default Docker network created by Docker Compose.
The web container connects to the database container using the service name `db` as the hostname.

---

# 📂 Project Structure

```
mini-guestbook/
│
├── docker-compose.yml
├── Dockerfile
├── README.md
└── app/
    └── index.php
```

---

# ⚙️ Technologies Used

* Docker
* Docker Compose
* PHP 8.2 (Apache)
* MySQL 8.0
* Linux (Ubuntu Server)

---

# 🐳 Dockerfile

The Dockerfile builds a custom PHP image and installs the required MySQL extensions.

```dockerfile
FROM php:8.2-apache
RUN docker-php-ext-install mysqli pdo_mysql
```

This enables the `mysqli` extension required for database communication.

---

# 📄 docker-compose.yml

```yaml
services:
  web:
    build: .
    container_name: guestbook-web
    ports:
      - "8090:80"
    volumes:
      - ./app:/var/www/html
    depends_on:
      - db

  db:
    image: mysql:8.0
    container_name: guestbook-db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: guestbook
      MYSQL_USER: guest
      MYSQL_PASSWORD: guestpass
    volumes:
      - db_data:/var/lib/mysql

volumes:
  db_data:
```

---

# 🔌 How Containers Communicate

* The web container connects to MySQL using:

  ```php
  new mysqli("db", "guest", "guestpass", "guestbook");
  ```
* `"db"` is the service name defined in docker-compose.yml.
* Docker automatically creates a shared internal network for both services.

---

# 🚀 Build & Deployment Instructions

## 1️⃣ Navigate to Project Directory

```bash
cd /home/bran/mini-guestbook
```

---

## 2️⃣ Build and Start Containers

```bash
docker compose up -d --build
```

This:

* Builds the custom PHP image
* Starts both web and database containers
* Creates the Docker volume for persistent data

---

## 3️⃣ Verify Containers Are Running

```bash
docker ps
```

Expected output should show:

* `guestbook-web`
* `guestbook-db`
* Port mapping: `0.0.0.0:8090->80`

---

## 4️⃣ Access the Application

Open a browser and navigate to:

```
http://<server-ip>:8090
```

Example:

```
http://10.0.5.151:8090
```

---

# 🗄 Database Verification

To verify messages are stored:

```bash
docker compose exec db mysql -u guest -pguestpass -e "USE guestbook; SELECT * FROM messages;"
```

This confirms that data is stored in the MySQL container.

---

# 💾 Persistent Storage

The MySQL container uses a named Docker volume:

```yaml
volumes:
  db_data:
```

This ensures:

* Data persists even if containers are stopped
* Messages are not lost during restarts

---

# 🛑 Stopping the Application

To stop containers:

```bash
docker compose down
```

To stop and remove volumes:

```bash
docker compose down -v
```

---


