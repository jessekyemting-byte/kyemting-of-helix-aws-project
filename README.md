# Kyemting of Helix | AWS Web Server Deployment

**Deployed by:** Jesse James Kyemting  
**Deployment Date:** 8th June, 2026  
**Live Server IP:** http://13.62.47.68  
**Platform:** Amazon EC2 | Ubuntu 26.04 LTS  

---

## Project Overview

This project involved designing, securing, and deploying a publicly accessible 
web server on AWS from scratch. Every networking component was built manually 
to ensure a full understanding of each layer of the infrastructure.

---

## Architecture

![Architecture Diagram](diagrams/architecture-diagram.png)

**Traffic flow:**  
Internet Users → Kyemting - IGW → Kyemting - RT → Kyemting of Helix - Public Subnet → Kyemting - SG → Kyemting - Web Server (EC2) → Nginx

---

## Resources Created

| Resource | Name | Configuration |
|---|---|---|
| VPC | Kyemting of Helix | 10.0.0.0/16 |
| Subnet | Kyemting of Helix - Public Subnet | 10.0.1.0/24 |
| Internet Gateway | Kyemting - IGW | Attached to VPC |
| Route Table | Kyemting - RT | 0.0.0.0/0 to IGW |
| Security Group | Kyemting - SG | Ports 22, 80, 443 |
| EC2 Instance | Kyemting - Web Server | t2.micro, Ubuntu |

---

## Security Measures

- IAM user created with least privilege (no root account used)
- SSH (port 22) restricted to deployer's IP only
- HTTP/HTTPS open to public for web access
- Key-based SSH authentication (kyemting-key.pem)

---

## Screenshots

All AWS resource screenshots are in the `/screenshots` folder.

---

## Project Report

Full project documentation is in `/docs/Kyemting_of_Helix_Project_Report.docx`

---

## Skills Demonstrated

VPC Networking | Subnets | Internet Gateway | Route Tables | EC2 | 
Security Groups | IAM | Linux Administration | Nginx | SSH | Troubleshooting
