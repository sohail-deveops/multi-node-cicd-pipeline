# multi-node-cicd-pipeline
# Multi-Node CI/CD Pipeline

## Project Overview
This project demonstrates a distributed CI/CD pipeline using Jenkins Master and multiple agent nodes.

## Technologies Used
- Jenkins
- NFS
- SCP
- Maven
- Java
- AWS EC2

## Architecture
- Jenkins Master
- Build Node
- Test Node
- Deployment Node

## Pipeline Flow
1. GitHub Source Checkout
2. Build on Build Node
3. Store Artifact in NFS
4. Testing on Test Node
5. Deploy on Deployment Node

## Features
- Distributed Build Architecture
- Shared Artifact Management
- Automated Testing
- Automated Deployment

## Outcome
Successfully implemented a production-style multi-node CI/CD environment.