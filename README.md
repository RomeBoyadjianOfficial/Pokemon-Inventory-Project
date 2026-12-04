# Poke-Inv — Pokémon TCG Inventory Management

A PHP + MySQL inventory dashboard built on the existing `pokemon` database schema. Includes product listing, live summary cards, search, category/stock filters, create/edit/delete product operations, and CSV export.

## Features

- Dashboard summary: product count, units in stock, stock value, low-stock count.
- Product table connected to MySQL through PDO.
- Add, edit, and delete products using JSON API endpoints.
- Search by product, era/category, supplier, type, or ID.
- Filter by era and stock status.
- Export the current filtered inventory to CSV.
- Responsive desktop and mobile layout.
- Prepared SQL statements, server-side validation, and HTML escaping.

## Requirements

- PHP 8.1+ with PDO MySQL enabled.
- MySQL or MariaDB.
- Apache (XAMPP is an easy local setup).
- Import `database/pokeinv.sql`.

## Run with XAMPP on Windows

1. Extract this folder into `C:\\xampp\\htdocs\\Pokemon-Inventory-Project`.
2. Start **Apache** and **MySQL** in the XAMPP Control Panel.
3. Open HeidiSQL or phpMyAdmin and import `database/pokeinv.sql`. It creates the `pokemon` database and tables.
4. Check `config/database.php`. Defaults match the original project: host `localhost`, port `3307`, database `pokemon`, username `root`, password `root`. Change these to match your own MySQL setup. Many XAMPP installs use port `3306` and an empty root password.
5. Open `http://localhost/Pokemon-Inventory-Project/`.

If your XAMPP Apache uses a different port, use that port in the URL. If your MySQL server uses port `3306`, update `DB_PORT` in the config or change `$port`.

## API routes

All routes use `api/products.php`:

| Method | Purpose | Request body |
|---|---|---|
| `GET` | Read products and summary | none |
| `POST` | Create a product | JSON product fields |
| `PUT` | Update a product | JSON product fields plus `product_id` |
| `DELETE` | Delete a product | JSON `{ "product_id": 1 }` |

`api/options.php` returns categories and suppliers for form dropdowns.

Product fields: `product_name` (required), `category_id`, `supplier_id`, `product_type`, `quantity` (required non-negative integer), `price` (required non-negative number), `description`.

## Database settings

For local development, edit `config/database.php`. It also supports environment variables:

- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASS`

Never commit production credentials or API keys to GitHub. The bundled credentials are development defaults from the original project and should be changed to match your machine.

## Important notes

- Prices are displayed as USD because the original dashboard labels them `Price (USD)`. If you want another currency, update the labels and formatting.
- Product delete is permanent.
- This is a local project starter, not a production-hardened multi-user system. Before public deployment, add authentication/authorization, CSRF protection for browser sessions, rate limiting, and deployment-specific secrets.
- `database/testquery.sql` is a small test schema and should not be imported after the main `database/pokeinv.sql` unless you intentionally want to test separately.


# Pokémon Inventory Project

A PHP-based Pokémon inventory management website using MariaDB/MySQL.

## 1. Prerequisites

Install the following tools:

- Git: https://git-scm.com/downloads
- XAMPP: https://www.apachefriends.org/
- Visual Studio Code (recommended): https://code.visualstudio.com/

For public deployment, use a hosting provider that supports PHP, PDO MySQL, and MariaDB/MySQL.

## 2. Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/RomeBoyadjianOfficial/Pokemon-Inventory-Project.git
cd Pokemon-Inventory-Project
```

## 3. Run Locally Using XAMPP

1. Place the project folder inside XAMPP's `htdocs` directory.
2. Open the XAMPP Control Panel.
3. Start Apache and MySQL/MariaDB.
4. Confirm the database port matches the project's configuration. The current development setup uses port `3307`.

## 4. Set Up the Database

1. Open phpMyAdmin at `http://localhost/phpmyadmin/`.
2. Create a database named `pokemon`.
3. Import the project's database schema SQL file to create the required tables.
4. Configure the database connection for your local environment.

If the repository does not include a database schema file, contact the project maintainer for the required database setup.

## 5. Configure the Database Connection

Open:

`config/database.php`

Set the appropriate values for:

- Host
- Port
- Database name
- Username
- Password

For the current local XAMPP setup:

- Host: `127.0.0.1`
- Port: `3307`
- Database: `pokemon`
- Username: `root`
- Password: empty, if configured that way locally

Do not use these development credentials in production. Never commit real passwords or API keys to GitHub.

## 6. Launch the Local Website

Open your browser and visit:

`http://localhost/Pokemon-Inventory-Project/`

This URL works only on the computer running the local web server.

## 7. Deploy the Website Publicly

To make the website accessible through a public URL:

1. Choose a PHP-compatible hosting provider.
2. Create a hosted MariaDB/MySQL database.
3. Upload the project files or connect the hosting service to the GitHub repository.
4. Configure the correct public web root and PHP version.
5. Import the database schema and any required safe sample data.
6. Configure production database credentials using the hosting provider's environment-variable or secret-management settings.
7. Verify that PDO MySQL is enabled and the application can connect to the hosted database.
8. Test the inventory pages and database operations.
9. Enable HTTPS.
10. Share the public URL provided by the hosting provider.

Public deployment is not complete until the application and database have been configured and tested on the host.

## 8. Contributing

1. Create a feature branch.
2. Make and test your code changes.
3. Commit your changes.
4. Push your branch to GitHub.
5. Create a Pull Request for review and approval.

Example:

```bash
git switch -c feature/your-change
git add .
git commit -m "Describe your changes"
git push -u origin feature/your-change
```

## 9. Security

- Never commit passwords, API keys, or private customer data.
- Do not expose database credentials in public repositories.
- Use a restricted database account for production.
- Keep backups secure and outside the public web directory.
- Do not expose configuration files or database exports through the public website.

## Project Status

Development project. Public hosting and database configuration must be completed separately before the website can be accessed by external users.