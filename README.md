# Containerized Application Deployment using ECS Fargate and EKS

## 📌 Project Overview
This project demonstrates deploying **containerized applications on AWS** using both **Amazon ECS (Fargate)** and **Amazon EKS (Kubernetes)**.

The goal of this project is to understand and compare AWS-managed container orchestration services while following real-world DevOps practices.

---

## 🏗 Architecture Overview
The project covers two deployment approaches:
- **ECS Fargate** – Serverless container deployment without managing EC2
- **EKS (Kubernetes)** – Managed Kubernetes cluster for container orchestration

Both approaches use Docker images and centralized logging with CloudWatch.

---

## 🛠 Tools & Technologies Used
- Docker
- Amazon ECS (Fargate)
- Amazon EKS (Kubernetes)
- AWS CloudWatch
- IAM
- AWS CLI
- kubectl

---

## ⚙️ ECS Fargate Deployment Workflow

### 1️⃣ Docker Image Creation
- Created Dockerfile for application
- Built Docker image locally
- Pushed image to Amazon ECR

---

### 2️⃣ Task Definition
- Defined container image
- Configured CPU & memory
- Set environment variables
- Configured CloudWatch logging

---

### 3️⃣ ECS Service (Fargate)
- Deployed task using Fargate launch type
- No EC2 instance management required
- Auto-scaling enabled
- Application exposed via Load Balancer

---

## ⚙️ EKS Deployment Workflow

### 1️⃣ EKS Cluster Setup
- Created EKS cluster
- Configured node groups
- Connected cluster using kubectl

---

### 2️⃣ Kubernetes Manifests
- Deployment YAML for application
- Service YAML to expose pods
- Managed replicas and rolling updates

---

### 3️⃣ Application Deployment
- Deployed containers using Kubernetes deployments
- Verified pods and services
- Accessed application through service endpoint

---

## 📊 Monitoring & Logging
- Application logs sent to CloudWatch
- Container health monitoring
- Kubernetes pod and node status checks

---

## 🔐 Security Considerations
- IAM roles for ECS tasks
- IAM roles for EKS worker nodes
- Secure image access via ECR
- Network isolation using VPC

---

## 🚀 Key Learnings
- Differences between ECS and EKS
- Serverless container deployment using Fargate
- Kubernetes-based container orchestration
- Docker image lifecycle
- Logging and monitoring containers

---

## 📌 Skills Demonstrated
- Built Docker images
- Deployed containerized apps using ECS Fargate
- Deployed containerized apps using EKS
- Kubernetes deployments and services
- AWS container services and monitoring

---

## 👤 Author
Saransh Anand
