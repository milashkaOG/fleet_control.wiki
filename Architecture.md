# Architecture

FleetControl реализован как серверное приложение на Node.js и Express с PostgreSQL в качестве основной базы данных.

## Общая схема

```text
Client
  |
  | HTTP
  v
FleetControl API
Node.js / Express
  |
  | SQL
  v
PostgreSQL