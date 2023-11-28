Welcome to the Geckos DataVisor wiki!

1. Core concept:
```mermaid
flowchart LR
  be_server[Backend Server - Golang]
  web_ui[Web UI - Flutter]
  desktop_app[Desktop Application - Flutter]
  mobile_app[Mobile Application - Flutter]

  postgresql((PostgreSQL))
  mongodb((MongoDB))
  mysql((MySQL))

  web_ui --> be_server
  desktop_app --> be_server
  mobile_app --> be_server

  be_server --> postgresql
  be_server --> mongodb
  be_server --> mysql
```
