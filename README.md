# AWS Three-Tier Web Application Architecture

## Project Overview
This project implements a scalable, secure, and high-performance three-tier web application using Amazon Web Services (AWS).

## AWS Region
Asia Pacific (Mumbai) – `ap-south-1`

## Architecture

The application consists of three layers:

1. **Web Tier:** Two Ubuntu EC2 instances running Nginx, distributed through an internet-facing Application Load Balancer.
2. **Application Tier:** Two private Ubuntu EC2 instances running a Python Flask application, accessed through an internal Application Load Balancer.
3. **Database Tier:** Amazon RDS MySQL deployed in private database subnets.

## AWS Services Used
- Amazon VPC
- Public and Private Subnets
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- Amazon EC2
- AWS Systems Manager Session Manager
- Application Load Balancer (Public and Internal)
- Amazon RDS MySQL
- IAM Roles
- Nginx
- Python Flask

## Implementation and Testing
- Created a custom VPC with six subnets across two Availability Zones.
- Configured routing and network security using route tables and security groups.
- Deployed two application servers and two web servers.
- Configured internal and public load balancing.
- Connected Flask applications to the RDS MySQL database.
- Configured Nginx as a reverse proxy to the internal Application Load Balancer.
- Implemented a web-based feedback form.
- Successfully submitted feedback and verified the stored record using an SQL SELECT query.

## Project Outcome
Successfully implemented and tested an end-to-end AWS three-tier web application with load balancing, private application and database tiers, and persistent feedback storage.

## Repository
Forked from: https://github.com/Vennilavanguvi/Three-Tier-Architecture

**Note:** AWS infrastructure was deployed and tested separately in a personal AWS account in the Mumbai region.
