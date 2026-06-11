# Module 13 Assignment - Jenkins CI/CD and Zabbix Monitoring

This repository contains a simple Node.js application for the Module 13 assignment.

## Application Structure
- `app.js` - Simple HTTP server
- `test.js` - Basic test script
- `package.json` - Node.js project configuration
- `Jenkinsfile` - Jenkins pipeline configuration

## Getting Started

### 1. Jenkins Installation
- Install Jenkins locally or on a VM
- Access Jenkins at http://localhost:8080
- Complete the initial setup

### 2. Create GitHub Repository
- Push this code to a GitHub repository
- Update the Jenkinsfile with your repository URL

### 3. Configure Jenkins Pipeline
- Create a new Pipeline job in Jenkins
- Configure the job to use your GitHub repository
- Run the pipeline

### 4. Zabbix Setup
- Install Zabbix server or use a hosted/demo setup
- Add your system as a host
- Configure CPU and Memory monitoring
- Create an alert trigger

## Jenkins Pipeline Stages
1. Checkout - Pull code from GitHub
2. Build - Install dependencies
3. Test - Run basic tests
4. Deploy - Deploy the application
