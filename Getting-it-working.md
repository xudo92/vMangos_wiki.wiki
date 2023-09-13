Before doing steps in this tutorial, you should compile server. Here are guides to do this:
* [Compiling on Windows](https://github.com/vmangos/wiki/wiki/Compiling-on-Windows)
* [Compiling on Linux](https://github.com/vmangos/wiki/wiki/Compiling-on-Linux)
  
As a result doing steps of windows compile guide you should have created directory "C:/vMangos/out". Consider it main server folder.

## 1. Copying the dependencies

The first thing to do after compiling the core is to copy over the dependencies you used to build it. Go to _C:\ACE_wrappers\lib_ and copy _ACE.dll_ to the main server folder "C:\vMangos\out".

Now you need to do the same for TBB. Since we didn't need to build TBB ourselves, it comes with multiple versions of the dlls for every platform and version of Visual Studio. Go to _C:\tbb\bin_ and then into either _ia32_ if you compiled for x86, or into _intel64_ if you targeted x64 instead. Inside there you will see a folder for every version of Visual Studio. You need the 2015 dlls, which are inside the _vc14_ folder. Copy all dll files from there and paste them in the main server folder like you did with ACE.

Check list of files in main server folder "C:/vMangos/out":
- ACE.dll
- dbghelp.dll
- libeay32.dll
- libmySQL.dll
- mangosd.conf.dist
- mangosd.exe
- mapextractor.exe
- MoveMapGen.exe
- realmd.conf.dist
- realmd.exe
- run-mangosd
- tbb.dll
- tbbmalloc.dll
- tbbmalloc_debug.dll
- tbbmalloc_proxy.dll
- tbbmalloc_proxy_debug.dll
- tbb_debug.dll
- tbb_preview.dll
- tbb_preview_debug.dll
- vmap_assembler.exe
- vmapextractor.exe

## 2. Extracting data from the client

The server requires a large amount of data from the client in order to operate. That includes DBC, Map, VMap and MMap files. To extract all that data you need extractors. You can compile them yourself by selecting the _USE_EXTRACTORS_ option when configuring in CMake. Alternatively you can download all the required files from the internet.

You need to copy following files from "C:/vMangos/out" to your World of Warcraft 1.12.1 game folder. This tutorial assumes that it is "C:/Games/World Of Warcraft 1.12.2".
- ACE.dll
- libeay32.dll
- mapextractor.exe
- MoveMapGen.exe
- tbbmalloc.dll
- vmap_assembler.exe
- vmapextractor.exe

There is a separate extractor for everything. You must run them in the following older, and wait for each one to complete before starting the next extractor.

- _mapextractor.exe_ This is will extract the dbc and map files. It will produce directories:
  - "C:/Games/World Of Warcraft 1.12.2/Buildings"
  - "C:/Games/World Of Warcraft 1.12.2/maps"
  - "C:/Games/World Of Warcraft 1.12.2/Cameras"
  - "C:/Games/World Of Warcraft 1.12.2/dbc"

- _vmapextractor.exe_ This will extract the raw visual map files.

- _vmap_assembler.exe_ This will convert the vmaps into a usable format. It will produce directory "C:/Games/World Of Warcraft 1.12.2/vmaps".

- _MoveMapGen.exe_ This will generate movement maps, so that creatures can navigate all the map geometry properly. It will produce directory "C:/Games/World of Warcraft 1.12.2/mmaps". This is an optional step and it takes a very long time to complete. Be prepared to wait several hours for it to finish. If you choose to skip generating movement maps, mobs will chase their target in a straight line and things like fear movement will not work. If you get an error saying the "mmaps" folder does not exist when running the extractor, just create it yourself.

Once you've extracted everything, move the "dbc", "maps", "vmaps" and "mmaps" folders over to your server directory. The "Buildings" folder is not needed and can be deleted safely.

Note that the dbc path must also include the build number of the client from which the files were extracted. If you are unsure what is the exact build, you can see it in the lower left corner of the login screen. The build number of the 1.12.1 client is 5875.

Check list of directories in main server folder "C:/vMangos/out":
- 5875/dbc
- maps
- mmaps
- vmaps

## 3. Setting up the database

The server requires a MySQL database from which to read and save all account, character and world data. Either download the official [MySQL Installer](https://dev.mysql.com/downloads/mysql/5.5.html) or use something like [XAMPP](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/5.6.12/) which provides a ready to use package of both MySQL and Apache. The recommended versions are either 5.5 or 5.6. Version 5.7 can also work, but some users have reported issues with it.

To set up MySQL follow steps described in tutorial [Set up MySQL for vMangos](set-up-MySQL.md)

Once you are done with that, you'll need to define your realms in the database. To do this, go to the `realmd` database and add a new entry inside the `realmlist` table with the address and chosen name of your realm. You can leave all other columns with their default values if you plan on having only one realm. In order to host multiple realms, you'll need to assign a different port for each one. The port in the database entry of the realm must match the port in that realm's config file.

## 4. Editing the config files.

The final step in getting your server running is to make sure everything is correct in the configuration files. There is one for the world server _(mangosd.conf)_, and one for the login server _(realmd.conf)_. Those are simple text files that you can edit in notepad. There are plenty of settings you can change in there, and there is usually a short documentation for each one, but the most important thing you have to check in order to get things running is the MySQL connection string.

It looks like this:

    LoginDatabase.Info              = "127.0.0.1;3306;root;root;realmd"
    WorldDatabase.Info              = "127.0.0.1;3306;root;root;mangos"
    CharacterDatabase.Info          = "127.0.0.1;3306;root;root;characters"
    LogsDatabase.Info               = "127.0.0.1;3306;root;root;logs"

There is a separate connection string for each database. The first part of the string is the IP address of the MySQL server. You can leave that at _127.0.0.1_ if MySQL is running on the same computer as the emulator. The next part is the port, you don't need to touch this. The last 3 values are what you'll need to check. Those are the MySQL user, password, and specific database name. Make sure they are correct.

Add realm to list of realms in MySQL command prompt. Replace "Vanilla" with whatever name you want to display in realmlist.

    use realmd;
    insert into realmlist (name) values('Vanilla');

## 5. Starting your server

Now that everything is configured, make sure MySQL is running, and simply run _realmd.exe_ and _mangosd.exe_ to start your very own vanilla wow server. Once it is done loading you will hear a beep and you may connect to your server.

Windows firewall should display warning when you start up those applications. Allow access.

Realmd will print something like this on successful startup
    
    Core revision: 8a7035261655236cef6b / 2023-08-02 18:01:17 +0300 / Win32 (little-endian) [realm-daemon]
    &lt;Ctrl-C&gt; to stop.
    Using configuration file realmd.conf.
    Max allowed open files is 1024
    Database: 127.0.0.1;3306;mangos;*;realmd
    Added realm "Vanilla"
    realmd process priority class set to HIGH

mangosd will print something like this on successful starup.

    ==========================================================
    Current content is set to Patch 1.12: Drums of War.
    Supported client build is set to 5875.
    ==========================================================

    World initialized.
    SERVER STARTUP TIME: 0 minutes 30 seconds

    mangos>mangosd process priority class set to HIGH

    >> Only expired mails (need to be return or delete) or DB table `mail` is empty.
    Max allowed socket connections 1024

Change realmlist.wtf in your game directory. It should contain address of your local server.

    set realmlist localhost

To make new account for your character type in command prompt where you run mangosd.exe

    account create "username" "Password"

You can run a lot of different commands from mangosd command prompt. To get list of commands type "help".

## 6. Potential errors
On starting up realmd.exe
> ERROR: Could not find configuration file realmd.conf.

You need to put text file named realmd.conf in directory with realmd.exe application.
You can rename file realmd.conf.dist and remove .dist suffix.

> ERROR: Could not connect to MySQL database at 127.0.0.1: Can't connect to MySQL server on '127.0.0.1' (10061)
ERROR: Cannot connect to database

You need to run MySQL before starting realmd.exe

> ERROR: Could not connect to MySQL database at 127.0.0.1: Access denied for user 'mangos'@'localhost' (using password: YES)

Set up correct user with select, insert, update, delete permissions on database "realmd".
Specify his credentials in "LoginDatabaseInfo" property of realmd.conf file.

> ERROR: No valid realms specified.

You need to add realm to table "realmd.realmlist".

> ERROR: Could not connect to MySQL database at 127.0.0.1: Access denied for user 'mangos'@'localhost' to database 'mangos'

You should run GRANT script to allow server to read data from MySQL.

> Database `mangos` is missing the following migrations:
> 
> 20221107183131
> 
> 20230318055341

You should manually load those migrations using following command. Replace number in command with number in error message.

    use mangos;
    source C:/vMangos/core/sql/migrations/20230318055341_world.sql

On applying some large migrations you could get error in MySQl.

> ERROR 2006 (HY000): MySQL server has gone away
 
Possible solution is to add following string to the end of MySQL configuration file "C:\mysql-5.6.51-winx64\my.ini".

    max_allowed_packet=64M

Restart MySQL server. If you installed it as service, open list of services, choose Stop and then choose Run.

> ERROR: Check existing of map file './maps/0004331.map': not exist!
ERROR: Correct *.map files not found in path './maps' or *.vmtree/*.vmtile files in './vmaps'. Please place *.map and vmap files in appropriate directories or correct the DataDir value in the mangosd.conf file.
 
Make sure you did step 2 of this tutorial correctly.

> ERROR:
Incorrect DataDir value in mangosd.conf or ALL required *.dbc files (45) not found by path: ./5875\dbc
 
Check that server directory contains directory with game build number like "C:\vMangos\out\5875\dbc"