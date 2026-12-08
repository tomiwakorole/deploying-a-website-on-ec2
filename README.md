# Deploying a Web Application on Amazon EC2

## Project Overview

This project demonstrates the deployment of a web application on an Amazon Elastic Compute Cloud (EC2) Linux instance. The objective was to understand how cloud infrastructure can be provisioned, configured and used to host a web application.

The deployment involved launching an EC2 instance, configuring the server environment, installing the necessary dependencies, building the application and configuring Nginx to serve the application over the internet.

## Project Objectives

- Understand how to provision and manage virtual servers using Amazon EC2.
- Connect to a Linux-based EC2 instance.
- Install and configure Node.js and application dependencies.
- Deploy a web application from GitHub.
- Configure Nginx as a web server.
- Manage inbound traffic using AWS Security Groups.

## AWS Services and Technologies Used

| Technology | Purpose |
|---|---|
| Amazon EC2 | Hosted the web application |
| AWS Security Groups | Controlled inbound and outbound traffic |
| Linux | Server operating environment |
| Node.js | Application runtime |
| Nginx | Web server and application delivery |
| Git & GitHub | Source code management |
| Vite | Application build tool |

## Architecture Overview

The application was deployed on an EC2 Linux instance. The application source code was retrieved from GitHub, built using Vite and served through Nginx.

**Deployment flow:**

User → Internet → EC2 Instance → Nginx → Web Application

## Implementation Steps

### 1. Provisioning the EC2 Instance
- Launched an EC2 Linux instance in the AWS Europe (Stockholm) region (`eu-north-1`).
- Configured the instance and its security settings.
- Used EC2 Instance Connect to access the server.

### 2. Configuring the Server Environment
- Updated the Linux environment.
- Installed and configured Node.js.
- Used Node Version Manager (NVM) to manage Node.js versions.
- Upgraded Node.js from version 18 to version 20.

### 3. Deploying the Application
- Cloned the application repository from GitHub.
- Installed application dependencies using `npm install`.
- Generated production-ready application files using `npm run build`.
- Stored the deployed application files in `/var/www/mywebsite/`.

### 4. Configuring Nginx
- Installed and configured Nginx.
- Created the necessary server configuration.
- Configured Nginx to serve the production build.
- Used `try_files` to support frontend routing and serve the application entry point.

### 5. Configuring Network Access
- Configured the EC2 Security Group to allow the required web traffic.
- Verified that the application could be accessed through the instance's public endpoint.

## Key Challenges and Lessons Learned

- **Node.js version compatibility:** Learned how to upgrade Node.js using NVM when the existing version did not meet the application's requirements.
- **Web server configuration:** Learned how to configure Nginx to serve a frontend application.
- **Network access:** Understood how Security Groups determine which traffic can reach an EC2 instance.
- **Production builds:** Learned the difference between running a development server and deploying optimized production files.

## Skills Demonstrated

- AWS EC2 provisioning
- Linux server administration
- Node.js environment configuration
- Nginx configuration
- Web application deployment
- AWS Security Group configuration
- Git and GitHub

## Key Takeaway

This project provided practical experience in deploying a web application on cloud infrastructure. It strengthened my understanding of compute resources, Linux server management, web server configuration and the steps involved in making an application accessible over the internet.


**Project Category:** Cloud Computing / AWS  
**AWS Region:** Europe (Stockholm) – `eu-north-1`
