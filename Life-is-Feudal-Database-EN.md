
# Life is Feudal: Your Own – Database Setup

This guide explains how to configure a MariaDB database for a **Life is Feudal: Your Own Dedicated Server** managed through CubeCoders AMP.

[← Back to English Documentation](English)

---

## 1. Requirements

You will need:

- A MariaDB database server running version **10.2.44**
- Administrator access to MariaDB
- A Windows game server with CubeCoders AMP
- The database files included with the dedicated server

**Important:** This setup uses MariaDB 10.2.44. Other MariaDB versions are not covered by this guide.

MariaDB 10.2.44 is outdated and no longer receives regular security updates. Whenever possible, run the database in an isolated network environment.

## 2. Install MariaDB

Install MariaDB 10.2.44 on a suitable server.

The required version is available from the official MariaDB archive:

https://archive.mariadb.org/mariadb-10.2.44/

Select the installation package appropriate for your operating system.

During installation:

1. Set a secure administrator password.
2. Make sure the MariaDB service is installed.
3. Use the default port `3306` unless another port is required.
4. Start the MariaDB service.

**Note:** MariaDB can run on the same Windows machine as the game server or on a separate database server.

## 3. Create the Database

Connect to MariaDB using a SQL client or the command line.

Create the database:

    CREATE DATABASE `lif_1`;

Verify that the database exists:

    SHOW DATABASES;

The database `lif_1` should appear in the results.

## 4. Create a Database User

It is recommended to create a dedicated database user for the game server.

### Database on the Same Server

If MariaDB and the game server are running on the same machine:

    CREATE USER 'lif_user'@'127.0.0.1'
    IDENTIFIED BY 'YOUR_SECURE_PASSWORD';

    GRANT ALL PRIVILEGES ON `lif_1`.*
    TO 'lif_user'@'127.0.0.1';

    FLUSH PRIVILEGES;

### Database on a Separate Server

If MariaDB is running on another machine, replace `GAMESERVER_IP` with the actual source IP address used by the game server when connecting to the database.

    CREATE USER 'lif_user'@'GAMESERVER_IP'
    IDENTIFIED BY 'YOUR_SECURE_PASSWORD';

    GRANT ALL PRIVILEGES ON `lif_1`.*
    TO 'lif_user'@'GAMESERVER_IP';

    FLUSH PRIVILEGES;

**Important:**
- Replace `YOUR_SECURE_PASSWORD` with a strong password.
- For an external database, use the actual source IP address of the game server.
- Avoid allowing connections from all IP addresses (`%`) whenever possible.

## 5. Import the Database Structure

The dedicated server requires the appropriate database structure.

The initialization file used for this setup is:

`sql/new.sql`

Make sure the file is available in your dedicated server installation.

### Import Using the Command Line

Open a command prompt in the directory containing the SQL file and execute:

    mariadb -u root -p lif_1 < sql/new.sql

If your MariaDB installation provides the `mysql` client instead:

    mysql -u root -p lif_1 < sql/new.sql

Enter the administrator password when prompted.

**Note:** The commands above assume that the SQL file is located at `sql/new.sql` relative to your current directory. Adjust the path if necessary.

## 6. Verify the Database Structure

Connect to MariaDB and select the database:

    USE `lif_1`;

Display the existing tables:

    SHOW TABLES;

If the import was successful, the required game server tables should appear.

If the database contains no tables, check the SQL import and the file path.

## 7. External Database Connections

This section is only required if MariaDB is running on a different machine from the game server.

Check whether MariaDB accepts connections through the required network interface.

The relevant configuration option is:

    bind-address

Whenever possible, configure MariaDB to listen on the private IP address of the database server.

Also verify that:

- MariaDB is accessible on port `3306`.
- The firewall allows connections from the game server.
- The database user is permitted to connect from the game server's IP address.
- The database is not unnecessarily exposed to the public internet.

**Security notice:** Allow access to port `3306` only from systems that require it.

## 8. Configure the Database Connection in AMP

Open your Life is Feudal: Your Own server instance in AMP.

Enter the database connection settings:

| Setting | Example |
|---|---|
| Database Server | `127.0.0.1:3306` |
| Database User | `lif_user` |
| Database Password | `YOUR_SECURE_PASSWORD` |

For an external database, replace `127.0.0.1` with the database server's IP address or hostname.

The template writes these settings to:

`config_local.cs`

Example:

    $cm_config::DB::Connect::server = "127.0.0.1:3306";
    $cm_config::DB::Connect::user = "lif_user";
    $cm_config::DB::Connect::password = "YOUR_SECURE_PASSWORD";

The dedicated server uses this file to establish the database connection.

## 9. Test the Connection

After configuring the database:

1. Make sure MariaDB is running.
2. Verify that the database `lif_1` exists.
3. Check that the required tables were imported.
4. Verify the database settings in AMP.
5. Start the dedicated server.
6. Check the server console for database-related errors.

If the connection succeeds, the game server should be able to access its database.

## 10. Common Problems

### Database Connection Failed

Check:

- IP address and port
- Database username and password
- Firewall settings
- MariaDB service status
- Database user permissions

### Access Denied for User

This error usually indicates incorrect credentials or insufficient permissions.

Verify the username, password, and allowed source IP address.

### Missing Database Tables

Make sure `sql/new.sql` was imported into the `lif_1` database successfully.

### Database Server Unreachable

For external databases, check the network configuration, firewall rules, and MariaDB's `bind-address` setting.

For additional help, see:

[→ Troubleshooting](Life-is-Feudal-Troubleshooting-EN)

---

[← Back to English Documentation](English)
