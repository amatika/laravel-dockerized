# Laravel Docker Project

This repository contains a Laravel application containerized with Docker, providing a complete development environment with PHP, MySQL, and phpMyAdmin.

## Implemented Features

### 1. Application Framework
- **Laravel Framework**: Built on the robust Laravel framework (configured for the latest version).
- **Standard Directory Structure**: Follows standard Laravel conventions for models, views, and controllers.

### 2. Docker Infrastructure
The project is fully containerized using Docker and Docker Compose, featuring:
- **App Service**:
  - PHP 8.2 with Apache.
  - Required extensions installed: `pdo_mysql`, `mbstring`, `exif`, `pcntl`, `bcmath`, `gd`.
  - Composer pre-installed for dependency management.
  - Apache `mod_rewrite` enabled.
  - Custom virtual host configuration.
- **Database Service**:
  - MySQL 8.0 database.
  - Persistent storage using Docker volumes (`dbdata`).
  - Configurable via environment variables.
- **Database Management**:
  - **phpMyAdmin** included for web-based database administration.
  - Accessible on port **8081**.

## Getting Started

### Prerequisites
- Docker
- Docker Compose

### Installation & Setup

1. **Clone the repository** (if you haven't already).

2. **Environment Configuration**:
   Copy the example environment file:
   ```bash
   cp .env.example .env
   ```
   *Note: The `docker-compose.yml` uses the variables from `.env` (or `.env.docker` if configured) to set up the database credentials.*

3. **Build and Run Containers**:
   ```bash
   docker-compose up -d --build
   ```

4. **Access the Application**:
   - **Web App**: [http://localhost:8000](http://localhost:8000)
   - **phpMyAdmin**: [http://localhost:8081](http://localhost:8081)

5. **Run Commands**:
   You can run Artisan commands inside the container:
   ```bash
   docker-compose exec app php artisan migrate
   ```

## Project Structure

- `docker/`: Contains Docker-specific configurations (e.g., Apache vhost).
- `docker-compose.yml`: Defines the services (app, db, phpmyadmin) and networks.
- `Dockerfile`: Defines the build steps for the application image.
