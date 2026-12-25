# AWS Three-Tier Architecture Project

## Project Overview

This project demonstrates the design and deployment of a scalable, secure, and high-performance web application using AWS Three-Tier Architecture.

The application is developed using Python Flask and MySQL and deployed on Amazon Web Services.

## Architecture Diagram

![AWS Three-Tier Architecture](Architecture/SLT-AWS-Three-Tier-Architecture-Updated.png)

## AWS Services Used

- Amazon VPC
- Public and Private Subnets
- Internet Gateway
- NAT Gateway
- Amazon EC2
- Application Load Balancer
- Target Groups
- Auto Scaling Group
- Launch Template
- Amazon RDS (MySQL)
- Security Groups
- Route Tables

## Architecture Components

### 1. Presentation Layer (Web Tier)
- Public Application Load Balancer
- Nginx Web Server
- EC2 Instances
- Auto Scaling Group

### 2. Application Layer (App Tier)
- Internal Application Load Balancer
- Python Flask Application
- Gunicorn Application Server

### 3. Database Layer (Database Tier)
- Amazon RDS MySQL
- Private Database Subnets
- Database Security Group

## Auto Scaling Configuration

- Auto Scaling Group: SLT-WEB-ASG
- Launch Template: SLT-WEB-LT
- Minimum Capacity: 1
- Desired Capacity: 1
- Maximum Capacity: 2
- Target Tracking Policy: Average CPU Utilization 50%

## Application Features

- Submit feedback through a web form.
- Process requests using Flask.
- Store feedback records in MySQL RDS.
- Access the application through a Public Application Load Balancer.

## Project Documentation

Detailed project report and AWS implementation screenshots are available in the Documentation folder.

## Technologies Used

- Python
- Flask
- MySQL
- Nginx
- Gunicorn
- AWS
- Linux
- Git and GitHub

## AWS Region

Asia Pacific (Mumbai) – ap-south-1

## Project Status

Successfully deployed and tested.
