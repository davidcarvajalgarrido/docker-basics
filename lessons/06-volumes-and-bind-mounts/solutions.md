# Lección 6 — Soluciones

## Ejercicio 1: Comandos guía

```bash
docker volume create pgdata
docker run -d --name pg -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data -p 5432:5432 postgres:16
docker rm -f pg
docker run -d --name pg -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data -p 5432:5432 postgres:16

mkdir -p public && echo "hola" > public/index.html
docker run -d --name web2 -p 8082:80 -v "$PWD/public":/usr/share/nginx/html:ro nginx:alpine
```
