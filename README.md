# Symfony PHP Scaffold

A production-ready Symfony application scaffold with PHP 8.2, Doctrine, Docker, and comprehensive development tools.

## Features

- **Symfony 6.4** with PHP 8.2
- **Doctrine ORM** with PostgreSQL support
- **Docker & Docker Compose** for development and production
- **Health check endpoint** at `/healthz`
- **Code quality tools**: PHP-CS-Fixer, PHPStan
- **Testing**: PHPUnit with test suite
- **CI/CD**: GitHub Actions workflow
- **Development tools**: Maker Bundle, Web Profiler

## Requirements

- PHP 8.2 or higher
- Composer
- Docker & Docker Compose (for containerized development)
- PostgreSQL 15 (for native development)

## Quick Start

### Using Docker (Recommended)

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd symfony-scaffold
   ```

2. **Start the application**
   ```bash
   docker compose up -d
   ```

3. **Access the application**
   - Application: http://localhost:8080
   - Health check: http://localhost:8080/healthz

4. **Run database migrations**
   ```bash
   docker compose exec php php bin/console doctrine:migrations:migrate
   ```

### Native Development

1. **Install dependencies**
   ```bash
   composer install
   ```

2. **Set up environment**
   ```bash
   cp .env.local.example .env.local
   # Edit .env.local with your database configuration
   ```

3. **Create database and run migrations**
   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:migrations:migrate
   ```

4. **Start the development server**
   ```bash
   composer start
   ```

## Environment Configuration

### Required Environment Variables

- `APP_ENV`: Application environment (dev, prod, test)
- `APP_SECRET`: Secret key for Symfony
- `DATABASE_URL`: Database connection string

### Environment Files

- `.env`: Default environment variables
- `.env.local`: Local overrides (not committed)
- `.env.local.example`: Example local configuration

## Development

### Available Commands

```bash
# Start development server
composer start

# Run tests
composer test

# Code style checking
composer cs:check

# Fix code style
composer cs:fix

# Static analysis
composer stan
```

### Database Management

```bash
# Create database
php bin/console doctrine:database:create

# Run migrations
php bin/console doctrine:migrations:migrate

# Create new migration
php bin/console doctrine:migrations:diff

# Generate entity
php bin/console make:entity
```

### Testing

```bash
# Run all tests
composer test

# Run specific test
php bin/phpunit tests/Controller/HealthcheckControllerTest.php

# Generate test coverage
php bin/phpunit --coverage-html coverage
```

## Code Quality

### PHP-CS-Fixer

The project uses PHP-CS-Fixer to maintain consistent code style.

- Check style: `composer cs:check`
- Fix style: `composer cs:fix`

### PHPStan

Static analysis is performed using PHPStan at maximum level.

- Run analysis: `composer stan`

## Docker Services

The Docker Compose setup includes three services:

1. **PHP**: PHP 8.2-FPM with required extensions
2. **Nginx**: Web server serving the application on port 8080
3. **PostgreSQL**: Database server on port 5432

### Docker Commands

```bash
# Start all services
docker compose up -d

# View logs
docker compose logs -f

# Execute commands in PHP container
docker compose exec php php bin/console list

# Stop services
docker compose down

# Rebuild containers
docker compose build --no-cache
```

## API Endpoints

### Health Check

- **URL**: `GET /healthz`
- **Response**: `{"status":"ok"}`
- **Status Code**: 200

## Project Structure

```
├── bin/                    # Console scripts
├── config/                 # Configuration files
├── docker/                 # Docker configuration
├── migrations/             # Doctrine migrations
├── public/                 # Web root
├── src/
│   ├── Controller/         # Controllers
│   ├── Entity/             # Doctrine entities
│   └── Kernel.php          # Application kernel
├── tests/                  # Test files
├── vendor/                 # Composer dependencies
├── .env                    # Environment variables
├── .env.local.example      # Example local configuration
├── docker-compose.yml      # Docker Compose configuration
├── Dockerfile              # Docker image configuration
├── composer.json           # Composer configuration
└── README.md               # This file
```

## CI/CD

The project includes a GitHub Actions workflow that runs on every push and pull request:

- PHP 8.2 setup with required extensions
- Composer dependency installation with caching
- Code style checking (PHP-CS-Fixer)
- Static analysis (PHPStan)
- Unit tests (PHPUnit)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and code quality checks
5. Submit a pull request

## License

This project is proprietary.