
# Life is Feudal: Your Own – Installation and Setup

This guide explains how to install and configure a **Life is Feudal: Your Own Dedicated Server** using CubeCoders AMP and the AMPTemplate maintained by Fabius-Haselnuss.

[← Back to English Documentation](English)

---

## 1. Requirements

Before starting, make sure you have:

- A working CubeCoders AMP installation
- A Windows server for hosting the dedicated game server
- An accessible MariaDB database server running version **10.2.44**
- Sufficient permissions to install and configure the server

**Notes:**
- The template is designed for the Windows dedicated server.
- SteamCMD is provided and managed by AMP. No separate installation is required.
- This setup uses MariaDB 10.2.44.

## 2. Add the AMP Template

The template is available from the following GitHub repository:

https://github.com/Fabius-Haselnuss/AMPTemplate

The template files are located in the repository's root directory.

1. Open the template management section of your AMP installation.
2. Add the repository as a custom template source.
3. Refresh the available templates.
4. Select **Life is Feudal: Your Own**.
5. Create a new server instance on your Windows ADS server.

The exact menu names may vary depending on your AMP version.

## 3. Install the Server Files

The template uses SteamCMD, which is already provided and managed by AMP.

**Steam App ID:** `320850`

You do not need to install SteamCMD manually.

1. Open the newly created server instance in AMP.
2. Start the server file installation.
3. Wait for AMP to complete the installation.
4. Check the installation log for errors if necessary.

AMP downloads the required server files and executes the installation steps defined in the template.

## 4. Prepare the Database

Life is Feudal: Your Own requires a MariaDB database server running version **10.2.44**.

The database must be configured and accessible before starting the game server for the first time.

For detailed instructions, see:

[→ Database Setup](Life-is-Feudal-Database-EN)

**Security notice:** MariaDB 10.2.44 is outdated and no longer receives regular security updates. Avoid exposing the database directly to the public internet. Restrict access to the game server whenever possible.

## 5. Configure the Database Connection

The database connection is configured through the corresponding settings in AMP.

Enter the following information:

| Setting | Description | Example |
|---|---|---|
| Database Server | Hostname or IP address including port | `127.0.0.1:3306` |
| Database User | Database username | `lif_user` |
| Database Password | Password for the database user | Your database password |

**Important:** `127.0.0.1` only works when MariaDB is running on the same machine as the game server. For an external database, use the appropriate IP address or hostname.

The template automatically writes these settings to:

`config_local.cs`

Example:

    $cm_config::DB::Connect::server = "127.0.0.1:3306";
    $cm_config::DB::Connect::user = "lif_user";
    $cm_config::DB::Connect::password = "YOUR_PASSWORD";

Whenever possible, create a dedicated database user with the required permissions instead of using the MariaDB root account.

## 6. Configure the Game World

The game world configuration is stored in:

`config/world_1.xml`

The template exposes supported settings through the AMP interface.

Review the server and world settings before starting the dedicated server for the first time.

## 7. Network and Ports

The template defines the following default ports:

| Port | Protocol |
|---|---|
| 28000 | TCP and UDP |
| 28001 | TCP and UDP |
| 28002 | TCP and UDP |

Make sure the required ports are allowed through Windows Firewall and any additional network firewalls.

If you change the configured ports, update the corresponding firewall rules.

**Note:** MariaDB port `3306` is not a public game server port and should not be exposed to the entire internet.

## 8. Start the Server

After completing the installation and configuration:

1. Verify that the MariaDB database server is accessible.
2. Check the database connection settings in AMP.
3. Review the server and world configuration.
4. Start the dedicated server through AMP.
5. Check the console output for errors.
6. Test the connection to the game server.

The initial startup may take additional time while the server initializes.

## 9. Troubleshooting

If the server fails to start or players cannot connect, check the following:

- MariaDB 10.2.44 is running and accessible.
- The database username and password are correct.
- The database has been initialized properly.
- The server files were installed successfully.
- The required network ports are available.
- The server configuration contains valid values.

For more information, see:

[→ Troubleshooting](Life-is-Feudal-Troubleshooting-EN)

---

[← Back to English Documentation](English)
