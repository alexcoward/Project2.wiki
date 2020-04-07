_If you are using Confluence in a production environment, it is important to take precautions to ensure that your users’ data is not lost. Confluence provides a scheduled XML backup. This backup method is only suitable for small sites, test sites, or in addition to database backups. A CRON job will allow automatic back up of a PostgreSQL database at a defined interval. Following is an outline of how to create database backups. PostgreSQL provides the pg_dump utility to simplify backing up a single database._


1.	First log in to the VM using SSH.

2.	Then change to the postgres user from the [database](https://github.com/alexcoward/Project2/wiki/Database-Server-Documentation) creation:

-       su postgres

3.	Create a password file named .pgpass in the /home directory to specify the database password. This password file is automatically referenced by the [pg_dump](https://www.postgresql.org/docs/9.3/app-pgdump.html) utility. Insert the following text into the .pgpass file. Replace dbname with the name of the database you want to back up, dbusername with a user who has access to the database (postgres), and password with the database user's password: 

-       #hostname:port:database:username:password
-       localhost:5432:dbname:dbusername:password

4.	Create a directory to store the automatic backups:

-       mkdir -p /home/postgres/backups

5.	Make sure .pgpass and the backup directory have the correct permissions set.

6.	Edit the crontab to create the new cron task:

-       crontab -e

7.	Create a cron job that runs the following command. The database will be backed up every Sunday at midnight and overwritten on the previous week’s backup. Replace dbusername with the user who has access to the database, replace dbname with the name of the database you want to back up, and replace path with the path where you want to store the database backup file:
 
-       0 0 * * SUN pg_dump -U dbusername dbname > /path/backup.pgsql
