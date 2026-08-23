# Bitbucket Pipelines PHP 8.5 image

[![](https://images.microbadger.com/badges/version/pyguerder/bitbucket-pipelines-php85.svg)](https://microbadger.com/images/pyguerder/bitbucket-pipelines-php85 "Get your own version badge on microbadger.com") [![](https://images.microbadger.com/badges/image/pyguerder/bitbucket-pipelines-php85.svg)](https://microbadger.com/images/pyguerder/bitbucket-pipelines-php85 "Get your own image badge on microbadger.com")

## Based on Ubuntu 24.04

### Packages installed

- `php8.5-zip`, `php8.5-xml`, `php8.5-mbstring`, `php8.5-curl`, `php8.5-json`, `php8.5-imap`, `php8.5-mysql`, `php8.5-tokenizer`, `php8.5-intl`, `php8.5-soap`, `php8.5-pdo`, `php8.5-cli`, `php8.5-apcu`, `php8.5-redis`, `php8.5-sqlite3` and `php8.5-gd`
- wget, curl, unzip
- Composer 2
- Mysql 8
- Node 22 + Yarn

### Sample `bitbucket-pipelines.yml`

```YAML
image: pyguerder/bitbucket-pipelines-php85
pipelines:
  default:
    - step:
        script:
          - service mysql start
          - mysql -h localhost -u root -proot -e "CREATE DATABASE test;"
          - composer install --no-interaction --no-progress --prefer-dist
          - ./vendor/phpunit/phpunit/phpunit -v --coverage-text --colors=never --stderr
```
