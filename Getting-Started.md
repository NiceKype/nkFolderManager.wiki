# Requirements
**nkFolderManager** does'nt have many requirements to function properly.<br>
Here are the important things:

* A webspace or better a webserver
* 3MB Disk Space
* MySQL or MariaDB Database
* 5 Minutes of your time

<br>

***

<br>

# Installation
This tool is very easy to install. Just follow the upcoming few steps and have fun with the nkFolderManager.

## Downloading nkFolderManager
Head over to the [releases](https://github.com/NiceKype/nkFolderManager/releases) section of this repository and download the latest release zip.

## Unpacking the tool
The simliest option is to unpack the zip file you've downloaded before on your computer in a free folder. Go to your webserver or webspace and copy all files to your site.

## Create a database
Login into your database and create a database and a user for that database.

> [!NOTE]
> The following steps are for ubuntu (linux) server only!

1. Open the mysql command line
```mysql
mysql
```

2. Create the database; replace _**YOURNAME**_ with your selected database name
```mysql
create DATABASE YOURNAME;
```

3. Create a database user (if your don't have one); replace _**USERNAME**_ with your selected username and _**PASSWORD**_ with the password you want
```mysql
CREATE USER 'USERNAME'@'localhost' IDENTIFIED BY 'PASSWORD';
```

4. Grant the user access to the database; replace _**DATABASE**_ and _**USERNAME**_ with the info from before
```mysql
GRANT ALL PRIVILEGES ON DATABASE.* TO 'USERNAME'@'localhost';
```

5. Reload the grant tables to ensure the new privileges are put into effect
```mysql
GRANT ALL PRIVILEGES ON DATABASE.* TO 'USERNAME'@'localhost';
```

## Create the first admin account
Currently you have to setup the first admin account by yourself. But hey, it's easy!
Just execute the following command in your database:

Replace _**USERNAME**_ with your wanted username and _**PASSWORDHASH**_ with your hashed password.<br>
> [!TIP]
> To hash your password, go to the following website: https://bcrypt-generator.com/<br>
> Put your password "text to hash" field and click on "Generate Hash".
```mysql
INSERT INTO users (username, password_hash, role, assigned_folders, is_active, last_login)
VALUES (
    'USERNAME',
    'PASSWORDHASH',
    'admin',
    '[]',
    1,
    NULL
);
```