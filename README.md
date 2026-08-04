# IT302 Docker Setup

Simple Docker-based PHP app stack with Nginx, PHP-FPM, MySQL, and Redis.

## Structure

- `docker-compose.yml`
- `app/`
  - `index.php`
- `nginx/`
  - `conf.d/`
    - `default.conf`
  - `ssl/`
- `php/`
  - `Dockerfile`
  - `conf.d/`
    - `php.ini`
- `mysql/`
  - `data/`
  - `init/`
- `redis/`
  - `data/`
- `workspace/`
  - `.bashrc`
  - `.gitconfig`

## Notes

- `app/index.php` displays `phpinfo()`.
- `nginx/conf.d/default.conf` is configured for PHP-FPM.
- `php/conf.d/php.ini` contains PHP configuration.
- `mysql/data/` and `redis/data/` are persistent storage directories.
