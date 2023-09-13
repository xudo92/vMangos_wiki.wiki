This page describes very basic steps in setting up your own local server for educational purpose. It assumes that your operating system is Microsoft Windows 10. If you use other, then you probably proficient enough to set up MySQL on your own. As you get more experienced with it, you probably would do things differently. You can find more info in the documentation [for MySQL 8.0](https://dev.mysql.com/doc/refman/8.0/en/windows-install-archive.html).

# 1. Download database server

The recommended version of MySQL is 5.6.51. It is currently not supported, but it works good enough to stick with it.

Open [MysQL Product Archives](https://downloads.mysql.com/archives/community/) page

Select version 
Choose Product Version 5.6.51
Operating System: Microsoft Windows
OS Version: Choose value matching your operating system. This tutorial assumes it is 64-bit. It doesn't have to match of version of Visual Studio.

Click Download

Your browser will download file "mysql-5.6.51-winx64.zip". Unzip it in root of your disk C:\

Directory "C:\mysql-5.6.51-winx64\bin" should contain files mysql.exe and mysqld.exe

Copy file C:\mysql-5.6.51-winx64\my-default.ini to same directory with name "my.ini". It contains configuration for MySQL server.

# 2. Run server as service

Run windows command prompt with local administrator permissions.
> C:/mysql-5.6.51-winx64/bin/mysqld --install MySQL

Open list of Windows services.
![MySQL as windows service](images\MySQL_as_windows_service.png)
Find MySQL service. Press right mouse button on the line and choose "Start".

In next steps you will need to run SQL queries. There are multiple ways to do it. This tutorial assumes using MySQL command prompt. To open MySQL command prompt, open Windows command prompt and type
> C:/mysql-5.6.51-winx64/bin/mysql -u root --skip-password

You don't need local administrator permissions to do it. Command uses default user and password for MySQL with full permissions. You probably want to change its password for security reasons. To quit MySQL command prompt type \q.

# 3. Fill database with data

Once you've installed a MySQL server and created a user with full permissions which the emulator can use, you need to set up the following databases:

- _logs_

This is where log data is stored. To create it use the _logs.sql_ file.

- _realmd_

This is the login server database. Account data is stored here. To create it use the _logon.sql_ file.

- _characters_

This is where all data about characters is stored. To create it use the _characters.sql_ file.

- _mangos_

This is the world database. It contains all game content like items, creatures, texts, etc. To create and populate the world database, you must get the latest world db release from the [database repository](https://github.com/brotalnia/database). Clone it to directory "C:/vMangos_database". Or just download single latest file. Currently it is "world_full_14_june_2021.7z".

If you cloned vMangos/core repository to "C:/vMangos/core" path, then you should find required scripts in directory "C:/vMangos/core/sql".

Open MySQL command prompt and run following commands

    CREATE DATABASE logs;
    USE logs;
    source C:/vMangos/core/sql/logs.sql

It should write multiple rows like "Query OK, 0 rows affected (0.00 sec)".

Commands to set up realmd database:

    CREATE DATABASE realmd;
    USE realmd;
    source C:/vMangos/core/sql/logon.sql

Commands to set up character database:

    CREATE DATABASE characters;
    USE characters;
    source C:/vMangos/core/sql/characters.sql

Set up world database:

    CREATE DATABASE mangos;
    USE mangos;
    source C:/vMangos_database/world_full_14_june_2021.sql

# 4. Apply recent updates

After creating all the databases, you must apply any updates since the last major database release. These updates are referred to as migrations. You will find them in _sql\migrations_ inside the repository. For your convenience, there is a batch script that can be used to merge all migrations into a single file for each database. The world database is updated most often, so you are guaranteed to find an sql file that has to be applied to it. If you fail to apply any updates, the server will print the id of the migrations you are missing and refuse to start.

To prepare single migration file, open Windows command prompt and run
> C:\vMangos\core\sql\migrations>merge.bat

It will produce files
- characters_db_updates.sql
- logon_db_updates.sql
- logs_db_updates.sql
- world_db_updates.sql

Run those sql scripts in MySQL command prompt:

    USE characters;
    source C:\vMangos\core\sql\migrations\characters_db_updates.sql
    USE realmd;
    source C:\vMangos\core\sql\migrations\logon_db_updates.sql
    USE logs;
    source C:\vMangos\core\sql\migrations\logs_db_updates.sql
    USE mangos
    source C:\vMangos\core\sql\migrations\world_db_updates.sql

# 5. Make database user for vMangos server

Then use following queries to create user and grant him required permissions:

    CREATE USER 'mangos'@'localhost' IDENTIFIED BY 'mangos_pass';
    GRANT SELECT, INSERT, UPDATE, DELETE ON characters.* to 'mangos'@'localhost';
    GRANT SELECT, INSERT, UPDATE, DELETE ON realmd.* to 'mangos'@'localhost';
    GRANT SELECT, INSERT, UPDATE, DELETE ON logs.* to 'mangos'@'localhost';
    GRANT SELECT, INSERT, UPDATE, DELETE ON mangos.* to 'mangos'@'localhost';
