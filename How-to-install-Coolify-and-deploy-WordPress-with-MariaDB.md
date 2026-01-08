This guide walks you through the steps to install Coolify on an Ubuntu server and deploy WordPress with a MariaDB database. 

## Pre-requisites
* A server running Ubuntu 24.04 
* Root access to the server
* A public IP address for the server
* Port 8000 accessible on the server (for Coolify)
* DNS entries (A separate **A** record each for Coolify and WordPress) 

## 1. Prepare the Ubuntu server 
1. Log in to your server via SSH as the root user. 
```
ssh root@your-server-IP 
```

2. Update the server. 
```
sudo apt update && sudo apt upgrade -y 
```

3. Wait for the update to complete. Reboot the server. 
```
reboot
``` 

## 2. Install Coolify
1. Log in to your server via SSH as the root user.
```
ssh root@your-server-IP 
```

2. Install Coolify using the install script for self-hosting. 
```
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | sudo bash
```

3. Wait for the installation to complete. The installer will:
   * Install required packages (curl, wget, git, jq, openssl)
   * Install Docker
   * Set up Coolify and helper services as Docker containers
   * Configure the Docker network pool 

4. Once completed, you will see a component summary.


## 3. Access the Coolify web interface

1. Open your web browser and navigate to:`
```
http://your-server-IP:8000 
```

2. You will be redirected to the registration page.


## 4. Set up the Coolify admin account
1. Fill in the root user setup form
   * Name: Your full name
   * Email address: Your email address
   * Password: _Min 8 characters with uppercase, lowercase, number, and symbol_

2. Click **Create Account**. 

## 5. Complete the initial setup

### 5.1 Welcome screen
1. Review what will be configured:
   * Server Connection (SSH deployment)
   * Docker Environment (automated setup)
   * Project Structure (resource organization)
2. Click **Let's go!**

### 5.2 Choose server type
1. Select **This Machine (Quick Start option)** to deploy on the server running Coolify.

### 5.3 Create your first project
1. Click **Create "My First Project"**

   This creates a project with a default production environment to organize your applications.  

### 5.4 Setup complete
1. Verify the configuration shows: 
   * Server: _localhost (host.docker.internal)_
   * Project: _My first project (Production environment ready)_
   * Docker Engine: _Installed and running_
2. Click **Deploy Your First Resource** or **Go to Dashboard**

### 5.5 Modify settings 
1. Click **Settings** 
2. Enter the complete URL for Coolify (https://<coolify.FQDN>) in the **Domain** field. (e.g., https://coolify.your.domain) 
3. Enter a name in the **Name** field. (e.g., coolify)
4. Click **Save**. 
5. You will see **Success (Instance settings updated successfully!)**. 

## 6. Deploy WordPress with MariaDB

### 6.1 Create New Resource
1. Click **Dashboard**.
2. Select **My first project**.
3. Click **+ New Resource**. 

### 6.2 Select WordPress template
1. In the search box, type **WordPress**.
2. In the search results, click **WordPress with MariaDB**. 

### 6.3 Configure the service URL 
1. The configuration page will display.
2. Navigate to General -> Services -> WordPress. 
3. Click **Edit** next to the URL. 
4. In **Edit Domains**, enter the complete URL for WordPress (https://<wordpress.FQDN>). (e.g., https://wordpress.your.domain)
5. Click **Save** to save the URL. 
6. Click **X** on the top right-hand side to close the dialog.  

## 7. Deploy the service
1. Click the Deploy button in the top-right corner.
2. A Service Startup modal will appear showing deployment logs:
   * Docker images are being downloaded
   * Layers being extracted
   * Checksums being verified
3. Wait for the deployment to complete. You'll see progress indicators for:
   * WordPress image download
   * MariaDB image download
   * Container startup

## 8. Access your WordPress site
1. Once deployed, the service status will change from "Exited" to "Running".
2. Find your WordPress URL in the Links or the Services section.
3. Open a web browser and navigate to **https://<wordpress.FQDN>** (e.g., https://wordpress.your.domain/)

## 9. Install WordPress
1. Select **English (United States)**.
2. Click **Continue**.
3. Fill in the installation form.
   * Site title: Title for your site. (e.g., myblogsite) 
   * Username: admin username (e.g., **admin**)
   * Password: Click **Hide**. Then enter the password. 
   * Your email: Your email address
4. Click **Install WordPress**. 
5. Installation completes. 


## 10. Log on to WordPress
1. Wait for installation to succeed. 
<img width="600" height="600" alt="wordpress_install_complete" src="https://github.com/user-attachments/assets/31297fa6-78a5-4f7b-ba5e-f9533cd64db3" />

2. Click **Log In**. 
<img width="600" height="600" alt="wordpress_login_page" src="https://github.com/user-attachments/assets/cb719083-9669-42b6-909a-f71a279a7c13" />

3. You are logged in. 
<img width="600" height="600" alt="logged_in_to_wordpress" src="https://github.com/user-attachments/assets/25809237-9be9-48f2-903d-6d784cb84407" />


## 11. Troubleshooting
1. Make sure port 8000 on the server is accessible. 
If not, check firewall settings. 

2. **A** records set up on DNS take time to propagate. 
To confirm DNS resolution works as expected, run *nslookup* on the server and check if forward and reverse name lookups succeed.

3. The SSL certificates associated with the Coolify URL and WordPress URL are self-signed.
They are not CA-signed. 
If browser warnings prevent you from accessing the URLs, try a different browser, e.g., Firefox, for testing purposes. 









