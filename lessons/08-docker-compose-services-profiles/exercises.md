# Lección 8 — Ejercicios

## Ejercicio 1: Tu primer Compose

1. Crea `compose.yaml` con un servicio `web` (nginx) y expón `8080:80`.
2. Arráncalo y verifica con `docker compose ps` y el navegador.

## Ejercicio 2: Parametrización con .env

1. Usa `${WEB_PORT}` para el puerto y define `WEB_PORT=8083` en `.env`.

## Ejercicio 3: Perfil opcional

1. Añade un servicio `adminer` bajo un perfil `tools` y levántalo solo al activar el perfil.
