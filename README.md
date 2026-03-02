# WordPress Deployment on EC2 (Nginx + PHP-FPM + MySQL)

## Architecture
EC2 (Ubuntu 24.04)
- Nginx (Web Server)
- PHP-FPM (Application Layer)
- MySQL (Database)
- WordPress (CMS)

## Public Access
http://13.201.225.111

## Steps Performed
1. Installed MySQL and PHP-FPM
2. Configured Nginx server block
3. Created database and user
4. Configured wp-config.php
5. Deployed WordPress in /var/www/wordpress

## Nginx Config Location
/etc/nginx/sites-available/wordpress
