# Lección 8 — Soluciones

## Ejercicio 1: Archivos ejemplo

```yaml
# compose.yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "${WEB_PORT:-8080}:80"
```
```env
# .env
WEB_PORT=8083
```
```bash
docker compose up -d
docker compose ps
```
```yaml
# compose.tools.yaml
services:
  adminer:
    image: adminer:latest
    profiles: ["tools"]
    ports: ["8084:8080"]
```
```bash
docker compose -f compose.yaml -f compose.tools.yaml --profile tools up -d
```
