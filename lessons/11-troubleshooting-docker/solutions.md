# Lección 11 — Soluciones

## Ejercicio 1: Comandos útiles

```bash
docker run -d -p 8080:80 --name web1 nginx:alpine
docker run -d -p 8080:80 --name web2 nginx:alpine || true
docker logs web2

docker stats

docker run --name roto alpine some-bad-command || true
docker logs roto
docker inspect -f '{{.State.ExitCode}} {{.State.Error}}' roto
```
