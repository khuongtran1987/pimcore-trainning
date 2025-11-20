# Pimcore Demo Installation Guide

This guide will help you set up the Pimcore demo project from scratch using Docker.

## Prerequisites

- Docker and Docker Compose installed
- Git installed
- Minimum 4GB RAM available for Docker

## Component Versions

This project uses the following versions. Ensure your installation matches these for compatibility:

| Component | Version |
|-----------|---------|
| PHP | 8.3.27 |
| Composer | 2.9.1 |
| Pimcore PHP Image | php8.3-debug-latest |
| Pimcore Supervisord | php8.3-supervisord-latest |
| MariaDB | 10.11 |
| Nginx | stable-alpine |
| Redis | alpine |
| Gotenberg | 8 |
| Mailpit | latest |

## Installation Steps

### 1. Clone the Project

```bash
git clone <your-repository-url> pimcore-trainning
cd pimcore-trainning
```

### 2. Install Dependencies with Composer

Run Composer install inside a Docker container:

```bash
docker run -u `id -u`:`id -g` --rm -v `pwd`:/var/www/html pimcore/pimcore:php8.3-latest composer install
```

### 3. Configure Nginx

Create the nginx configuration file at `.docker/nginx.conf` with the Pimcore-specific settings.

> **Note:** The nginx.conf file should already exist in the repository. If not, refer to the official Pimcore documentation for the correct configuration.

### 4. Create Environment File

Create a `.env` file in the project root with the following content:

```env
APP_ENV=dev
PIMCORE_ENVIRONMENT=dev
PIMCORE_DEV_MODE=true

# Database Configuration
DATABASE_URL=mysql://pimcore:pimcore@db:3306/pimcore

# Redis Configuration
REDIS_HOST=redis
REDIS_PORT=6379

# Other services
GOTENBERG_URL=http://gotenberg:3000
```

### 5. Start Docker Containers

```bash
docker compose up -d
```

Verify all containers are running:

```bash
docker ps
```

You should see containers for: nginx, php, db (MariaDB), redis, supervisord, gotenberg, and mailpit.

### 6. Set Correct Permissions

Fix permissions for the `var/` directory so PHP can write cache and logs:

```bash
docker compose exec php chown -R www-data:www-data /var/www/html/var
docker compose exec php chmod -R 775 /var/www/html/var
docker compose exec php chown -R www-data:www-data /var/www/html/public/var
```

### 7. Install Pimcore

Run the Pimcore installer to set up the database and demo data:

```bash
docker compose exec php vendor/bin/pimcore-install \
  --mysql-host-socket=db \
  --mysql-username=pimcore \
  --mysql-password=pimcore \
  --mysql-database=pimcore
```

When prompted:
- **Admin username:** Choose your admin username (e.g., `admin`)
- **Admin password:** Choose a secure password

> **Note:** This process can take up to 20 minutes as it creates the database schema and imports demo data.

### 8. Clear and Warm Up Cache

```bash
docker compose exec php bin/console cache:clear
docker compose exec php bin/console cache:warmup
```

### 9. Fix Dashboard Issues (if needed)

If you encounter serialization errors when logging into the admin panel, remove the corrupt dashboard file:

```bash
docker compose exec php rm /var/www/html/var/config/portal/dashboards_2.psf
```

### 10. Access the Application

- **Frontend:** http://localhost
- **Admin Panel:** http://localhost/admin
  - Use the credentials you created in step 7

## Troubleshooting

### Issue: Cannot access localhost

**Solution:** Check if nginx.conf is properly configured and containers are running.

```bash
docker ps
docker logs pimcore-trainning-nginx-1
docker logs pimcore-trainning-php-1
```

### Issue: Permission denied errors

**Solution:** Ensure proper permissions on var/ directory:

```bash
docker compose exec php chown -R www-data:www-data /var/www/html/var
docker compose exec php chmod -R 775 /var/www/html/var
```

### Issue: 500 Internal Server Error

**Solution:** Check PHP logs and clear cache:

```bash
docker compose exec php bin/console cache:clear
docker logs pimcore-trainning-php-1 --tail 50
```

### Issue: Dashboard serialization error

**Solution:** Remove corrupt dashboard files:

```bash
docker compose exec php find /var/www/html/var -name "*dashboard*" -type f -delete
```

## Stopping the Application

```bash
docker compose down
```

To stop and remove all data (including database):

```bash
docker compose down -v
```

## Restarting the Application

```bash
docker compose up -d
```

The application will remember all data as it's stored in Docker volumes.

## Useful Commands

### View logs
```bash
docker compose logs -f php
docker compose logs -f nginx
```

### Access PHP container shell
```bash
docker compose exec php bash
```

### Run Symfony console commands
```bash
docker compose exec php bin/console <command>
```

### Create a new admin user
```bash
docker compose exec php bin/console pimcore:user:create <username> <email> --admin
```

## Additional Resources

- [Pimcore Documentation](https://pimcore.com/docs/platform/)
- [Pimcore Demo Repository](https://github.com/pimcore/demo)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
