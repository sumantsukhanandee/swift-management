# swift-management

## Installation Steps

### 1. Clone the repository
```bash
git clone https://github.com/sumantsukhanandee/swift-management.git
cd swift-management
```

### 2.Install dependencies
```bash
composer install
```

### 3. Copy the .env file
```bash
cp .env.example .env
```

### 4. Generate application key
```bash
php artisan key:generate
```

### 5. Configure environment variables
```bash
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database_name
DB_USERNAME=your_database_user
DB_PASSWORD=your_database_password

```

### 6. Run database migrations (and seeders if applicable)
```bash
php artisan migrate
```

### 7. Serve the application
```bash
php artisan serve
```