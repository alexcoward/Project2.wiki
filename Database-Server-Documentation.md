_The following describes how to install and configure PostgreSQL 10 for small or medium sized Confluence sites on a Linux server virtual machine. Atlassian supports running Confluence in a [virtualized environment](https://confluence.atlassian.com/doc/running-confluence-in-a-virtualized-environment-200709958.html) but does not offer support for problems which are related to the environment itself._

**VM Specifications**

Architecture: 64-bit architecture
OS: Ubuntu 16.04

To run Confluence in production you'll need an external database. Atlassian’s recommended database engine for Confluence is PostgreSQL. PostgreSQL is a powerful open source object-relational database system.

     [Server Hardware Requirements](https://confluence.atlassian.com/doc/server-hardware-requirements-guide-30736403.html)

**Minimum hardware requirements**

-	CPU: Quad core 2GHz+ CPU
-	RAM: 6GB
-	Minimum database space: 10GB 

**Hard disk requirements**

-	All page content is stored in the database, while attachments are stored in the file system. The more attachments you have, the more disk space you will require.

1.	Update system. It is recommended to update your current system packages if it is a new server instance.

o	sudo apt update
o	sudo apt -y install vim bash-completion wget
o	sudo apt -y upgrade

A reboot is necessary after an upgrade.

o	sudo reboot

2.	Add PostgreSQL 10 repository. Import GPG key, update package lists, and add PostgreSQL 10 repository into Ubuntu machine.

o	wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add –
o	sudo apt-get -y update
o	echo "deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main" | sudo tee  /etc/apt/sources.list.d/pgdg.list

The repository added contains many different packages including third party addons. They include:

o	postgresql-client
o	postgresql
o	libpq-dev
o	postgresql-server-dev
o	pgadmin packages

3.	Install PostgreSQL 10 and a -contrib package that adds some additional utilities and functionality.

o	sudo apt-get install postgresql-10 postgresql-contrib

4.	Creating PostgreSQL Linux User Password. The default role for PostgreSQL is called postgres which was created during installation. The postgres user should not be used for other purposes (e.g. connecting to other networks). Doing so presents a serious risk to the security of your databases. After installing PostgreSQL, it’s a good idea to create / change the default PostgreSQL user password. After setting a new password, every time you want to access PostgreSQL interactive shell, you’ll be prompted to confirm the password. Run the commands below to create/change the user password in the bash shell and not PostgreSQL interactive shell:

o	sudo passwd postgres

5.	Accessing PostgreSQL. Now that PostgreSQL is installed, to access its interactive shell and manage databases, you need to log in as the postgres user. To do that run the commands below:

o	sudo su -l postgres

Use the psql command in an interactive shell when you want to create and manage PostgreSQL databases.

o	Psql

Set password for DB administrator (postgres)

o	su - postgres
o	psql -d template1 -c "ALTER USER postgres WITH PASSWORD 'newpassword';"

Note that this user is distinct from the postgres Linux user. The Linux user is used to access the database, and the PostgreSQL user is used to perform administrative tasks on the databases. The password set in the previous step will be used to connect to the database via the network.

6.	Create a database and user. 

o	createdb db_name;
o	createuser user_name;
o	GRANT ALL ON db_name to user_name;

7.	Allow remote connections to PostgreSQL database server. 

Change the listen address:

o	vim /etc/postgresql/9.4/main/postgresql.conf

Search for listen_addresses and set it to ‘*’ for any IP address or if you want to set connection restrictions you can use a comma separated list of addresses.

Allow remote access:

o	vim /etc/postgresql/9.4/main/pg_hba.conf

To allow connections from absolutely any address with password authentication add this line at the end of pg_hba.conf file:

o	host     all     all     0.0.0.0/0     md5

Restart Postgres so the changes take effect:

o	sudo systemctl restart postgresql

8.	[Install Confluence](https://github.com/alexcoward/Project2/wiki/Application-Server-Documentation)

9.	Enter database details. The Confluence setup wizard will guide you through the process of connecting Confluence to your database. Be sure to select "My own database". 

Use a JDBC connection (default)

JDBC is the recommended method for connecting to your database. The Confluence setup wizard will provide you with two setup options:
o	Simple - this is the most straightforward way to connect to your database.
o	By connection string - use this option if you want to specify additional parameters and are comfortable constructing a database URL. 

Depending on the setup type, you'll be prompted for the following information.

![Database Details](https://github.com/alexcoward/Project2/blob/master/DatabaseConfig.png)

10.	  Test your database connection. In the database setup screen, hit the Test connection button to check:

o	that Confluence can connect to your database server
o	that the database character encoding is correct
o	that your database user has appropriate permissions for the database

Once the test is successful, hit Next to continue with the Confluence setup process. 
