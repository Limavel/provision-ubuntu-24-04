# Limavel Provision

- OS: Ubuntu 24.04
- Compatible images:
    - https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-arm64.img


## Optional features

- mariadb
- mysql
- postgresql
- ohmyzsh
- mailpit
- mongodb
- webdriver
- valkey


## Webservers

- nginx (default)
- apache
- frankenphp (classic mode)
- frankenphp_worker (worker mode)
- none (no webserver is installed)

FrankenPHP serves all sites with one PHP version (8.2 to 8.5). Worker mode requires Laravel Octane in the project (`php artisan octane:install --server=frankenphp`); sites without `public/frankenphp-worker.php` are served in classic mode. Edits made inside the VM restart the workers automatically; after editing on macOS, run `reload-workers`.
