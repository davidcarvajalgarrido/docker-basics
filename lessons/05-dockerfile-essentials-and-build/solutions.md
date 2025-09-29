# Lección 5 — Soluciones

## Ejercicio 1: Ejemplo de solución (Node)

```dockerfile
# Dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```
```js
// server.js
const http = require('http');
const server = http.createServer((_, res) => { res.writeHead(200); res.end('OK'); });
server.listen(3000);
```
```bash
docker build -t http-ok:1.0 .
docker run -d -p 8081:3000 --name http-ok http-ok:1.0
```
