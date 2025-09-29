# Lección 7 — Soluciones

## Ejercicio 1: Comandos de ejemplo

```bash
docker network create mired
docker run -d --name redis --network mired redis:7-alpine
docker run --rm --network mired alpine sh -lc "apk add --no-cache redis && redis-cli -h redis ping"
docker network inspect mired
```
