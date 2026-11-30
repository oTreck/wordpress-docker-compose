# WordPress Docker Dev Server

![WordPress Docker Dev Server](https://raw.githubusercontent.com/oTreck/wordpress-docker-compose/main/doc/repro-hero.png)

A reusable Docker Compose environment for local WordPress development and self-hosted development servers, with step-by-step installation instructions for AI coding agents.

I put this setup together for my own WordPress projects to avoid repeating the same configuration work. It provides WordPress, MySQL, phpMyAdmin and WP-CLI in one environment that can run on a workstation or a dedicated development machine.

**Development only:** This project is intended for local development and trusted private networks. It is not a production-ready hosting stack.

## Features

- WordPress with Apache and PHP 8.4
- MySQL 8.4 LTS with persistent database storage
- Dedicated WordPress database user instead of root
- phpMyAdmin for database administration
- On-demand WP-CLI service
- Configurable host IP, ports and WordPress URL
- Database health check and service startup dependencies
- Host-mounted WordPress files for direct theme and plugin development
- Separate PHP and phpMyAdmin configuration files
- Image version branches configured through environment variables

## Requirements

- Docker Engine or Docker Desktop
- Docker Compose v2 (`docker compose`)
- Free host ports (7555 and 7556 by default)
- A text editor and a web browser

## AI-assisted setup

The repository includes [`AGENTS.md`](AGENTS.md), a setup guide for coding agents such as Codex. It explains how to inspect the environment, configure local access, generate database credentials safely, start the services and verify the installation without deleting existing data.

Open the cloned repository in your coding agent and use this prompt:

> Read AGENTS.md and README.md. Set up this WordPress development environment on the current machine. Preserve existing data, use local-only access by default, verify the database and WordPress, and report the browser URL and any remaining installation steps. Do not expose credentials or publish services to the internet.

For a dedicated development server, explicitly tell the agent which LAN address or SSH tunnel URL you intend to use. The agent needs a shell on the target machine with Docker access; `AGENTS.md` does not provide remote access by itself.

## Getting started

### 1. Configure the environment

Clone or download this repository and open its directory. Then run:

```bash
cp env.example .env
```

Open `.env` and replace both database password placeholders with distinct, strong passwords. Use URL-safe random passwords, or ensure special characters are quoted correctly for Compose. Never commit `.env`.

For local development on the same machine, use:

```dotenv
IP=127.0.0.1
PORT=7555
PMA_PORT=7556
WP_URL=http://127.0.0.1:7555
```

For a dedicated development server on a trusted LAN, use its actual LAN address (the following is only an example):

```dotenv
IP=192.168.1.100
PORT=7555
PMA_PORT=7556
WP_URL=http://192.168.1.100:7555
```

Alternatively, `IP=0.0.0.0` binds the published ports to all IPv4 interfaces. Restrict access using appropriate host/network firewall rules and never expose phpMyAdmin or this development stack directly to the internet. Prefer a VPN for remote access. `WP_URL` must be a real address reachable from the browser, including the port; never use `0.0.0.0` or `SERVER-IP` as the website URL.

### 2. Start the stack

```bash
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
```

MySQL initializes the database and application user on first startup. WordPress and phpMyAdmin wait for the database health check. WP-CLI is not started as a permanent service.

### 3. Install WordPress

Open the WordPress URL configured in `.env` and follow the installation wizard. For the default local configuration:

| Service | Address |
| --- | --- |
| WordPress | http://127.0.0.1:7555/ |
| WordPress admin | http://127.0.0.1:7555/wp-admin/ |
| phpMyAdmin | http://127.0.0.1:7556/ |
| MySQL | `db:3306` (Docker network only) |

Use the database user and password configured in `.env` to access the application database in phpMyAdmin. WordPress administrator credentials are created separately in the installation wizard.

## Configuration

| Variable | Purpose | Example/default |
| --- | --- | --- |
| `COMPOSE_PROJECT_NAME` | Compose project name | `apcept` |
| `IP` | Host bind address for published ports | `127.0.0.1` |
| `PORT` | WordPress host port | `7555` |
| `PMA_PORT` | phpMyAdmin host port | `7556` |
| `WORDPRESS_IMAGE` | WordPress image | `wordpress:php8.4-apache` |
| `WPCLI_IMAGE` | CLI image | `wordpress:cli-php8.4` |
| `MYSQL_IMAGE` | MySQL image | `mysql:8.4` |
| `PMA_IMAGE` | phpMyAdmin image | `phpmyadmin:5.2-apache` |
| `DB_NAME` | Database name | `wordpress` |
| `DB_USER` | WordPress database user | `apcept` |
| `DB_PASSWORD` | Application database password | Set locally |
| `DB_ROOT_PASSWORD` | MySQL root password | Set locally |
| `WP_URL` | Browser-accessible WordPress URL | `http://127.0.0.1:7555` |
| `WP_ENVIRONMENT_TYPE` | WordPress environment | `development` |
| `WP_DEBUG` | WordPress debugging | `1` |
| `PMA_UPLOAD_LIMIT` | phpMyAdmin upload limit | `256M` |

Image tags select version branches, not immutable image digests. Review updates before pulling new images. The default configuration enables WordPress debugging and writes debug output to `wp-app/wp-content/debug.log` instead of displaying it in pages. The supplied PHP configuration sets a 512 MB PHP memory limit and a 256 MB file upload limit.

## Project structure

```text
.
├── compose.yml
├── env.example
├── .gitignore
├── LICENSE
├── README.md
├── AGENTS.md
├── config/
│   ├── wp_php.ini
│   ├── pma_php.ini
│   └── pma_config.php
├── doc/                    # README assets
│   └── repro-hero.png
├── wp-app/                 # Generated / local WordPress files
└── wp-data/                # Optional local database initialization files
```

`wp-app/`, `wp-data/` and `.env` are intentionally excluded from version control. The MySQL database persists in the named volume `db_data_84` (with the Compose project-name prefix). WordPress files persist in the host directory `wp-app/`.

## Development workflow

Edit themes and plugins directly in the mounted WordPress directory:

```text
wp-app/wp-content/themes/
wp-app/wp-content/plugins/
```

For reusable themes and plugins, keep their source in separate repositories or add explicit bind mounts for their source directories to both `wp` and `wpcli`. No custom theme or plugin is included in this environment.

## WP-CLI

The `wpcli` service uses the same WordPress files and database configuration as the web service. Run it when needed:

```bash
docker compose run --rm wpcli core version
docker compose run --rm wpcli plugin list
docker compose run --rm wpcli theme list
docker compose run --rm wpcli core is-installed
```

The CLI runs as UID/GID `33:33` in the supplied configuration. If it cannot write to a bind-mounted directory, check host file ownership and permissions rather than making files world-writable.

## Useful commands

```bash
# Start / resume services
docker compose up -d

# View service status
docker compose ps

# Follow logs
docker compose logs -f wp db

# Stop without removing containers
docker compose stop

# Remove containers and networks (keep data)
docker compose down
```

Do not use `docker compose down -v` unless you intend to delete the database volume. Back up the database and WordPress files before upgrades or migrations.

## Database backup and initialization

Create a logical database dump outside the initialization directory:

```bash
mkdir -p backups
docker compose exec -T db sh -c \
  'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysqldump -uroot --single-transaction --no-tablespaces "$MYSQL_DATABASE"' \
  > backups/wordpress.sql
```

The `wp-data/` directory is mounted into `/docker-entrypoint-initdb.d` and can be used for compatible MySQL initialization scripts or SQL dumps. These are processed only when a new database volume is initialized. Do not expect changes to `.env` to recreate database users or change existing passwords. Migrate data explicitly; never reuse an incompatible newer MySQL data directory with MySQL 8.4.

## Troubleshooting

- **Missing environment variables:** Check that `.env` exists, is not empty and is located next to `compose.yml`. Save editor changes before running Compose.
- **Wrong Docker images:** Run `docker compose --profile tools config --images` and check `compose.yml` and `.env`.
- **Database connection error:** Check `docker compose ps`, `docker compose logs db` and the database credentials. Existing installations may also have fixed values in `wp-app/wp-config.php`.
- **Redirect to the wrong host:** Set `WP_URL` to the actual browser-accessible address, then run `docker compose up -d --force-recreate wp`. Check for hard-coded `WP_HOME` and `WP_SITEURL` in an existing `wp-config.php`. For migrated sites, review stored URLs in the database as well.
- **Apache ServerName warning:** The `AH00558` message is normally non-fatal in this setup.

## Security and scope

This setup is intended for development. It deliberately omits production hardening, HTTPS termination, public access controls and automated backups. Use it on your own machine or a restricted private network, and do not publish secrets, database dumps, uploads or debug logs. Evaluate a separate hardened deployment architecture for production use.

## Credits and license

Adapted from [nezhar/wordpress-docker-compose (WPDC)](https://github.com/nezhar/wordpress-docker-compose). The original project provided the starting point for the Docker Compose environment. This variant adds version-branch configuration, a dedicated application database account, health checks, on-demand WP-CLI and configurable WordPress URLs for development servers. This repository also includes an agent-oriented installation guide.

The upstream MIT license and copyright notice are retained in `LICENSE`.

A personal CodeConcept by [APCEPT](https://www.apcept.de/).