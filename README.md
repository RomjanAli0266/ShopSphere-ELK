# ShopSphere-ELK

**Centralized logging and monitoring for the ShopSphere microservices
project using the Elastic Stack, Filebeat, and Docker Compose.**

ShopSphere-ELK collects application log files from ShopSphere Spring
Boot services, ships them with Filebeat, parses them in Logstash, stores
the events in Elasticsearch, and makes them searchable in Kibana.

## Architecture

``` mermaid
flowchart LR
    A["ShopSphere Spring Boot<br/>Microservices"] --> B["Application log files"]
    B --> C["Filebeat<br/>filestream"]
    C --> D["Logstash<br/>Beats input + Grok"]
    D --> E["Elasticsearch<br/>shopsphere-logs-*"]
    E --> F["Kibana<br/>Discover"]
```

## Technology stack

  Technology       Version / purpose
  ---------------- ------------------------------------------
  Elasticsearch    8.19.26 --- stores searchable log events
  Logstash         8.19.26 --- parses and transforms logs
  Kibana           8.19.26 --- searches and explores logs
  Filebeat         8.19.26 --- tails and ships log files
  Docker Compose   Runs the ELK services
  Spring Boot      Produces application logs
  Java             21 (ShopSphere services)

## Features

-   Centralized collection of Spring Boot service logs
-   Filebeat `filestream` input for application log files
-   Logstash Grok parsing for Spring Boot log format
-   Structured fields including `log_level`, `service_name`, and
    `log_message`
-   Parses HTTP request completion logs, including method, path, status,
    and duration when present
-   Elasticsearch daily index pattern: `shopsphere-logs-YYYY.MM.dd`
-   Search and analysis in Kibana Discover
-   Persistent Elasticsearch data volume
-   Configurable host log directory using a local `.env` file

## Repository structure

``` text
ShopSphere-ELK/
├── docker-compose.yml
├── filebeat.yml
├── logstash.conf
├── .env.example
├── .gitignore
└── README.md
```

## Prerequisites

-   Docker Desktop installed and running
-   Docker Compose (included with current Docker Desktop)
-   A ShopSphere Spring Boot service running and writing to a log file
-   Git, if cloning this repository

## Getting started

### 1. Clone the repository

``` powershell
git clone https://github.com/RomjanAli0266/ShopSphere-ELK.git
cd ShopSphere-ELK
```

### 2. Configure the application log directory

Create your private local environment file from the example:

``` powershell
Copy-Item .env.example .env
notepad .env
```

In `.env`, set `PRODUCT_LOG_PATH` to the **folder** that contains
`product-service.log`.

Example for Windows (use forward slashes):

``` env
PRODUCT_LOG_PATH=C:/path/to/product-service/logs
```

Do not commit your `.env` file. It contains a machine-specific path. The
repository's `.gitignore` excludes it.

Filebeat is configured to read this file inside the container:

``` text
/logs/product-service.log
```

If your log file has a different name, update the path in `filebeat.yml`
as well.

### 3. Start the stack

``` powershell
docker compose config --quiet
docker compose up -d
```

### 4. Confirm the containers are running

``` powershell
docker compose ps
```

You should see Elasticsearch, Logstash, Kibana, and Filebeat running.

### 5. Open the services

  Service                Local URL
  ---------------------- -----------------------
  Kibana                 http://localhost:5601
  Elasticsearch          http://localhost:9200
  Logstash Beats input   `localhost:5044`

The Compose configuration binds the web/API ports to `127.0.0.1` for
local development. This setup is intended for learning and local use,
not production deployment.

## View logs in Kibana

1.  Open [Kibana](http://localhost:5601).
2.  Go to **Stack Management → Data Views** and create a data view:
    -   Name: `ShopSphere Logs`
    -   Index pattern: `shopsphere-logs-*`
    -   Timestamp field: `@timestamp`
3.  Open **Discover** and select `ShopSphere Logs`.
4.  Set the time range to include the time when your service generated
    logs.
5.  Search or filter using fields such as `service_name`, `log_level`,
    or `log_message`.

Example filters:

``` text
service_name : "product-service"
log_level : "ERROR"
```

## Example parsed event

A Spring Boot log line is parsed into fields similar to:

``` json
{
  "log_level": "INFO",
  "service_name": "product-service",
  "log_message": "Successfully fetched 1 products"
}
```

The original log line is also retained in the `message` field.
Additional fields are extracted from matching HTTP completion messages.

## Useful commands

``` powershell
# Check container status
docker compose ps

# Follow Filebeat logs
docker compose logs -f filebeat

# Follow Logstash logs
docker compose logs -f logstash

# Restart the stack
docker compose restart

# Stop the stack (preserves Elasticsearch data)
docker compose down
```

To remove the containers **and** the Elasticsearch data volume:

``` powershell
docker compose down -v
```

Use `down -v` carefully: it deletes the stored Elasticsearch data.

## Troubleshooting

-   **No logs in Kibana:** confirm the Spring Boot service is writing to
    `product-service.log`, check `PRODUCT_LOG_PATH` in `.env`, and
    verify the path in `filebeat.yml` is `/logs/product-service.log`.

-   **Filebeat cannot connect to Logstash:** check that Logstash is
    running and listening on port `5044`:

    ``` powershell
    docker compose logs --tail 50 logstash
    ```

-   **No matching records in Discover:** choose the `ShopSphere Logs`
    data view and widen the time range.

-   **Compose configuration issue:** validate your configuration:

    ``` powershell
    docker compose config --quiet
    ```

## Learning outcomes

-   Centralized logging for microservices
-   Filebeat file harvesting and log shipping
-   Logstash pipeline configuration and Grok patterns
-   Structured log data in Elasticsearch
-   Searching and filtering application logs in Kibana
-   Running logging infrastructure with Docker Compose

## Author

**Romjan Ali**\
Java Backend Developer \| Spring Boot \| Microservices

GitHub: [RomjanAli0266](https://github.com/RomjanAli0266)

This project is part of my ShopSphere microservices learning and
portfolio journey.
