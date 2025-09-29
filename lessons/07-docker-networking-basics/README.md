# 07. Redes en Docker: bridge, host, overlay (visión básica) y comunicación

- [Introducción](#introducción)
- [Drivers de red comunes](#drivers-de-red-comunes)
- [Redes personalizadas y DNS interno](#redes-personalizadas-y-dns-interno)
- [Exposición hacia el host](#exposición-hacia-el-host)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Entendemos cómo se conectan contenedores entre sí y con el exterior: drivers, resolución de nombres y mapeo de puertos.

## Drivers de red comunes
El driver `bridge` (por defecto en Docker local) crea una red NAT aislada; `host` comparte la pila del host (útil en Linux para rendimiento, pero sin aislamiento de puertos); `overlay` conecta múltiples hosts y aparece en orquestadores como Swarm. Para el día a día en desarrollo, `bridge` y redes personalizadas son suficientes.

## Redes personalizadas y DNS interno
Al crear una red bridge nombrada, Docker habilita resolución de contenedores por nombre de servicio. Esto permite que `app` contacte a `db` usando `db:5432` sin conocer IPs.
```bash
docker network create appnet
docker run -d --name db --network appnet postgres:16
docker run -d --name app --network appnet nginx:alpine
```
Un `docker inspect` sobre la red muestra los endpoints conectados.

## Exposición hacia el host
Para acceder desde tu máquina, sigue mapeando puertos con `-p`. Recuerda: `EXPOSE` en la imagen solo documenta; no publica. Evita colisiones de puertos y define convenciones por proyecto.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.docker.com/network/" target="_blank">Networking overview</a>
- <a href="https://docs.docker.com/engine/reference/commandline/network/" target="_blank">docker network</a>
