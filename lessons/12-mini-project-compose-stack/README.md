# 12. Mini-proyecto: stack web con Compose (app + base de datos + reverse proxy)

- [Introducción](#introducción)
- [Diseño del stack](#diseño-del-stack)
- [Implementación con Compose](#implementación-con-compose)
- [Ejecución y verificación](#ejecución-y-verificación)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Construimos y levantamos un stack completo con una app, una base de datos y un reverse proxy, aplicando todo lo aprendido.

## Diseño del stack
El objetivo es levantar una aplicación web simple, una base de datos Postgres y un reverse proxy Nginx. La app se construirá desde un Dockerfile, se conectará a la base por nombre de servicio y expondrá tráfico HTTP a través del proxy. Definiremos variables en `.env`, volúmenes para persistencia y una red por defecto creada por Compose.

## Implementación con Compose
Partimos de un repositorio con:
```
app/
  Dockerfile
  server.js
  package.json
compose.yaml
.env
```
`compose.yaml`:
```yaml
services:
  db:
    image: postgres:16
    environment:
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
  app:
    build: ./app
    environment:
      - DATABASE_URL=postgres://postgres:${POSTGRES_PASSWORD}@db:5432/postgres
    depends_on:
      - db
  proxy:
    image: nginx:alpine
    ports:
      - "${WEB_PORT:-8080}:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app
volumes:
  pgdata: {}
```
`nginx.conf` mínimo:
```
server {
  listen 80;
  location / {
    proxy_pass http://app:3000;
  }
}
```
Dockerfile de `app` (Node de ejemplo):
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```
`.env`:
```
POSTGRES_PASSWORD=secret
WEB_PORT=8080
```
Y `server.js`:
```js
const http = require('http');
const server = http.createServer((_, res) => res.end('Hello Compose'));
server.listen(3000);
```

## Ejecución y verificación
Con los archivos listos, ejecuta:
```bash
docker compose up -d --build
docker compose ps
docker compose logs -f
```
Accede a `http://localhost:8080` y verifica la respuesta. Comprueba que `db` almacena datos en el volumen `pgdata`. Para parar y limpiar recursos temporales, `docker compose down` (añade `-v` si quieres borrar volúmenes, con cuidado).

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.docker.com/compose/compose-file/" target="_blank">Compose file reference</a>
- <a href="https://docs.docker.com/compose/" target="_blank">Networking y volumes en Compose</a>
