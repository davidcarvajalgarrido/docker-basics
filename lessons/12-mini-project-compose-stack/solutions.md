# Lección 12 — Soluciones

## Ejercicio 1: Cambios sugeridos

```yaml
# extracto de compose.yaml
services:
  app:
    build: ./app
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:3000/"]
      interval: 10s
      timeout: 3s
      retries: 3
    restart: unless-stopped
```
```yaml
# archivo adicional compose.metrics.yaml
services:
  adminer:
    image: adminer:latest
    profiles: ["metrics"]
    ports:
      - "${ADMINER_PORT:-8084}:8080"
```
```env
# .env
POSTGRES_PASSWORD=secret
POSTGRES_DB=appdb
WEB_PORT=8080
ADMINER_PORT=8084
```
