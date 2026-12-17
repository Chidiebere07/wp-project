FROM wordpress:6.7-apache
WORKDIR /var/www/html
COPY uploads.ini /usr/local/etc/php/conf.d/uploads.ini
RUN chown -R www-data:www-data /var/www/html
ENV WORDPRESS_DB_HOST=db
ENV WORDPRESS_DB_USER=wpuser
ENV WORDPRESS_DB_NAME=wordpress
EXPOSE 80
CMD ["apache2-foreground"]