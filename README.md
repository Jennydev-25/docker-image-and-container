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

---

## 📋 Pasos realizados

1. **Descarga de la imagen oficial de MySQL:**

   ```bash
   docker pull mysql:8.0-debian
   ```

2. **Arranque del contenedor,** mapeando el puerto `3306` y con la contraseña de root definida como variable de entorno:

   ```bash
   docker run --name test-mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=**** -d mysql:8.0-debian
   ```

3. **Conexión con DBeaver** (`localhost:3306`) y creación de la base de datos `pets_db` y la tabla `pets` (scripts en [`sql/`](sql/)).

4. **Inserción de 4 mascotas de prueba** en la tabla `pets`.

5. **Publicación de la imagen en DockerHub:**

   ```bash
   docker commit test-mysql jennydev25/pets-db-image
   docker login
   docker push jennydev25/pets-db-image
   ```

---

## 🧱 Scripts SQL

Toda la base de datos se construyó mediante **scripts SQL numerados**, cada uno con una única responsabilidad: un script por tarea, ejecutados en orden del `01` al `04`. Todos están disponibles en la carpeta [`sql/`](sql/) para poder reproducir el proyecto de principio a fin.

**Script_1_create_pets_db.sql** — Creación de la base de datos:

```sql
CREATE DATABASE pets_db;
```

**Script_2_create_table.sql** — Creación de la tabla `pets`:

```sql
CREATE TABLE pets_db.pets (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    name        VARCHAR(50) NOT NULL,
    animal_type VARCHAR(50) NOT NULL,
    breed       VARCHAR(50) NOT NULL,
    age         INT         NOT NULL
);
```

**Script_3_insert_data.sql** — Inserción de las 4 mascotas:

```sql
INSERT INTO pets_db.pets (name, animal_type, breed, age) VALUES
    ('Max',   'Perro', 'Chihuahua', 2),
    ('Luna',  'Gato',  'Siames',    3),
    ('Rocky', 'Perro', 'Labrador',  5),
    ('Milo',  'Gato',  'Persa',     1);
```

**Script_4_select_pets.sql** — Consulta para listar todas las mascotas:

```sql
SELECT * FROM pets_db.pets p;
```

---

docker-image-and-container/
├── sql/
│ ├── Script_1_create_pets_db.sql
│ ├── Script_2_create_table.sql
│ ├── Script_3_insert_data.sql
│ └── Script_4_select_pets.sql
├── images/
│ ├── docker-image.png
│ ├── docker-container.png
│ ├── dbeaver-pets-db.png
│ ├── select-pets-result.png
│ └── dockerhub-image.png
├── README.md
└── .gitignore

---

## 👩‍💻 Autora

**[Jenny Sánchez Requejo](https://github.com/Jennydev-25)**
