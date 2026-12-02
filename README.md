# ShopSphere-ELK

Centralized Logging and Monitoring Infrastructure for the ShopSphere Microservices Project.

## Overview

ShopSphere-ELK is a centralized logging system built using the Elastic Stack (ELK) and Filebeat. It collects Spring Boot application logs, processes them using Logstash and Grok patterns, stores structured log data in Elasticsearch, and makes the logs searchable through Kibana.

## Technology Stack

- Elasticsearch 8.19.26
- Logstash 8.19.26
- Kibana 8.19.26
- Filebeat 8.19.26
- Docker and Docker Compose
- Spring Boot
- Java 21

## Architecture

Spring Boot Microservices
        |
        v
     Filebeat
        |
        v
     Logstash
   (Grok Parsing)
        |
        v
  Elasticsearch
        |
        v
      Kibana

## Features

- Centralized application log collection
- Filebeat-based log shipping
- Log processing using Logstash
- Grok-based Spring Boot log parsing
- Structured log fields such as:
  - log_level
  - service_name
  - log_message
- HTTP request and response logging
- Request duration extraction
- Search and analysis through Kibana
- Docker-based ELK deployment

## Project Structure

ShopSphere-ELK/
|
|-- docker-compose.yml
|-- filebeat.yml
|-- logstash.conf
|-- .gitignore
|-- README.md

## Services and Ports

| Service | Port |
|---------|------|
| Elasticsearch | 9200 |
| Kibana | 5601 |
| Logstash Beats Input | 5044 |

## Getting Started

### Prerequisites

- Docker Desktop
- Docker Compose
- A running Spring Boot application that generates log files

### 1. Clone the repository

```bash
git clone https://github.com/RomjanAli0266/ShopSphere-ELK.git
cd ShopSphere-ELK
```

### 2. Configure Filebeat log path

Update the log directory volume mapping in docker-compose.yml to match your local Spring Boot application's log directory.

Also verify the input path in filebeat.yml.

### 3. Start the ELK Stack

```bash
docker compose up -d
```

### 4. Check running containers

```bash
docker ps
```

### 5. Open Kibana

Visit:

http://localhost:5601

### 6. Check Elasticsearch

Visit:

http://localhost:9200

## Example Structured Log

```json
{
  "log_level": "INFO",
  "service_name": "product-service",
  "log_message": "Successfully fetched 1 products"
}
```

## Learning Outcomes

- Understanding centralized logging in microservices
- Working with the Elastic Stack
- Configuring Filebeat and Logstash
- Writing Grok parsing patterns
- Working with Elasticsearch indexes
- Searching and analyzing logs using Kibana
- Containerizing infrastructure using Docker Compose

## Author

**Romjan Ali**

Java Backend Developer | Spring Boot | Microservices

GitHub: https://github.com/RomjanAli0266

---

This project is part of my ShopSphere Microservices learning and portfolio journey.
