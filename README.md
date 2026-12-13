# Craft CMS Template for Quant Cloud

[![Deploy to Quant Cloud](https://www.quantcdn.io/img/quant-deploy-btn-sml.svg)](https://dashboard.quantcdn.io/deploy/app/app-craft-cms)

A production-ready Craft CMS template for deploying to Quant Cloud.

## Features

- **Craft CMS 5.x** - The latest version of Craft CMS
- **PHP 8.4** - Modern PHP with Apache
- **PHP 8.5** images are also published: each tag has a `-php8.5` variant (for example `:latest-php8.5`). The tags without a suffix stay on PHP 8.4.
- **MySQL 8.4** - Production-ready database
- **Docker-based** - Consistent development and production environments
- **Quant Cloud optimized** - Pre-configured for Quant Cloud deployment

## Quick Start

### Deploy to Quant Cloud

Click the deploy button above to deploy this template directly to Quant Cloud.

### Local Development

1. Clone this repository:
   ```bash
   git clone https://github.com/quantcdn-templates/app-craft-cms.git
   cd app-craft-cms
   ```

2. Copy the environment file:
   ```bash
   cp docker-compose.override.yml.example docker-compose.override.yml
   ```

3. Generate a security key:
   ```bash
   # Use any secure random string generator
   openssl rand -base64 32
   ```
   Add the generated key to your `docker-compose.override.yml` as `CRAFT_SECURITY_KEY`.

4. Start the containers:
   ```bash
   docker-compose up -d
   ```

5. Wait for the containers to be ready, then access:
   - **Site**: http://localhost
   - **Control Panel**: http://localhost/admin

6. Log in as `admin`. If you did not set `CRAFT_ADMIN_PASSWORD` in `docker-compose.override.yml`, the first start generates a password and writes it to the log (`docker-compose logs craft | grep 'admin password'`).

## Secrets on Quant Cloud

When you deploy this template from the Quant dashboard, Quant Cloud generates these secrets for the production environment (see `quant/meta.json`):

- `CRAFT_SECURITY_KEY`: a unique key for each site.
- `CRAFT_ADMIN_PASSWORD`: the password of the first admin account (`admin`). The dashboard shows it to you **once**, at the end of the deployment. Save it, then change it after you log in.

Do not set these variables in `docker-compose.yml`. A value there overrides the generated secret, and every site from this template would share it.

If you deploy without the dashboard (for example, from your own GitHub workflow), set `CRAFT_SECURITY_KEY` as a secret on each environment before the first deployment (`openssl rand -hex 32`). If `CRAFT_ADMIN_PASSWORD` is not set, the first start generates a password and writes it to the container log. A new environment does not copy secrets from production: set its secrets before you deploy it.

To make a new security key, set a new `CRAFT_SECURITY_KEY` secret and redeploy. This ends all sessions, and data that Craft encrypted with the old key cannot be read.

## Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `CRAFT_ENVIRONMENT` | Environment name (dev, staging, production) | `production` |
| `CRAFT_SECURITY_KEY` | Security key for encryption (required, generated on Quant Cloud) | - |
| `CRAFT_ADMIN_USERNAME` | Username of the first admin account | `admin` |
| `CRAFT_ADMIN_PASSWORD` | Password of the first admin account (first install only, generated on Quant Cloud) | generated, written to the log |
| `CRAFT_ADMIN_EMAIL` | Email of the first admin account | `admin@example.com` |
| `CRAFT_APP_ID` | Application ID | `CraftCMS` |
| `CRAFT_DEV_MODE` | Enable development mode | `false` |
| `CRAFT_ALLOW_ADMIN_CHANGES` | Allow admin changes | `false` |
| `CRAFT_DISALLOW_ROBOTS` | Add X-Robots-Tag: none | `false` |
| `PRIMARY_SITE_URL` | Primary site URL | `http://localhost` |

### Database Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `CRAFT_DB_DRIVER` | Database driver (mysql/pgsql) | `mysql` |
| `CRAFT_DB_SERVER` | Database host | `db` |
| `CRAFT_DB_PORT` | Database port | `3306` |
| `CRAFT_DB_DATABASE` | Database name | `craft` |
| `CRAFT_DB_USER` | Database user | `craft` |
| `CRAFT_DB_PASSWORD` | Database password | `craft` |
| `CRAFT_DB_TABLE_PREFIX` | Table prefix | - |

## Project Structure

```
app-craft-cms/
├── Dockerfile                  # Docker image definition
├── docker-compose.yml          # Production configuration
├── docker-compose.override.yml.example  # Local dev template
├── quant/
│   ├── meta.json               # Quant Cloud metadata
│   ├── entrypoints.sh          # Container entrypoint script
│   ├── entrypoints/            # Additional entrypoint scripts
│   └── php.ini.d/              # Custom PHP configuration
├── .github/workflows/
│   └── build-deploy.yaml       # CI/CD workflow
└── src/
    ├── composer.json           # PHP dependencies
    ├── craft                   # Craft CLI
    ├── web/                    # Web root (document root)
    │   ├── index.php           # Front controller
    │   └── .htaccess           # Apache rewrite rules
    ├── config/
    │   ├── general.php         # General configuration
    │   ├── db.php              # Database configuration
    │   └── app.php             # Application configuration
    ├── modules/                # Custom modules
    ├── storage/                # Runtime storage (logs, cache, etc.)
    └── templates/              # Twig templates
```

## Customization

### Adding Plugins

1. Add plugins via Composer:
   ```bash
   docker-compose exec craft composer require craftcms/commerce
   ```

2. Install the plugin:
   ```bash
   docker-compose exec craft php craft plugin/install commerce
   ```

### Custom PHP Configuration

Add custom PHP settings by creating files in `quant/php.ini.d/`. These will be automatically loaded.

### Custom Entrypoints

Add startup scripts in `quant/entrypoints/` to run commands when the container starts (e.g., database migrations, cache clearing).

## Deployment

### GitHub Actions

The included workflow automatically:
1. Builds the Docker image
2. Pushes to Quant Cloud registry
3. Creates/updates environments based on branch names
4. Syncs databases for new environments

### Required Secrets

Configure these in your GitHub repository settings:
- `QUANT_ORGANIZATION` - Your Quant Cloud organization slug
- `QUANT_API_KEY` - Your Quant Cloud API key

## Resources

- [Craft CMS Documentation](https://craftcms.com/docs)
- [Quant Cloud Documentation](https://docs.quantcdn.io)
- [Twig Template Documentation](https://twig.symfony.com/doc/3.x/)

## License

This template is open-source. Craft CMS itself requires a license for pro features.

## Managed database TLS

Managed database connections verify the server certificate using the shared
`/opt/rds-ca-certs/rds-ca-cert-bundle.pem` trust bundle, matching Drupal.
Set `DISABLE_DB_TLS=true` only for a local development database.
