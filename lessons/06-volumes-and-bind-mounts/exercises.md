# Lección 6 — Ejercicios

## Ejercicio 1: Persistencia de base de datos

1. Crea un volumen llamado `pgdata`.
2. Arranca `postgres:16` mapeando `-v pgdata:/var/lib/postgresql/data` y define `POSTGRES_PASSWORD`.
3. Recrea el contenedor y verifica que los datos persisten.

## Ejercicio 2: Contenido estático con bind mount

1. Sirve una carpeta `public/` con nginx en `http://localhost:8082` en solo lectura.
