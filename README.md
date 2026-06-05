# CodeAlpha Jenkins Remoting Project

## Project Overview

This project demonstrates Jenkins Remoting by configuring a Jenkins Controller and Jenkins Agent using Docker containers. The setup enables distributed builds, remote job execution, workload distribution, and node isolation for improved security.

## Objectives

- Configure Jenkins Controller and Agent
- Connect remote Jenkins nodes using Jenkins Remoting
- Execute builds on remote agents
- Distribute workloads across nodes
- Improve security using node isolation

## Technologies Used

- Jenkins
- Docker
- Docker Network
- Linux
- GitHub

## Architecture

```
                Jenkins Controller
                         |
                         |
                  Jenkins Remoting
                         |
                         |
                 Jenkins Agent Node
```

## Project Structure

```
CodeAlpha_Jenkins_Remoting/
│
├── screenshots/
│
├── README.md
│
└── optional docker-compose.yml
```

## Jenkins Controller Setup

### Create Docker Network

```bash
docker network create jenkins-net
```

### Create Jenkins Volume

```bash
docker volume create jenkins_home
```

### Run Jenkins Controller

```bash
docker run -d \
  --name jenkins-controller \
  --network jenkins-net \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```

## Access Jenkins

Open:

```
http://localhost:8080
```

Retrieve initial password:

```bash
docker exec jenkins-controller \
cat /var/jenkins_home/secrets/initialAdminPassword
```

## Agent Configuration

### Pull Agent Image

```bash
docker pull jenkins/inbound-agent
```

### Create Jenkins Agent Node

Navigate to:

```
Manage Jenkins
→ Nodes
→ New Node
```

Configure:

```
Name: docker-agent
Type: Permanent Agent
```

Agent Settings:

```
Remote Root Directory:
/home/jenkins

Labels:
linux docker

Usage:
Use this node as much as possible
```

## Launch Agent Container

```bash
docker run -d \
  --name jenkins-agent \
  --network jenkins-net \
  jenkins/inbound-agent \
  -url http://jenkins-controller:8080 \
  <AGENT_SECRET> \
  docker-agent
```

## Verify Agent Connection

Navigate to:

```
Manage Jenkins
→ Nodes
```

Status should show:

```
docker-agent
Online
```

## Create Test Build Job

Create a Freestyle Project:

```
Remote-Build-Test
```

Build Step:

```bash
#!/bin/bash
hostname
whoami
date
```

Restrict Build To:

```
linux
```

## Execute Build

Click:

```
Build Now
```

Verify build executes on the remote agent.

## Distributed Build Demonstration

Additional agents can be added to:

- Balance workloads
- Execute parallel jobs
- Improve scalability

## Security Benefits

### Node Isolation

- Controller manages scheduling only
- Agents perform build execution
- Reduced attack surface
- Better workload separation

## Monitoring

### View Controller Logs

```bash
docker logs jenkins-controller
```

### View Agent Logs

```bash
docker logs jenkins-agent
```

## Learning Outcomes

- Jenkins administration
- Jenkins Remoting
- Distributed builds
- Docker networking
- Agent management
- Build scheduling
- Node isolation and security

## Author

Gabriel Akinshola

## Internship

CodeAlpha DevOps Internship
