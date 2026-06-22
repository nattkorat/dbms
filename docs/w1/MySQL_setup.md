# Comprehensive Guide: Installing MySQL Server & MySQL Workbench

Welcome to CS 201: Database Management Systems. This guide provides complete, step-by-step instructions to install and configure MySQL Community Server and MySQL Workbench on Windows, macOS, and Linux environments.


## Prerequisites & System Requirements

Before starting, ensure your machine meets the following requirements:

- **Storage**: At least 2 GB of free disk space.

- **Memory**: Minimum 4 GB RAM (8 GB recommended).

- **Port Check**: Ensure port 3306 is not currently occupied by another database engine (like MariaDB or PostgreSQL on a custom port).

- **Administrator Privileges**: You will need root/administrator access on your OS to install system services.

## Part 1: Installation on Windows

### Step 1.1: Download the MySQL Installer

1. Go to the official MySQL Community Downloads page.

2. Select Microsoft Windows as the operating system.

3. Download the MySQL Installer MSI (Choose the larger file, approx. 300-400 MB, which includes all offline installation packages).

4. You can skip sign-up by clicking "No thanks, just start my download."

### Step 1.2: Run the Installer Wizard

1. Double-click the downloaded .msi file.

2. In the Choosing a Setup Type window, select Custom (this allows us to select exactly what we need without bloating the system) and click Next.

3. Under Select Products, select the following from the left column and move them to the right ("Products to be Installed") column:

    - MySQL Servers -> MySQL Server 8.0/8.x (Select the latest version).

    - Applications -> MySQL Workbench 8.0/8.x.

    - Applications -> MySQL Shell (optional, recommended for terminal access).

4. Click Next, then click Execute to download and install the selected software packages.

### Step 1.3: Configure the Database Server

Once installation completes, click Next to proceed to the configuration wizard:

1. Type and Networking:

    - Set Config Type to Development Computer.

    - Ensure TCP/IP is checked, and the Port is set to 3306.

    - Open Firewall port for network access (checked). Click Next.

2. Authentication Method:

    - Select Use Strong Password Encryption for Authentication (RECOMMENDED). Click Next.

3. Accounts and Roles:

    - Enter a secure MySQL Root Password. Write this password down! You cannot easily recover it if forgotten.

    - Leave the default list of users empty for now. Click Next.

4. Windows Service:

    - Configure MySQL as a Windows Service.

    - Service Name: MySQL80 (or similar).

    - Check Start the MySQL Server at System Startup.

    - Run Windows Service as Standard System Account. Click Next.

5. Apply Configuration:

    - Click Execute. The wizard will apply the configurations, initialize the database, write configuration files, and start the local service.

    - Once finished, click Finish.

### Step 1.4: Add MySQL to Windows Environment Path

To run MySQL commands directly from the Command Prompt (cmd) or PowerShell, you need to add MySQL to your system environment variables.

1. Copy your MySQL Server installation path (typically C:\Program Files\MySQL\MySQL Server 8.x\bin).

2. Search for "Environment Variables" in the Windows Start Menu search bar.

3. Click Environment Variables at the bottom right.

4. Under System variables, select the Path variable and click Edit.

5. Click New and paste the path you copied (C:\Program Files\MySQL\MySQL Server 8.x\bin).

6. Click OK on all open windows to save the changes.

7. Open a new Command Prompt window and verify by typing:

```
mysql --version
```


## Part 2: Installation on macOS

#### Option A: Using Homebrew (Recommended for Developers)

If you use the Homebrew package manager, setting up MySQL is extremely efficient.

1. Open your Terminal and update Homebrew:

```
brew update
```


2. Install MySQL Server:

```
brew install mysql
```


3. Start the MySQL background service:

```
brew services start mysql
```


4. Secure the installation and set up your root password:

```
mysql_secure_installation
```


    - You will be asked to configure the password validation plugin, select/enter a strong password for your root account, and remove anonymous test databases.

#### Option B: Using DMG Package

1. Go to the MySQL Community Server Downloads.

2. Select macOS, download the appropriate version matching your chip (ARM for M1/M2/M3/M4 Macs, x86_64 for Intel Macs).

3. Open the downloaded .dmg file and double-click the package installer.

4. Follow the setup prompts:

    - Select Use Strong Password Encryption.

    - Set up your MySQL Root Password and save it safely.

5. Complete the wizard. You can start/stop the server via System Settings -> MySQL on macOS.

### Step 2.2: Install MySQL Workbench on macOS

1. Visit the <a href="https://dev.mysql.com/downloads/workbench/" target="blank">MySQL Workbench Downloads page</a>.

2. Select macOS, download the DMG archive, open it, and drag MySQL Workbench to your Applications directory.

3. **Note**: If macOS prevents Workbench from launching because of an "Unidentified Developer" warning, go to System Settings -> Privacy & Security, scroll down, and click Open Anyway.

## Part 3: Installation on Linux (Ubuntu/Debian)

### Step 3.1: Install MySQL Server via Terminal

1. Update your local package index:
```
sudo apt update
```


2. Install the default MySQL server package:
```
sudo apt install mysql-server -y
```


3. Enable and start the MySQL service to run on boot:
```
sudo systemctl start mysql
sudo systemctl enable mysql
```


### Step 3.2: Configure Root Password & Security

On modern Linux installations, MySQL root authentication might bypass password checks by default using the auth_socket plugin. Let's configure it to use standard password authentication:

1. Log into MySQL console as root:
```
sudo mysql
```


2. Run the following query to change the root password and change the authentication plugin (replace YourStrongPassword with your chosen password):
```
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'YourStrongPassword';
FLUSH PRIVILEGES;
EXIT;
```


3. Now run the automated security configuration utility:
```
sudo mysql_secure_installation
```


    - Answer Y to all prompts to remove anonymous users, disallow root login remotely, and drop test databases.

### Step 3.3: Install MySQL Workbench on Linux

Install Workbench using APT:
```
sudo apt update
sudo apt install mysql-workbench -y
```



Alternatively, if your system uses Snap packages:
```
sudo snap install mysql-workbench-community
```


## Part 4: Connecting MySQL Workbench to Server

Now that both the MySQL Server and Workbench are successfully installed on your operating system, we will establish your first connection:

1. Launch MySQL Workbench.

2. Click the + icon next to "MySQL Connections" to configure a new connection.

3. Configure the Connection Details:

    - Connection Name: Local Connection

    - Connection Method: Standard (TCP/IP)

    - Hostname: 127.0.0.1 (or localhost)

    - Port: 3306

    - Username: root

4. Click Store in Vault ... to input the root password you created during server setup.

5. Click Test Connection at the bottom right.

6. If the connection succeeds, you will see a "Successfully made the MySQL connection" prompt. Click OK to save.

7. Double-click your new connection block to open the SQL development environment.

## Part 5: Troubleshooting Common Issues

### Issue 1: Port 3306 Already in Use

- **Cause**: You may have another database engine (such as MariaDB or Docker containers running MySQL) active on port 3306.

- **Solution (Windows)**: Open Command Prompt as administrator and run:
```
netstat -ano | findstr 3306
```


This shows the Process ID (PID) using the port. Kill the conflicting task using Task Manager or run:
```
taskkill /F /PID <YourPID>
```


### Issue 2: Access Denied for 'root'@'localhost'

- **Cause**: Incorrect root password entered, or server using socket authentication.

- **Solution**: Try resetting your local authentication method via terminal.

1. Stop the database service.

2. Start the database in safe mode (--skip-grant-tables).

3. Connect without password using terminal: mysql -u root.

4. Run:
```
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED BY 'NewSecurePassword';
```


5. Restart the database service normally.

### Issue 3: Plugin 'caching_sha2_password' cannot be loaded

- **Cause**: Newer versions of MySQL default to caching_sha2_password, which some older client applications (or connection libraries) do not support natively out-of-the-box.

- **Solution**: Alter the user to use native password hashing:
```
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'YourPassword';
FLUSH PRIVILEGES;

```