
## Table of Contents

- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [AWS Services Used](#aws-services-used)
- [High-Level Architecture](#high-level-architecture)
- [Project Implementation](#project-implementation)
  - [Network Configuration](#step-1-create-the-high-availability-network)
  - [Amazon EFS](#step-2-create-amazon-efs-elastic-file-system)
  - [Datadog Setup](#step-3-create-a-datadog-account)
  - [Jump Server](#step-4-create-the-jump-server-bastion-host)
  - [Slack Notifications](#step-5-configure-slack-notifications)
  - [Monitoring and Alerting](#step-6-configure-datadog-monitoring--alerting)
  - [Web Application Deployment](#step-7-deploy-the-web-application)
  - [Route 53 Configuration](#step-8-configure-route-53-hosted-zone)
  - [HTTPS Configuration](#step-9-configure-https-ssl-certificate)
- [Project Outcome](#project-outcome)




# High-Availability-AWS-Infrastructure-Project
A hands-on AWS project demonstrating the deployment of a highly available cloud infrastructure using a Jump Server, private and public subnets, NAT Gateway, Amazon EFS, Application Load Balancer, Datadog monitoring, and Slack alert integration.
AWS High Availability Infrastructure

Project Overview

This project demonstrates the deployment of a highly available web server infrastructure on Amazon Web Services (AWS).

The infrastructure consists of a Jump Server used as a secure access point to three private web servers. The web servers are deployed across private subnets, while the Jump Server is placed in a public subnet for controlled administrative access.

The project also includes Amazon EFS for shared storage, an Application Load Balancer for distributing web traffic, a NAT Gateway for outbound internet connectivity from the private servers, and Datadog integrated with Slack for infrastructure monitoring and alert notifications.

Project Objectives

The main objectives of this project were to:

* Build a secure AWS network using a VPC with public and private subnets.
* Deploy a Jump Server for secure access to private servers.
* Deploy three private web servers without direct public internet access.
* Configure a NAT Gateway to provide outbound internet access to private servers.
* Configure Amazon EFS for shared file storage.
* Deploy an Application Load Balancer to distribute traffic to the private web servers.
* Configure Datadog for server monitoring.
* Integrate Datadog alerts with Slack.
* Implement a highly available and secure AWS infrastructure.

AWS Services Used

* Amazon VPC
* Amazon EC2
* Amazon EFS
* Application Load Balancer
* NAT Gateway
* Internet Gateway
* Route Tables
* Security Groups
* Datadog
* Slack

High-Level Architecture

The infrastructure consists of:

* 1 VPC
* 2 Public Subnets
* 2 Private Subnets
* 1 Jump Server
* 3 Private Web Servers
* 1 NAT Gateway
* 1 Internet Gateway
* 1 Application Load Balancer
* 1 Amazon EFS File System
* Datadog monitoring
* Slack notification integration

* <img width="1622" height="2434" alt="AdobeExpressPhotos_0c8e4654b6e2480e84c8c031104e1e09_CopyEdited" src="https://github.com/user-attachments/assets/78f9fe7a-09cf-4a19-9439-ea17b2652e26" />


The Jump Server provides controlled administrative access to the private web servers, while the Application Load Balancer distributes incoming web traffic to the private servers.

Project Outcome

The completed infrastructure demonstrates practical knowledge of AWS networking, secure server access, high availability, load balancing, shared storage, monitoring, and cloud infrastructure security.

Step 1: Create the High Availability Network

I created the foundational AWS network infrastructure required for the high-availability environment.

Network Configuration

The network configuration included:

* Creating a VPC.
* Creating four subnets: two public subnets and two private subnets.
* Creating and attaching an Internet Gateway to the VPC.
* Creating a NAT Gateway in one public subnet to provide internet access to resources in the private subnets.
* Configuring route tables for the public and private subnets.
* Associating the public subnets with the main route table and the private subnets with a separate private route table.
* Creating security groups for the public servers, private servers, and load balancer.

This setup established the secure network foundation required for the remaining components of the high-availability AWS infrastructure.

<img width="1600" height="726" alt="image" src="https://github.com/user-attachments/assets/9033bcdd-f928-46fe-a5a7-deb7b6d54480" />
Fig 1.1: created a VPC


<img width="1600" height="822" alt="image" src="https://github.com/user-attachments/assets/9fc52821-0d0b-4993-a34c-8c896faf4b16" />
Fig 1.2: Four subnets configured within the VPC.

<img width="1600" height="684" alt="image" src="https://github.com/user-attachments/assets/96db8e64-e0fc-4bbf-abfe-05cb831bccda" />
Fig 1.3: Internet gateway was attached to the VPC

<img width="1600" height="696" alt="image" src="https://github.com/user-attachments/assets/00bd75f4-1221-41b6-a79c-644b2c3f91cf" />
Fig 1.4: NAT gateway deployed in the public subnets

<img width="1600" height="702" alt="image" src="https://github.com/user-attachments/assets/0d2d8c82-e782-4468-91de-8504e7d8b020" />
Fig 1.5: Route table configured for private subnets and public subnet.


<img width="1600" height="692" alt="image" src="https://github.com/user-attachments/assets/2709ec87-fac3-413c-9276-cec862c60744" />
Fig 1.6: Security group created for public servers, private servers and the load balancer.

<img width="1600" height="690" alt="image" src="https://github.com/user-attachments/assets/cd282a92-7e33-4ec4-9b4e-72d7981c75c7" />
Fig 1.7: AWS VPC resource map showing the network architecture


# Step 2: Create Amazon EFS (Elastic File System)

I created an Amazon EFS within the VPC to provide shared and scalable file storage for the infrastructure.

- The EFS configuration included:
    - Creating an Amazon EFS file system within the project VPC.
    - Configuring mount targets in the required Availability Zones.
    - Ensuring the EFS was accessible from the required public and private subnets.
    - Configuring the public-sg and private-sg security groups to allow NFS traffic on TCP port 2049.
    - Creating an EFS Access Point for controlled access to the file system.

This provided shared storage that could be accessed by the appropriate servers within the AWS infrastructure.
<img width="1600" height="690" alt="image" src="https://github.com/user-attachments/assets/72fb3380-1315-457f-b76d-f23632158474" />
Fig 2.1: Shows that EFS was created and is displaying the DNS name.


<img width="1600" height="689" alt="image" src="https://github.com/user-attachments/assets/570dcd12-a1db-4830-a82e-75e0d1f2748a" />
Fig 2.2: Showing that the 3 target groups are healthy

<img width="1600" height="702" alt="image" src="https://github.com/user-attachments/assets/09e96b73-3845-4451-bbe3-48e6447f75a1" />
Fig 2.3: Showing the file system network.

<img width="1600" height="688" alt="image" src="https://github.com/user-attachments/assets/8111aa88-d73d-431f-9629-7be7053bf715" />
Fig 2.4: Shows the EFS access point.


# **Step 3: Create a Datadog Account**

I created a Datadog account to monitor the infrastructure and collect metrics from the Linux servers.

- The Datadog setup involved:
    - Registering for a Datadog account using a valid email address.
    - Navigating to Infrastructure → Linux.
    - Obtaining the Linux Agent installation command.
    - Saving the installation command for use in the EC2 User Data script.

The Datadog Agent was later configured on the Jumper Server to collect infrastructure metrics and monitor server performance.

<img width="1600" height="709" alt="image" src="https://github.com/user-attachments/assets/91ec7bc7-80a8-45d4-8b23-22c3cac14dcf" />
Fig 3.1: Showing that datadog was installed on all my four servers

# Step 4: Create the Jump Server (Bastion Host)

I created a Jump Server (Bastion Host) to provide secure administrative access to resources within the private subnets.

- The Jump Server configuration included:
    - Launching an EC2 instance for the Jump Server.
    - Placing the instance in a public subnet.
    - Generating and configuring an SSH key pair for secure access.
    - Downloading the EC2 User Data script from the provided GitHub repository.
    - Updating the script with my Datadog API details.
    - Adding the updated script to the EC2 User Data section during instance creation.

The Jump Server was later used as the secure entry point for accessing the private servers and was also configured for Datadog monitoring.

<img width="1600" height="679" alt="image" src="https://github.com/user-attachments/assets/627025ff-cdbd-4f74-8b68-b01ceea847d3" />
Fig 4.1: Shows that Jumper server was created on one of the public subnets.

<img width="1600" height="819" alt="image" src="https://github.com/user-attachments/assets/67a82cd3-ad14-42a2-8c2a-519a3a4f4f03" />
Fig 4.2: Shows the jumper server on mobaXterm and the web content imported and unzipped.

# Step 5: Configure Slack Notifications

I configured Slack notifications to receive alerts from Datadog and monitor the Jump Server.

- The Slack notification configuration included:
    - Creating a Slack workspace using the same email address used for Datadog.
    - Creating a dedicated Slack channel for Datadog alerts.
    - Integrating Datadog with the Slack workspace.
    - Inviting the Datadog application to the notification channel.
    - Configuring a Datadog monitor to send alerts to the Slack channel.
    - Testing the notification to confirm that Datadog alerts were successfully delivered to Slack.

The Slack integration provided a reliable way to receive real-time monitoring alerts and stay informed about the performance and health of the Jump Server.

<img width="1600" height="732" alt="image" src="https://github.com/user-attachments/assets/96adea22-cddb-42b1-97e4-5201f08619bc" />
Fig 5.1: Shows the datadog channel on slack receiving alerts from datadog.

<img width="1600" height="692" alt="image" src="https://github.com/user-attachments/assets/25aca79d-c384-4489-8e3a-b57ce1c36f77" />
Fig 5.2:  Shows slack integrated into datadog application

<img width="1600" height="692" alt="image" src="https://github.com/user-attachments/assets/f2c8c39e-227e-4869-bc18-48cce48c0b2d" />
Fig 5.3: Shows Jumper server CPU load alert on datadog

# Step 6: Configure Datadog Monitoring & Alerting

I configured Datadog monitoring and alerting for the Jump Server to monitor its CPU performance and send alerts to Slack when the defined threshold was exceeded.

- The monitoring and alerting configuration included:
    - Creating a notification rule to send monitoring alerts to the Slack #datadog-alerts channel.
    - Creating a CPU load monitor for the Jump Server.
    - Configuring the monitor to track the Jumper-Server-01 host.
    - Setting a CPU load threshold to trigger an alert when the defined limit was exceeded.
    - Testing the monitor by triggering a high CPU load condition.
    - Confirming that the Datadog alert was successfully delivered to the Slack channel.

The monitoring setup provided continuous visibility into the Jump Server’s performance and enabled automated Slack notifications when the configured CPU threshold was exceeded.


# Step 7: Deploy the Web Application

I deployed the web application using an Auto Scaling and Load Balancing architecture to improve availability and ensure that traffic could be distributed across the application servers.

- The web application deployment included:
    - Creating a Launch Template with the required instance configuration, security group, IAM role, and User Data script.
    - Creating an Auto Scaling Group using the Launch Template.
    - Configuring the Auto Scaling Group to use the private subnets.
    - Setting the desired, minimum, and maximum instance capacities.
    - Creating an Application Load Balancer Target Group.
    - Configuring health checks for the target group.
    - Creating an Application Load Balancer in the public subnets.
    - Attaching the load balancer-sg security group to the Load Balancer.
    - Routing incoming traffic from the Load Balancer to the Target Group.
    - Testing the deployed application using the Load Balancer DNS name.

The Load Balancer provided a public entry point to the application while the application servers remained within the private subnets, supporting a more secure and highly available architecture.


<img width="1600" height="728" alt="image" src="https://github.com/user-attachments/assets/58dd0888-776e-45a8-9863-5193c8dc922a" />
Fig 7.1: Shows the 3 private webservers running.

<img width="1600" height="687" alt="image" src="https://github.com/user-attachments/assets/6d76d0b0-b8fd-457a-88b1-e4ae89bf573b" />
Fig 7.2: Shows that a t3.small launch template was created for the 3 private webservers.

<img width="1600" height="694" alt="image" src="https://github.com/user-attachments/assets/f6ec49bf-86e5-4a0a-ae37-418c4ec23d9b" />
Fig 7.3: Shows the auto scaling group capacity overview


<img width="1600" height="717" alt="image" src="https://github.com/user-attachments/assets/ca8be75b-1ce6-45f5-a46a-2f5a73c9ee47" />
Fig 7.4: Shows the target group detail

<img width="1600" height="684" alt="image" src="https://github.com/user-attachments/assets/6f4fa20b-544d-44bb-9fa9-6506aae1838f" />
Fig 7.5: Shows the Load balancer details

<img width="1600" height="842" alt="image" src="https://github.com/user-attachments/assets/2bda6748-ff29-4be9-906c-baad878f05c8" />
Fig 7.6: Shows the website opened with My-auto-scaling-group-1-357161862.eu-north-1.elb.amazonaws.com


# Step 8: Configure Route 53 Hosted Zone

I configured Amazon Route 53 to connect my domain name to the Application Load Balancer.

- The Route 53 configuration included:
    - Creating a Public Hosted Zone in Amazon Route 53.
    - Copying the four AWS Name Servers assigned to the hosted zone.
    - Logging into Namecheap and replacing the default Name Servers with the AWS Name Servers.
    - Creating an A Record (Alias) pointing the domain to the Application Load Balancer.
    - Verifying that the domain successfully resolved to the deployed web application.
 
  <img width="1600" height="729" alt="image" src="https://github.com/user-attachments/assets/ffa2a270-f7ff-4d5a-a5ed-56aed1a08be7" />
Fig 8.1: Shows the hosted zones.

<img width="1600" height="796" alt="image" src="https://github.com/user-attachments/assets/3bd98dfa-a351-4916-8d2e-b30216aadc18" />
Fig 8.2: Shows that the default the default Namecheap Name Servers has been replaced with the AWS Name Servers.


# Step 9: Configure HTTPS (SSL Certificate)

I configured HTTPS for the web application using an SSL certificate from AWS Certificate Manager (ACM). The certificate was requested for my domain and the domain ownership was validated using a CNAME record in Route 53. After the certificate was issued, I configured the Application Load Balancer with an HTTPS listener on port 443 and attached the SSL certificate. HTTPS traffic was then routed to the Target Group.

- The HTTPS configuration included:
    - Opening AWS Certificate Manager (ACM).
    - Requesting a public SSL certificate for the domain.
    - Validating domain ownership using the required CNAME record in Route 53.
    - Waiting for the certificate status to change to Issued.
    - Opening the Application Load Balancer configuration.
    - Creating an HTTPS listener on Port 443.
    - Attaching the issued SSL certificate to the HTTPS listener.
    - Routing HTTPS traffic to the Target Group.
    - Testing the application using the HTTPS domain to confirm that secure access was working correctly.

<img width="1600" height="724" alt="image" src="https://github.com/user-attachments/assets/b855df2f-4d5d-4de3-b223-7297864115aa" />
Fig 9.1: Shows that the AWS Certificate was issued

<img width="1600" height="703" alt="image" src="https://github.com/user-attachments/assets/107aa46d-6c3b-480f-a6c4-a15c28b964da" />
Fig 9.2: Shows that the domain ownership was validated by creating the required CNAME DNS record in Route 53.

<img width="1600" height="686" alt="image" src="https://github.com/user-attachments/assets/843c9cd6-ba19-4bd5-b514-cbd826be8d2e" />
Fig 9.3: Shows that a new HTTPS (Port 443) Listener was created and that HTTPS traffic was routed to the Target Group.

<img width="1600" height="800" alt="image" src="https://github.com/user-attachments/assets/d2f1dead-95a5-4e9a-9dfc-366e66b272f1" />
Fig 9.4: shows that website is running on https://diademempire.online/


## Lessons Learned

Working on this project gave me practical experience in designing and deploying AWS infrastructure. Some of my major takeaways include:

- Understanding how public and private subnets work together within a VPC.
- Learning how a Jump Server provides controlled access to private servers.
- Understanding how a NAT Gateway enables private instances to access the internet.
- Learning how Amazon EFS provides shared storage across multiple servers.
- Understanding how an Application Load Balancer distributes incoming traffic.
- Gaining experience with infrastructure monitoring using Datadog and Slack notifications.
- Learning how to configure domain names and secure web applications using HTTPS.

One of my biggest takeaways was understanding how different AWS services work together to build a secure and highly available infrastructure.




