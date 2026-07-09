# 🐳 Docker Image & Container – MySQL en Docker con DBeaver

> Ejercicio de creación de un contenedor Docker a partir de la imagen oficial de MySQL, con una base de datos `pets_db` gestionada desde DBeaver, y publicación de una imagen propia en DockerHub.

---

## 📑 Índice

- [Descripción](#-descripción)
- [Pasos realizados](#-pasos-realizados)
- [Scripts SQL](#-scripts-sql)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Capturas](#-capturas)
- [Cómo reproducir el proyecto](#-cómo-reproducir-el-proyecto)
- [Tecnologías](#️-tecnologías)
- [Recursos](#-recursos)
- [Autora](#-autora)

---

## 📸 Vista previa

|       Docker – Images        |       Docker – Containers        |    Base de datos en DBeaver     |
| :--------------------------: | :------------------------------: | :-----------------------------: |
| ![](images/docker-image.png) | ![](images/docker-container.png) | ![](images/dbeaver-pets-db.png) |

| Consulta SQL – Listado de mascotas |  Imagen publicada en DockerHub  |
| :--------------------------------: | :-----------------------------: |
| ![](images/select-pets-result.png) | ![](images/dockerhub-image.png) |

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

## 📁 Estructura del repositorio

```text
docker-image-and-container/
├── sql/
│   ├── Script_1_create_pets_db.sql
│   ├── Script_2_create_table.sql
│   ├── Script_3_insert_data.sql
│   └── Script_4_select_pets.sql
├── images/
│   ├── docker-image.png
│   ├── docker-container.png
│   ├── dbeaver-pets-db.png
│   ├── select-pets-result.png
│   └── dockerhub-image.png
├── README.md
└── .gitignore
```

---

## 📸 Capturas

### Docker Desktop – Images

Imagen base `mysql:8.0-debian` obtenida con `docker pull`, visible en la sección **Images** de Docker Desktop.

![Sección Images de Docker Desktop](images/docker-image.png)

### Docker Desktop – Containers

Contenedor `test-mysql` en ejecución, basado en `mysql:8.0-debian`, con el puerto `3306` mapeado.

![Sección Containers de Docker Desktop](images/docker-container.png)

### Base de datos en DBeaver

Conexión desde DBeaver al contenedor (`localhost:3306`), con la base de datos `pets_db` y la tabla `pets` ya creadas, mostrando su estructura de columnas (`id`, `name`, `animal_type`, `breed`, `age`).

![Base de datos pets_db en DBeaver](images/dbeaver-pets-db.png)

### Consulta SQL – Listado de mascotas

Resultado de ejecutar `SELECT * FROM pets_db.pets p;` — las 4 mascotas insertadas aparecen con todos sus datos.

![Consulta SQL y resultado en DBeaver](images/select-pets-result.png)

### Imagen publicada en DockerHub

Imagen `jennydev25/pets-db-image` publicada en DockerHub.

![Imagen en DockerHub](images/dockerhub-image.png)

🔗 **[Ver repositorio en DockerHub](https://hub.docker.com/r/jennydev25/pets-db-image)**

---

## 🚀 Cómo reproducir el proyecto

### Requisitos previos

- **[Docker Desktop](https://www.docker.com/products/docker-desktop/)** instalado y en ejecución.
- **[DBeaver](https://dbeaver.io/download/)** instalado (el driver de MySQL se descarga la primera vez que creas la conexión).
- **[Git](https://git-scm.com/downloads)** para clonar el repositorio.

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/Jennydev-25/docker-image-and-container.git
cd docker-image-and-container
```

2. **Descargar la imagen y arrancar el contenedor** desde Bash:

   ```bash
   docker pull mysql:8.0-debian
   docker run --name test-mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=<tu_password> -d mysql:8.0-debian
   ```

3. **Conectar DBeaver al contenedor:** `Database` → `New Database Connection` → **MySQL** → host `localhost`, puerto `3306`, usuario `root`, contraseña la que definiste en el paso 2.

4. **Ejecutar los scripts en orden**, abriéndolos en el editor SQL de DBeaver:

   | Orden | Script                        | Qué hace                             |
   | :---: | ----------------------------- | ------------------------------------ |
   |   1   | `Script_1_create_pets_db.sql` | Crea la base de datos `pets_db`      |
   |   2   | `Script_2_create_table.sql`   | Crea la tabla `pets`                 |
   |   3   | `Script_3_insert_data.sql`    | Inserta las 4 mascotas               |
   |   4   | `Script_4_select_pets.sql`    | Lista todas las mascotas registradas |

---

## 🛠️ Tecnologías

- **[Docker](https://www.docker.com/)** / **[Docker Desktop](https://www.docker.com/products/docker-desktop/)** — Creación y gestión del contenedor MySQL.
- **[MySQL 8.0](https://hub.docker.com/_/mysql)** — Motor de base de datos, ejecutado dentro del contenedor (imagen `mysql:8.0-debian`).
- **[DBeaver](https://dbeaver.io/)** — Cliente de base de datos usado para crear `pets_db`, la tabla `pets` y ejecutar las consultas.
- **[DockerHub](https://hub.docker.com/)** — Registro donde se publicó la imagen personalizada `jennydev25/pets-db-image`.
- **[Visual Studio Code](https://code.visualstudio.com/)** — Editor usado para redactar la documentación y gestionar el proyecto.
- **[Markdown](https://www.markdownguide.org/)** — Lenguaje de marcado para el README.
- **[Git](https://git-scm.com/)** / **[GitHub](https://github.com/)** — Control de versiones y alojamiento del proyecto.

---

## 📚 Recursos

- **[MySQL Docker Official Image](https://hub.docker.com/_/mysql)** — Documentación oficial de la imagen usada.
- **[Docker Docs — Guides](https://docs.docker.com/guides/)** — Guías oficiales de Docker.
- **[DBeaver](https://dbeaver.io/)** — Cliente de base de datos multiplataforma.
- **[MySQL Workbench](https://dev.mysql.com/downloads/workbench/)** — Alternativa oficial de MySQL al cliente de base de datos.

---

## 👩‍💻 Autora

**[Jenny Sánchez Requejo](https://github.com/Jennydev-25)**
