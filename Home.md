Requirements:

-docker/docker-composer

Build steps:

1. docker-compose build
2. docker-compose up -d
3. docker exec -it wlosy bash
4. cd ..
5. COMPOSER_MEMORY_LIMIT=-1 composer install
6. vendor/bin/drush cr
7. vendor/bin/drush config-set"system.site" uuid"14af50a8-4a0a-4c6d-983c-fa7f33e2c055" -y
8. vendor/bin/drush cim -y
9. vendor/bin/drush upwd admin password