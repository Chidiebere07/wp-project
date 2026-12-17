FROM mysql:8.0
COPY my.cnf /etc/mysql/conf.d/my.cnf
RUN chmod 644 /etc/mysql/conf.d/my.cnf
ENV MYSQL_DATABASE=wordpress
ENV MYSQL_USER=wpuser
EXPOSE 3306
CMD ["mysqld"]