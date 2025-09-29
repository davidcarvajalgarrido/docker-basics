# 05. Dockerfile: instrucciones esenciales y build

- [Introducción](#introducción)
- [Principios de un buen Dockerfile](#principios-de-un-buen-dockerfile)
- [Instrucciones clave](#instrucciones-clave)
- [Construcción y etiquetado](#construcción-y-etiquetado)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Escribimos Dockerfiles claros y reproducibles usando las instrucciones básicas y construyendo imágenes eficientes.

## Principios de un buen Dockerfile
Un Dockerfile es una receta declarativa: cada instrucción genera una capa. Ordenar bien las instrucciones maximiza la caché y minimiza el tamaño. Empieza por una base fiable y mínima, copia solo lo necesario, fija versiones y evita instalar herramientas no esenciales. El comando por defecto debe ejecutar tu aplicación en primer plano.

## Instrucciones clave
Las piezas básicas son:

- `FROM`: define la imagen base.
- `WORKDIR`: establece el directorio de trabajo.
- `COPY`/`ADD`: incorporan archivos.
- `RUN`: ejecuta comandos en build (genera una capa).
- `EXPOSE`: documenta puertos (no los publica).
- `ENV`: fija variables en la imagen.
- `CMD` y `ENTRYPOINT`: declaran el proceso por defecto.

Un ejemplo mínimo para una app Node:
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

## Construcción y etiquetado
Construye con `docker build -t miapp:1.0 .`. Usa etiquetas semánticas y, si publicas, añade un tag adicional como `latest` solo si mantienes disciplina de versiones. Repite builds para observar la caché: cambios en archivos copiados invalidan capas posteriores.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.docker.com/engine/reference/builder/" target="_blank">Dockerfile reference</a>
- <a href="https://docs.docker.com/build/building/" target="_blank">Build con docker build</a>
