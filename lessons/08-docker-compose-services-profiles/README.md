# 08. Docker Compose: servicios, variables, perfiles y orquestación local

- [Introducción](#introducción)
- [Estructura de compose.yaml](#estructura-de-composeyaml)
- [Variables y archivos .env](#variables-y-archivos-env)
- [Perfiles y overrides](#perfiles-y-overrides)
- [Recursos adicionales](#recursos-adicionales)

## Introducción
Modelamos una aplicación multi-contenedor con un archivo `compose.yaml`, usando variables y perfiles para escenarios flexibles.

## Estructura de compose.yaml
Un archivo Compose declara servicios, redes y volúmenes. Cada servicio define su imagen o build, variables, puertos, dependencias y políticas de reinicio. Compose crea por defecto una red y resolución DNS entre servicios por su nombre.
```yaml
services:
  web:
    image: nginx:alpine
    ports: ["8080:80"]
```
Ejecuta con `docker compose up -d` y detén con `docker compose down`.

## Variables y archivos .env
Puedes parametrizar con variables de entorno y archivos `.env` en la raíz del proyecto. Esto permite cambiar puertos, credenciales o tags sin tocar el YAML. Evita versionar secretos; para desarrollo, `.env` puede ser suficiente, en producción usa gestores de secretos.

## Perfiles y overrides
Los perfiles (`profiles`) activan servicios opcionales, como herramientas de observabilidad. También puedes usar archivos de override (`-f compose.override.yaml`) para ajustes de entorno sin duplicar definiciones.

## Recursos adicionales
> **Enlaces externos**: Los enlaces se abren en la misma pestaña. Usa Ctrl+Click (Windows/Linux) o Cmd+Click (Mac) para abrirlos en pestaña nueva.

- <a href="https://docs.docker.com/compose/" target="_blank">Compose Overview</a>
- <a href="https://docs.docker.com/compose/compose-file/" target="_blank">Compose file reference</a>
