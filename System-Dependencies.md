This document outlines all dependencies between components in the Dinky Server system using visual diagrams.

## Service Dependencies

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#ff79c6', 'primaryTextColor': '#f8f8f2', 'primaryBorderColor': '#bd93f9', 'lineColor': '#f8f8f2', 'secondaryColor': '#6272a4', 'tertiaryColor': '#44475a' }}}%%
graph TD
    %% Core Infrastructure
    Traefik[Traefik Proxy]
    Cloudflared[Cloudflare Tunnel]
    Pihole[Pi-hole DNS]
    Portainer[Portainer]
    
    %% Mail Services
    MailServer[Mail Server]
    MailAPI[Mail API]
    
    %% Websites
    Websites[Websites]
    
    %% Monitoring Stack
    Grafana[Grafana Dashboard]
    Prometheus[Prometheus]
    Loki[Loki]
    Tempo[Tempo]
    Pyroscope[Pyroscope]
    OtelCollector[OpenTelemetry Collector]
    Promtail[Promtail]
    
    %% Infrastructure Dependencies
    Cloudflared --> Traefik
    
    %% Mail Dependencies
    MailAPI --> MailServer
    Websites --> MailAPI
    
    %% Monitoring Dependencies
    Grafana --> Prometheus
    Grafana --> Loki
    Grafana --> Tempo
    Grafana --> Pyroscope
    Promtail --> Loki
    OtelCollector --> Prometheus
    OtelCollector --> Loki
    OtelCollector --> Tempo
    OtelCollector --> Pyroscope
    
    %% Groups
    subgraph Core["Core Infrastructure"]
        Traefik
        Cloudflared
        Pihole
        Portainer
    end
    
    subgraph Mail["Mail Services"]
        MailServer
        MailAPI
    end
    
    subgraph Web["Websites"]
        Websites
    end
    
    subgraph Monitoring["Monitoring Stack"]
        Grafana
        Prometheus
        Loki
        Tempo
        Pyroscope
        OtelCollector
        Promtail
    end
    
    %% Styling
    classDef core fill:#ff79c6,stroke:#bd93f9,stroke-width:2px,color:#f8f8f2;
    classDef mail fill:#8be9fd,stroke:#bd93f9,stroke-width:2px,color:#282a36;
    classDef web fill:#50fa7b,stroke:#bd93f9,stroke-width:2px,color:#282a36;
    classDef monitoring fill:#bd93f9,stroke:#ff79c6,stroke-width:2px,color:#f8f8f2;
    
    class Traefik,Cloudflared,Pihole,Portainer core;
    class MailServer,MailAPI mail;
    class Websites web;
    class Grafana,Prometheus,Loki,Tempo,Pyroscope,OtelCollector,Promtail monitoring;
```

## Network Dependencies

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#ff79c6', 'primaryTextColor': '#f8f8f2', 'primaryBorderColor': '#bd93f9', 'lineColor': '#f8f8f2', 'secondaryColor': '#6272a4', 'tertiaryColor': '#44475a' }}}%%
graph TD
    %% Networks
    TraefikNet[traefik_network]
    MailNet[mail-internal]
    
    %% Services
    Traefik[Traefik Proxy]
    Cloudflared[Cloudflare Tunnel]
    Pihole[Pi-hole DNS]
    Portainer[Portainer]
    MailServer[Mail Server]
    MailAPI[Mail API]
    Websites[Websites]
    Monitoring[Monitoring Stack]
    
    %% Network Connections
    Traefik --- TraefikNet
    Cloudflared --- TraefikNet
    Pihole --- TraefikNet
    Portainer --- TraefikNet
    MailServer --- TraefikNet
    MailServer --- MailNet
    MailAPI --- TraefikNet
    MailAPI --- MailNet
    Websites --- TraefikNet
    Websites --- MailNet
    Monitoring --- TraefikNet
    
    %% Styling
    classDef network fill:#6272a4,stroke:#f8f8f2,stroke-width:1px,color:#f8f8f2;
    classDef service fill:#8be9fd,stroke:#bd93f9,stroke-width:2px,color:#282a36;
    
    class TraefikNet,MailNet network;
    class Traefik,Cloudflared,Pihole,Portainer,MailServer,MailAPI,Websites,Monitoring service;
```

## Environment Variable Dependencies

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#ff79c6', 'primaryTextColor': '#f8f8f2', 'primaryBorderColor': '#bd93f9', 'lineColor': '#f8f8f2', 'secondaryColor': '#6272a4', 'tertiaryColor': '#44475a' }}}%%
graph TD
    %% Environment Files
    EnvFile[.env File]
    
    %% Services
    Traefik[Traefik Proxy]
    Cloudflared[Cloudflare Tunnel]
    Pihole[Pi-hole DNS]
    MailServer[Mail Server]
    MailAPI[Mail API]
    Grafana[Grafana]
    
    %% Environment Variables
    EnvFile --> |SERVER_IP| Traefik
    EnvFile --> |DOMAIN_NAME| Traefik
    EnvFile --> |TUNNEL_ID| Cloudflared
    EnvFile --> |TUNNEL_TOKEN| Cloudflared
    EnvFile --> |PIHOLE_PASSWORD| Pihole
    
    EnvFile --> |MAIL_DOMAIN| MailServer
    EnvFile --> |MAIL_HOSTNAME| MailServer
    EnvFile --> |DEFAULT_FROM| MailServer
    EnvFile --> |SMTP_RELAY_HOST| MailServer
    EnvFile --> |SMTP_RELAY_PORT| MailServer
    EnvFile --> |SMTP_RELAY_USERNAME| MailServer
    EnvFile --> |SMTP_RELAY_PASSWORD| MailServer
    EnvFile --> |USE_TLS| MailServer
    
    EnvFile --> |DEFAULT_FROM| MailAPI
    EnvFile --> |ALLOWED_HOSTS| MailAPI
    
    EnvFile --> |GRAFANA_PASSWORD| Grafana
    
    %% Styling
    classDef env fill:#ff5555,stroke:#f8f8f2,stroke-width:2px,color:#f8f8f2;
    classDef service fill:#8be9fd,stroke:#bd93f9,stroke-width:2px,color:#282a36;
    
    class EnvFile env;
    class Traefik,Cloudflared,Pihole,MailServer,MailAPI,Grafana service;
```

## Configuration Dependencies

Key configuration files and their relationships:

* `docker-compose.yml` - Main configuration file defining all services
* `.env` - Environment variables used by all services
* `services/mail-server/postfix-main.cf` - Postfix configuration template
* `services/mail-server/start.sh` - Mail server startup script
* `apis/mail-api/main.go` - Mail API source code
* `infrastructure/traefik/traefik.yml` - Traefik configuration
* `infrastructure/cloudflared/config.yml` - Cloudflare Tunnel configuration
* `monitoring/prometheus/prometheus.yml` - Prometheus configuration

## Required Configuration

The following environment variables must be configured in `.env` for proper operation:

### Core Infrastructure
* `PROJECT` - Project name
* `DOMAIN_NAME` - Base domain for all services
* `SERVER_IP` - IP address of the server
* `TUNNEL_ID` - Cloudflare Tunnel ID
* `TUNNEL_TOKEN` - Cloudflare Tunnel Token
* `PIHOLE_PASSWORD` - Pi-hole admin password

### Mail Services
* `MAIL_DOMAIN` - Domain for mail services
* `MAIL_HOSTNAME` - Hostname for mail server
* `DEFAULT_FROM` - Default sender email address
* `SMTP_RELAY_HOST` - SMTP relay host (usually smtp.gmail.com)
* `SMTP_RELAY_PORT` - SMTP relay port (usually 587)
* `SMTP_RELAY_USERNAME` - SMTP relay username
* `SMTP_RELAY_PASSWORD` - SMTP relay password (app password for Gmail)
* `USE_TLS` - Whether to use TLS (yes/no)

### Monitoring
* `GRAFANA_PASSWORD` - Grafana admin password 