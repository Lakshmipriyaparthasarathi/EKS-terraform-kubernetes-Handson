🚀 EKS Terraform Kubernetes Hands-on Project

📌 Project Overview

This project demonstrates how to deploy a containerized web application on AWS using Infrastructure as Code (Terraform) and Kubernetes (EKS).

The main goal is to automate cloud infrastructure creation and deploy a scalable web application (NGINX) on AWS.

Terraform is used to create all AWS resources, and Kubernetes (EKS) is used to deploy and manage the application.

🏗️ Architecture

Terraform → AWS VPC → Subnets → Internet Gateway → EKS Cluster → Worker Nodes (EC2) → Kubernetes Pods → NGINX Application → LoadBalancer → Internet 🌐

⚙️ Tools & Technologies Used

☁️ AWS (VPC, EKS, EC2, IAM, LoadBalancer)
📦 Terraform (Infrastructure as Code)
☸️ Kubernetes
🖥️ kubectl
🐳 Docker (NGINX image)
🧑‍💻 Git & GitHub

🚀 Step-by-Step Implementation

1️⃣ AWS Configuration
Configured AWS CLI using access keys to connect local machine with AWS.

2️⃣ Infrastructure Creation using Terraform
Created AWS resources using Terraform:

🌐 VPC (Virtual Private Cloud)
🔀 Public and Private Subnets
🌍 Internet Gateway
🛣️ Route Tables
☸️ EKS Cluster
💻 Node Groups (EC2 instances)

3️⃣ Kubernetes Cluster Setup

Created EKS cluster using Terraform
Connected kubectl to cluster using kubeconfig

4️⃣ Application Deployment

Deployed NGINX application using Kubernetes Deployment
Pods were created inside worker nodes

5️⃣ Service Exposure

Exposed application using LoadBalancer service
AWS automatically created a public Elastic Load Balancer 🌐

🌐 Final Output

✔ Kubernetes cluster created successfully
✔ NGINX application deployed successfully
✔ Application exposed to internet using AWS LoadBalancer
✔ Public URL generated and accessible via browser

👉 Application URL:
(🔗 (http://a59a9153d779b417e9c22a81cb2a37a1-2113579924.ap-south-1.elb.amazonaws.com/)
