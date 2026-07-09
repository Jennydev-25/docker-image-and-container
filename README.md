# 🐳 Docker Image & Container – MySQL en Docker con DBeaver

> Ejercicio de creación de un contenedor Docker a partir de la imagen oficial de MySQL, con una base de datos `pets_db` gestionada desde DBeaver, y publicación de una imagen propia en DockerHub.

---

## 📋 Descripción

El objetivo de este proyecto es aprender el flujo completo de trabajo con Docker: obtener una imagen oficial, levantar un contenedor a partir de ella, gestionar una base de datos dentro de ese contenedor desde un cliente externo (DBeaver), y finalmente publicar una imagen propia en DockerHub.

Los requisitos principales son:

1. **Obtener la imagen** `mysql:8.0-debian` desde Docker Hub usando la terminal Bash.
2. **Levantar un contenedor** llamado `test-mysql` a partir de esa imagen.
3. **Conectar con DBeaver** al contenedor y crear la base de datos `pets_db`.
4. **Crear la tabla `pets`** con al menos dos mascotas, cada una con nombre (texto), tipo de animal (texto), raza (texto) y edad (entero).
5. **Subir la imagen** resultante a DockerHub.

---

## 👩‍💻 Autora

**[Jenny Sánchez Requejo](https://github.com/Jennydev-25)**
