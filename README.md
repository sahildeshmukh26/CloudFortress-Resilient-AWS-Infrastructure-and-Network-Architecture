# ☁️ CloudFortress – Resilient AWS Infrastructure & Network Architecture

<p align="center">
  <b>Designing Secure, Scalable, and Highly Available Cloud Infrastructure on AWS</b>
</p>

## 📌 Project Overview

**CloudFortress** is an AWS Cloud Infrastructure and Network Architecture project focused on designing a secure, scalable, and resilient cloud environment using Amazon Web Services (AWS).

The project explores AWS Virtual Private Cloud (VPC), network segmentation, subnet architecture, routing mechanisms, and network security to establish a structured cloud networking environment.

The primary objective is to understand how cloud infrastructure components communicate, how network traffic is controlled, and how secure connectivity is maintained within an AWS environment.

## 🎯 Project Objectives

- Design a logically isolated AWS network using VPC.
- Implement public and private network segmentation.
- Configure routing mechanisms for controlled network communication.
- Understand secure connectivity between cloud resources.
- Apply AWS networking and infrastructure management concepts.
- Explore scalable and resilient cloud architecture.

## 🏗️ AWS Services & Technologies

| Service / Technology | Purpose |
|---|---|
| Amazon VPC | Isolated cloud networking |
| Public Subnets | Host resources requiring public connectivity |
| Private Subnets | Isolate internal resources |
| Internet Gateway | Enable internet connectivity |
| Route Tables | Control network traffic routing |
| NAT Gateway | Enable outbound internet access for private resources |
| Security Groups | Instance-level virtual firewall |
| Network ACLs | Subnet-level traffic filtering |
| Amazon EC2 | Cloud-based compute resources |
| AWS Management Console | Infrastructure configuration and management |

*The services listed describe the intended architecture and should be adjusted to match the components actually deployed in your project.*

## 🧩 Architecture Overview

The architecture follows a network-segmentation approach:

1. **VPC Creation:** Establish an isolated virtual network with a defined CIDR block.
2. **Subnet Segmentation:** Organize network resources into public and private subnets.
3. **Internet Connectivity:** Configure an Internet Gateway for public network access.
4. **Traffic Management:** Associate route tables with the appropriate subnets.
5. **Private Network Connectivity:** Use NAT Gateway where required for outbound connectivity.
6. **Network Security:** Apply Security Groups and Network ACLs to control traffic.

## 🔐 Security Implementation

- Network isolation through Amazon VPC.
- Controlled inbound and outbound traffic.
- Security Group-based access management.
- Network ACL-based subnet traffic filtering.
- Public and private subnet separation.
- Restricted access to internal resources.

## ⚙️ Prerequisites

Before implementing the architecture, ensure you have:

- An active AWS account.
- Basic understanding of cloud computing.
- Knowledge of IP addressing and CIDR notation.
- Understanding of public and private networking.
- Familiarity with AWS Management Console.

## 🚀 Implementation Workflow

1. Log in to the AWS Management Console.
2. Navigate to Amazon VPC.
3. Create a custom VPC with an appropriate CIDR block.
4. Configure public and private subnets.
5. Attach an Internet Gateway.
6. Configure route tables and subnet associations.
7. Configure NAT Gateway if required.
8. Create and configure Security Groups and Network ACLs.
9. Deploy EC2 instances if included in the architecture.
10. Validate connectivity and network access controls.

## 📚 Key Learning Outcomes

Through this project, I explored:

