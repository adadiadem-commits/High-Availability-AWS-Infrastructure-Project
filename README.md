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

The Jump Server provides controlled administrative access to the private web servers, while the Application Load Balancer distributes incoming web traffic to the private servers.

Project Outcome

The completed infrastructure demonstrates practical knowledge of AWS networking, secure server access, high availability, load balancing, shared storage, monitoring, and cloud infrastructure security.
