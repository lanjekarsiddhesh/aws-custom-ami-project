# AWS Golden Image (AMI) Architecture Project

This project focuses on building a standardized, reusable, and highly efficient AWS infrastructure deployment using the **Golden Image** concept. By configuring a base EC2 instance with essential software and converting it into a Custom Amazon Machine Image (AMI), this architecture enables rapid server provisioning, consistent environment configuration, and robust disaster recovery capabilities.

## What is AWS?
Amazon Web Services (AWS) is a comprehensive cloud computing platform provided by Amazon that delivers on-demand IT infrastructure and services via the internet. As one of the world’s leading cloud platforms, it enables organizations to deploy scalable computing, storage, databases, and analytics without the overhead of maintaining physical data centers.

## AWS Services Used
- **IAM (Identity and Access Management):** Securely manages access and permissions for AWS resources.
- **Amazon EC2 (Elastic Compute Cloud):** Provides scalable, virtual computing instances (servers) in the cloud.
- **Amazon EBS (Elastic Block Store):** Delivers high-performance, persistent block storage volumes designed for use with EC2 instances.
- **Amazon Machine Image (AMI):** A pre-configured template containing the OS and software configurations required to launch identical new EC2 instances.
- **Amazon EBS Snapshot:** Point-in-time incremental backups of EBS volumes used for data protection and AMI creation.
- **Amazon EBS Lifecycle Manager:** Automates the creation, retention, and deletion of EBS snapshots to streamline backups.

---

## Core Concepts Explained

### 1. AWS IAM
This service helps you securely control access to AWS resources. It allows you to manage users, roles, and permissions to strictly define who or what can access your AWS environment. IAM is a **global service**, meaning it is not region-specific and is managed centrally.

### 2. Amazon EC2
Amazon EC2 provides virtual machines (Instances) in the cloud. Instead of purchasing physical hardware, you can launch these virtual servers in minutes and easily scale them up or down depending on your traffic demand.

### 3. Amazon Machine Image (AMI)
An AMI is a pre-configured machine template that packages the operating system, server configurations, applications, and system utilities together. It serves as a blueprint, allowing teams to launch perfectly replicated instances instantly.

---

## Project Objectives
- Create a standardized server template using a Custom AMI.
- Understand and implement the **Golden Image** strategy.
- Practice advanced EC2 and EBS lifecycle management.
- Learn how AMIs are generated from underlying EBS snapshots.
- Deploy identical, production-ready servers instantly from a pre-configured image.
- Improve disaster recovery and backup capabilities within the architecture.

## IAM Policies Utilized
- `AdministratorAccess` (Used for initial administrative user and environment setup)
- `AmazonSSMManagedInstanceCore` (Attached to the EC2 instance profile to allow secure Systems Manager access without open SSH ports)

---

## Architecture
<img width="1209" height="669" alt="Custom AMI (1)" src="https://github.com/user-attachments/assets/51aef2fd-6ca9-4ff8-a0cf-27132d5ca1b0" />

---

## Steps Performed

1. **IAM Setup:** Created an IAM admin user for secure deployment and provisioned an IAM instance role with the `AmazonSSMManagedInstanceCore` policy.
2. **EC2 Provisioning:** Launched a base EC2 instance running Amazon Linux.
3. **Security Group Configuration:** Tailored security group rules to restrict inbound traffic to specific ports (SSH/HTTP) while keeping outbound traffic open.
4. **Role Assignment:** Attached the SSM IAM role to the EC2 instance to enable secure management.
5. **Software Installation:** Accessed the instance and manually installed the required runtime environments and developer tools from scratch.
6. **Verification:** Verified that all services, packages, and paths were correctly configured and operational.
7. **AMI Creation:** Captured a Custom AMI (Golden Image) from the fully configured base EC2 instance.
8. **Deployment Validation:** Launched a brand new EC2 instance directly from the newly created Custom AMI.
9. **Final Audit:** Logged into the new instance to validate that all pre-installed software, configurations, and environment states matched the base server perfectly.

---

## Software Installed on Base Server
- **Nginx** (Web Server)
- **Docker** (Containerization Engine)
- **Git** (Version Control)
- **Python3** (Runtime Environment)
- **Gtop** (System Monitoring Tool)
- **Node.js & Npm** (JavaScript Runtime & Package Manager)

---

## Key Features
- **Reusable Server Templates:** Eliminate configuration drift across environments.
- **Rapid Server Deployment:** Spin up complex environments in seconds rather than hours.
- **Built-in Backup & Recovery:** Leverage snapshot-backed images for resilient infrastructure.
- **Reduced Provisioning Overhead:** Drastically lowers bootstrap script complexity and boot time.

## Real-World Use Cases
- Standardized Web and Application Server Templates
- Auto Scaling Group (ASG) Launch Templates for dynamic scaling
- Immutable Infrastructure deployment pipelines
- Disaster Recovery (DR) warm-standby strategies
- Replicating identical Development, Testing, and Production environments

---

## Linux Commands Reference

```bash
# Update System Packages
sudo dnf update -y

# Install and Configure Nginx
sudo dnf install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
nginx -v

# Install and Configure Docker
sudo dnf install docker -y
sudo systemctl enable docker
sudo systemctl start docker
sudo systemctl status docker
docker --version
docker run hello-world
docker ps -a
docker images

# Install Python3
sudo dnf install python3 -y
python3 --version

# Install Git
sudo dnf install git -y
git --version

# Install Node.js and NPM
sudo dnf install -y nodejs npm
node --version
npm --version

# Install Gtop System Monitor Globally
sudo npm install -g gtop
npm list -g gtop --depth=0
gtop
```

## Skills Demonstrated
- Cloud Infrastructure & Architecture: Designing and deploying scalable, repeatable virtual hardware on AWS.
- Configuration Management & Golden Image Creation: Building baseline machine images (AMIs) to eliminate environment drift and ensure configuration consistency.
- Linux Systems Administration: Utilizing Package Managers (dnf/npm), managing system services (systemctl), and executing environment health audits via bash commands.
- Identity & Access Management (IAM): Applying the Principle of Least Privilege (PoLP) using specialized IAM roles and policies (AmazonSSMManagedInstanceCore) to secure infrastructure.
- Disaster Recovery & Data Lifecycle Automation: Designing automated data protection strategies utilizing EBS snapshots and AWS Data Lifecycle Manager.

## Conclusion
This project shows how using an AWS Golden Image (Custom AMI) is much better than setting up servers manually every time. By creating a pre-configured template with all our software (like Docker, Node.js, and Nginx) already installed, we can launch new, identical servers in seconds.
Ultimately, this workflow speeds up deployment, prevents setup mistakes, and provides a strong foundation for Auto Scaling, modern DevOps pipelines, and reliable disaster recovery.
