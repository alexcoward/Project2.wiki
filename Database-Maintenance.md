**VM Specifications**

Architecture: 64-bit architecture
OS: Ubuntu 16.04


1.	Auto Vacuum Daemon.

In the default PostgreSQL configuration, the AUTOVACUUM daemon is enabled and all required configuration parameters are set as needed. The daemon will run VACUUM and ANALYZE at regular intervals. VACUUM reclaims storage occupied by dead records. ANALYZE collects statistics about the contents of all or several columns in a table or entire database. To confirm whether the daemon is running, you can check the process list. Log in to the VM using SSH.

-       ps aux|grep autovacuum|grep -v grep

2.	Reindex. Frequency: at least once per week.

Scheduled index optimization performed after a Full backup can dramatically increase the size of the subsequent differential and log backup records. REINDEX rebuilds an existing index or all indexes for a table or entire database. In order to keep the database in good shape, it is recommended to run the REINDEX action during a system maintenance window. This operation locks tables. Log in to the VM using SSH. Change to the postgres user from the [database](https://github.com/alexcoward/Project2/wiki/Database-Server-Documentation) creation:

-       su postgres
-       REINDEX SYSTEM <database name>

3.	Log File Maintenance.

There is a built-in log rotation facility, which you can use by setting the configuration parameter logging_collector to on in postgresql.conf. Scroll down to the ERROR REPORTING AND LOGGING section.

-       log_destination = 'csvlog' 
        logging_collector = on 
        log_directory = 'pg_log' 
        log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'

Restart the PostgreSQL service so that these settings will take effect. 

-       sudo service postgresql restart       




in the /home directory to specify the database password. This password file is automatically referenced by the [pg_dump](https://www.postgresql.org/docs/9.3/app-pgdump.html) utility. Insert the following text into the .pgpass file. Replace dbname with the name of the database you want to back up, dbusername with a user who has access to the database (postgres), and password with the database user's password: 

-       #hostname:port:database:username:password
-       localhost:5432:dbname:dbusername:password
 
