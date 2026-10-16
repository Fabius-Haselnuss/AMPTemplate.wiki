
# Life is Feudal: Your Own – Troubleshooting

This guide covers common issues with the **Life is Feudal: Your Own Dedicated Server** managed through CubeCoders AMP and the AMPTemplate maintained by Fabius-Haselnuss.

[← Back to English Documentation](English)

---

## 1. Server Does Not Start

If the dedicated server fails to start or stops immediately after launching, check the following:

1. Was the installation completed successfully through AMP?
2. Are all required server files present?
3. Is the MariaDB database server running?
4. Are the database credentials correct?
5. Is the server configuration complete?
6. Are the required network ports already in use?

Open the server console or logs in AMP.

Look for errors related to:

- Missing files
- Database connections
- Invalid configuration values
- Network ports already in use
- Insufficient file permissions

**Note:** The exact error message is often essential for identifying the cause.

---

## 2. SteamCMD Installation Fails

The template uses SteamCMD to install the dedicated server files.

**Steam App ID:** `320850`

SteamCMD is provided and managed by AMP. No separate installation is required.

### Possible Causes

- Steam servers are temporarily unavailable.
- The network connection was interrupted.
- There is insufficient disk space.
- AMP does not have the required write permissions.
- The installation was interrupted.

### Solution

1. Open the affected server instance in AMP.
2. Check the installation log.
3. Verify the network connection.
4. Make sure enough disk space is available.
5. Retry the installation or update.

If files are incomplete or corrupted, verifying or reinstalling the server files through AMP may help.

**Important:** Do not immediately delete the entire server instance. Back up existing configuration files and game data before reinstalling.

---

## 3. Database Connection Failed

Life is Feudal: Your Own requires an accessible MariaDB database server.

This setup uses **MariaDB 10.2.44**.

### Check the MariaDB Service

On the database server, verify that the MariaDB service is running.

On Windows, open the Services management console:

    services.msc

Locate the MariaDB service and check its status.

### Verify the Database Connection

Check the following settings in AMP:

| Setting | Example |
|---|---|
| Database Server | `127.0.0.1:3306` |
| Database User | `lif_user` |
| Database Password | Your database password |

**Important:** `127.0.0.1` always refers to the local machine. If MariaDB runs on another server, enter that server's IP address or hostname.

The template writes these settings to:

`config_local.cs`

Example:

    $cm_config::DB::Connect::server = "127.0.0.1:3306";
    $cm_config::DB::Connect::user = "lif_user";
    $cm_config::DB::Connect::password = "YOUR_PASSWORD";

Verify that the values in the file match the settings configured in AMP.

---

## 4. Error: Access Denied for User

If MariaDB displays an error such as:

    Access denied for user 'lif_user'@'...'

the database server has rejected the login attempt.

### Possible Causes

- Incorrect username
- Incorrect password
- The user is not permitted to connect from the source IP address.
- Missing database permissions

### Verify Permissions

Connect to MariaDB as an administrator.

List the configured users:

    SELECT User, Host FROM mysql.user;

Check the permissions of the relevant user:

    SHOW GRANTS FOR 'lif_user'@'127.0.0.1';

The host must match the actual MariaDB user configuration.

If the user does not have the required permissions on `lif_1`, an administrator can grant them:

    GRANT ALL PRIVILEGES ON `lif_1`.*
    TO 'lif_user'@'127.0.0.1';

    FLUSH PRIVILEGES;

**Note:** For an external database, replace `127.0.0.1` with the host value configured for the database user.

---

## 5. Error: Unknown Database

If an error such as the following appears:

    Unknown database 'lif_1'

the requested database may not exist.

### Verify the Database

Connect to MariaDB and execute:

    SHOW DATABASES;

Check whether `lif_1` exists.

If it is missing, create it:

    CREATE DATABASE `lif_1`;

The required database structure must then be imported.

For more information, see:

[→ Database Setup](Life-is-Feudal-Database-EN)

---

## 6. Missing Database Tables

If the database exists but required tables are missing, the database structure may not have been imported correctly.

### Verify the Tables

    USE `lif_1`;

    SHOW TABLES;

If the required tables are missing, check the SQL import.

The initialization file used for this setup is:

`sql/new.sql`

### Import the SQL File

If the file has not yet been imported:

    mariadb -u root -p lif_1 < sql/new.sql

Alternatively, if the database client is named `mysql`:

    mysql -u root -p lif_1 < sql/new.sql

**Warning:** Do not reimport the initialization file into an existing database without checking its contents and creating a backup first. Reimporting may cause conflicts or data loss.

---

## 7. MariaDB on a Separate Server

If MariaDB and the game server are running on different machines, a working network connection between them is required.

### Test the Connection

Run the following command in PowerShell on the Windows game server:

    Test-NetConnection DATABASE_IP -Port 3306

Replace `DATABASE_IP` with the actual IP address of your MariaDB server.

Look for:

    TcpTestSucceeded : True

If the result is `False`, the database port is not reachable.

### Possible Causes

- MariaDB is only listening on `127.0.0.1`.
- The firewall blocks port `3306`.
- A network rule prevents the connection.
- An incorrect database address is configured.
- The MariaDB service is not running.

Check the following MariaDB configuration option if necessary:

    bind-address

**Security:** MariaDB 10.2.44 is outdated. Restrict access to private networks and trusted systems whenever possible.

---

## 8. Players Cannot Connect to the Server

If the dedicated server is running but players cannot connect, check the network configuration.

### Default Template Ports

| Port | Protocol |
|---|---|
| 28000 | TCP and UDP |
| 28001 | TCP and UDP |
| 28002 | TCP and UDP |

### Checklist

1. Is the dedicated server actually running?
2. Is it using the configured ports?
3. Are the required ports allowed through Windows Firewall?
4. Are additional firewall rules required by your hosting provider?
5. Are players using the correct public IP address?

If the game server is behind a router, port forwarding may also be required.

**Note:** A successful TCP port test does not confirm that UDP communication is working.

---

## 9. Port Already in Use

If another application is already using a required port, the dedicated server may fail to start correctly.

### Check Port Usage on Windows

Open Command Prompt or PowerShell.

Example for port `28000`:

    netstat -ano | findstr :28000

If a process is using the port, note its process ID (PID).

Identify the process:

    tasklist /FI "PID eq 1234"

Replace `1234` with the actual PID.

**Important:** Do not terminate a process before identifying the application it belongs to.

---

## 10. AMP Configuration Changes Are Not Applied

If changes made in AMP are not reflected in the dedicated server, first verify that the settings were saved correctly.

### Database Settings

The database connection is stored in:

`config_local.cs`

Relevant entries:

    $cm_config::DB::Connect::server
    $cm_config::DB::Connect::user
    $cm_config::DB::Connect::password

### Game World Settings

The game world configuration is stored in:

`config/world_1.xml`

### Solution

1. Stop the dedicated server.
2. Save the desired settings in AMP.
3. Check the corresponding configuration file.
4. Restart the dedicated server.
5. Verify that the changes have been applied.

If AMP does not write the settings correctly, check the template's configuration mapping and file permissions.

**Note:** Manual changes to configuration files may be overwritten by later changes made through AMP.

---

## 11. Missing config_local.cs

The template includes an installation step that downloads the `config_local.cs` file from the GitHub repository.

The file is required in the root directory of the game server installation.

### Verify the File

1. Open the dedicated server installation directory.
2. Look for `config_local.cs`.
3. Check whether the file contains the database connection settings.
4. If the file is missing, review the installation log in AMP.

The template file is available here:

https://github.com/Fabius-Haselnuss/AMPTemplate/blob/main/life-is-feudal-your-ownconfig_local.cs

**Important:** After configuration, this file may contain a database password. Never publish configuration files containing real credentials.

---

## 12. Server Fails to Start After an Update

If the dedicated server stops working after an update:

1. Check the AMP installation and update logs.
2. Verify that all required server files are present.
3. Check whether configuration files were modified.
4. Verify the database connection.
5. Review the server console for new errors.

It is recommended to create backups before major updates.

### Important Backups

- MariaDB database `lif_1`
- `config_local.cs`
- `config/world_1.xml`
- Other customized server files and game data

**Warning:** Verify that your backups are complete and usable before attempting a restore.

---

## 13. Getting Help

If you cannot resolve an issue using this guide, you can open an issue in the GitHub repository:

[→ GitHub Issues](https://github.com/Fabius-Haselnuss/AMPTemplate/issues)

### Please Include

- Your AMP version
- Windows version of the game server
- Description of the problem
- When the error occurs (installation, startup, update, or runtime)
- Relevant error messages from the AMP console
- Troubleshooting steps already attempted

**Important:** Remove passwords, credentials, and other sensitive information from logs or configuration files before sharing them publicly.

---

## Additional Documentation

- [Installation and Setup](Life-is-Feudal-Your-Own-EN)
- [Database Setup](Life-is-Feudal-Database-EN)

[← Back to English Documentation](English)
