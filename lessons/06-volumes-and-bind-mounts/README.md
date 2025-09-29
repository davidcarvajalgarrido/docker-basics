# 06. Volúmenes y bind mounts: persistencia y organización

- [Introducción](#introducción)
- [Cuándo usar volúmenes vs. bind mounts](#cuándo-usar-volúmenes-vs-bind-mounts)
- [Operativa básica](#operativa-básica)
- [Buenas prácticas](#buenas-prácticas)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Persistimos datos y conectamos el sistema de archivos del host con contenedores de forma segura y reproducible.

## Cuándo usar volúmenes vs. bind mounts
Los volúmenes los gestiona Docker y son la opción recomendada para datos persistentes de producción: están desacoplados del layout del host y facilitan backup y migración. Los bind mounts enlazan rutas del host y son ideales en desarrollo para editar código y ver cambios al vuelo. Evita montar todo el proyecto sin filtros si no es necesario: aumenta el acoplamiento y puede filtrar archivos sensibles.

## Operativa básica
Crea y lista volúmenes con:
```bash
docker volume create datos
docker volume ls
docker run -d --name db -v datos:/var/lib/postgresql/data postgres:16
```
Para bind mounts:
```bash
docker run -d --name web -p 8080:80 -v $(pwd)/public:/usr/share/nginx/html:ro nginx:alpine
```
El sufijo `:ro` monta en solo lectura, mitigando cambios accidentales.

## Buenas prácticas
Define rutas explícitas, documenta en README y evita depender de permisos implícitos. En Compose, nombra volúmenes en la sección `volumes:` y referencia desde servicios, facilitando limpieza y portabilidad.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.docker.com/storage/volumes/" target="_blank">Volumes</a>
- <a href="https://docs.docker.com/storage/bind-mounts/" target="_blank">Bind mounts</a>
