# docker/php/Dockerfile

# Usa una imagen base de PHP con Apache
FROM php:7.4-apache 

# Instala las extensiones de MySQL que tu código (db.php) necesita
RUN docker-php-ext-install mysqli pdo pdo_mysql 

# Habilita el módulo de reescritura de Apache
RUN a2enmod rewrite

# ⚠️ QUITA CUALQUIER LÍNEA 'COPY' o 'ADD' DE ARCHIVOS DE PROYECTO.
#    El volumen en docker-compose.yml ya manejará la copia.