# Práctica Docker — Programación de Base de Datos

**Estudiante:** Eduardo Leopoldo Hernández López
**Puerto asignado:** 8021

Aplicación web en Node.js (Express) que administra productos almacenados en MongoDB Atlas.
La aplicación se ejecuta dentro de un contenedor Docker; MongoDB Atlas no está dentro del contenedor.

## Ejecutar

1. Crear un archivo `.env` (no se sube al repositorio):

   ```
   MONGODB_URI="mongodb+srv://..."
   DB_NAME=inv
   PORT=3000
   HOST_PORT=8021
   ```

2. Construir y levantar el contenedor:

   ```
   docker compose up --build -d
   ```

3. Abrir `http://<IP-del-servidor>:8021` (en local, `http://localhost:8021`).
