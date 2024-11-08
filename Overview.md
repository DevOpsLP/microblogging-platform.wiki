# Proyecto de Microblogging - Documentación High-Level

## Índice

1. [Descripción del Proyecto y Arquitectura](#1-descripción-del-proyecto-y-arquitectura)
2. [Base de Datos](#2-base-de-datos)
3. [Configuración y Despliegue con Docker](#3-configuración-y-despliegue-con-docker)
   - [Configuración de Docker](#31-configuración-de-docker)
   - [Archivo docker-compose.yml](#32-archivo-docker-composeyml)
   - [Cómo Levantar los Servicios](#33-cómo-levantar-los-servicios)
4. [Clonación del Repositorio](#4-clonación-del-repositorio)
5. [Estructura de Directorios](#5-estructura-de-directorios)
6. [Detalles Adicionales](#6-detalles-adicionales)
   - [Configuración de los Dockerfile](#61-configuración-de-los-dockerfile)
   - [Variables de Entorno y Configuración](#62-variables-de-entorno-y-configuración)
   - [Manejo de Dependencias entre Servicios](#63-manejo-de-dependencias-entre-servicios)
   - [Inicialización de la Base de Datos](#64-inicialización-de-la-base-de-datos)
7. [Consideraciones Finales](#7-consideraciones-finales)

## 1. Descripción del Proyecto y Arquitectura

Este proyecto es un servicio de microblogging basado en una **arquitectura de** **microservicios**. La aplicación está diseñada para ser modular y escalable, permitiendo que cada componente funcione de manera independiente y se comunique con los demás para ofrecer una funcionalidad completa.

### Servicios Principales:

- **User Service**: Registro de usuarios, seguimiento (follow/unfollow) y otras interacciones relacionadas con la gestión de usuarios.
  > *La autenticación no fue agregada por simplicidad del proyecto*
- **Tweet Service**: Responsable de la creación, almacenamiento y recuperación de tweets. Gestiona todas las operaciones relacionadas con el contenido que los usuarios publican.
- **Timeline Service**: Agrega y muestra los tweets en orden cronológico, proporcionando una línea de tiempo de las actividades de los usuarios y las cuentas que siguen.
  > *Deben enviarse tweets utilizando los endpoints correspondientes para poder visualizarlos*

### Por qué escogimos "Microservicios" para este tipo de aplicación:

- **Escalabilidad Independiente**: Cada servicio puede escalarse según sus necesidades sin afectar a los demás.
- **Desarrollo y Despliegue Aislado**: Los equipos pueden trabajar en diferentes servicios de forma paralela y desplegar actualizaciones sin interrumpir el funcionamiento general.
- **Resiliencia**: Un fallo en un servicio no compromete toda la aplicación, aumentando la disponibilidad.
- **Flexibilidad Tecnológica**: Posibilidad de utilizar diferentes tecnologías o lenguajes en distintos servicios si es necesario.

## 2. Base de Datos

### Elección de PostgreSQL

Optamos por PostgreSQL como sistema de gestión de bases de datos por las siguientes razones:

- **Transaccionalidad ACID (atomicidad, consistencia, aislamiento y durabilidad)**: Garantiza la consistencia y durabilidad de las transacciones.
- **Soporte para Relaciones Complejas**: Maneja eficientemente relaciones y consultas complejas, lo cual es fundamental en este caso debido a la necesidad de manejar relaciones many-to-many entre entidades como usuarios y seguidores. A diferencia de **DynamoDB**, que no está optimizado para manejar relaciones complejas de tipo **many-to-many** de manera eficiente, **PostgreSQL** ofrece soporte nativo para estas relaciones mediante el uso de claves foráneas y uniones, lo cual simplifica considerablemente las consultas y garantiza un rendimiento adecuado.
- **Costo-Beneficio**: Se puede utilizar AWS RDS bajo consumo y, de necesitar mayor disponibilidad, migrar a Aurora.

### Estructura de las Bases de Datos

- **userdb**: Almacena información de usuarios, incluyendo credenciales, perfiles y relaciones de seguimiento.
- **tweetdb**: Almacena los tweets y metadatos asociados.

## 3. Configuración y Despliegue con Docker

### 3.1 Configuración de Docker

Para simplificar el despliegue y asegurar consistencia entre entornos, utilizamos Docker para contenerizar los servicios y la base de datos. Cada microservicio tiene su propio Dockerfile, permitiendo construir imágenes independientes y optimizadas.

### 3.2 Archivo docker-compose.yml

El archivo `docker-compose.yml` orquesta el despliegue de todos los servicios y la base de datos. Define cómo se construyen y configuran los contenedores, incluyendo variables de entorno, puertos y dependencias.

#### Ejemplo Simplificado del docker-compose.yml

```yaml
version: "3.8"

services:
  postgres-db:
    image: postgres:13
    environment:
      POSTGRES_USER: devuser
      POSTGRES_PASSWORD: devpassword
    ports:
      - "5432:5432"
    volumes:
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - app-network

  user-service:
    build:
      context: ./user-service
    depends_on:
      - postgres-db
    environment:
      DATABASE_URL: postgres://devuser:devpassword@postgres-db:5432/userdb
    ports:
      - "8080:8080"
    networks:
      - app-network

  tweet-service:
    build:
      context: ./tweet-service
    depends_on:
      - postgres-db
      - user-service
    environment:
      DATABASE_URL: postgres://devuser:devpassword@postgres-db:5432/tweetdb
      USER_SERVICE_URL: http://user-service:8080
    ports:
      - "8081:8081"
    networks:
      - app-network

  timeline-service:
    build:
      context: ./timeline-service
    depends_on:
      - tweet-service
    environment:
      TWEET_SERVICE_URL: http://tweet-service:8081
    ports:
      - "8082:8082"
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

### 3.3 Cómo Levantar los Servicios

**Requisitos Previos**:

- Docker Desktop instalado. Docker Compose viene incluido.

**Pasos**:

1. **Clonar el Repositorio**:

   ```bash
   git clone https://github.com/DevOpslp/microblogging-platform.git
   ```

2. **Navegar al Directorio del Proyecto**:

   ```bash
   cd microblogging-platform
   ```

3. **Construir e Iniciar los Servicios**:

   ```bash
   docker compose up --build
   ```

   Acceda a los servicios:

   - **User Service**: [http://localhost:8080](http://localhost:8080)
   - **Tweet Service**: [http://localhost:8081](http://localhost:8081)
   - **Timeline Service**: [http://localhost:8082](http://localhost:8082)

**Detener los Servicios**:

```bash
docker compose down
```

## 4. Clonación del Repositorio

Para obtener el código fuente del proyecto, ejecute:

```bash
git clone https://github.com/DevOpslp/microblogging-platform.git
```

## 5. Estructura de Directorios

El proyecto está organizado de la siguiente manera:

```plaintext
microblogging-platform/
├── docker-compose.yml
├── init.sql
├── timeline-service/
│   ├── Dockerfile
│   ├── cmd/
│   │   └── main.go
│   ├── go.mod
│   ├── go.sum
│   └── internal/
│       ├── domain/
│       │   └── tweet.go
│       └── infrastructure/
│           ├── api/
│           │   ├── routes.go
│           │   └── timeline_handler.go
│           └── persistence/
├── tweet-service/
│   ├── Dockerfile
│   ├── README.md
│   ├── cmd/
│   │   └── main.go
│   ├── go.mod
│   ├── go.sum
│   └── internal/
│       ├── domain/
│       │   └── tweet.go
│       └── infrastructure/
│           ├── api/
│           │   ├── routes.go
│           │   ├── tweet_handler.go
│           │   └── tweet_handler_test.go
│           └── persistence/
│               ├── db.go
│               ├── db_test.go
│               ├── http_user_repository.go
│               └── tweet_repository.go
└── user-service/
    ├── Dockerfile
    ├── cmd/
    │   └── main.go
    ├── go.mod
    ├── go.sum
    └── internal/
        ├── domain/
        │   └── user.go
        └── infrastructure/
            ├── api/
            │   ├── routes.go
            │   ├── user_handler.go
            │   └── user_handler_test.go
            ├── messaging/
            └── persistence/
                ├── db.go
                ├── db_test.go
                └── user_repository.go
```

## 6. Detalles Adicionales

### 6.1 Configuración de los Dockerfile

Cada servicio tiene su propio Dockerfile para construir la imagen de Docker correspondiente.

#### Ejemplo Simplificado de un Dockerfile

```Dockerfile
# Base de Go para compilar la aplicación
FROM golang:1.23 as builder

WORKDIR /app

# Instala dependencias
COPY go.mod go.sum ./
RUN go mod download

COPY . .

# Compila la aplicación en un ejecutable binario
RUN go build -o timeline-service cmd/main.go

# Etapa final con ubuntu:latest
FROM ubuntu:latest

WORKDIR /

COPY --from=builder /app/timeline-service /timeline-service

# Expone el puerto que usa timeline-service
EXPOSE 8082

CMD ["/timeline-service"]
```

### 6.2 Variables de Entorno y Configuración

Las variables de entorno son esenciales para configurar los servicios sin modificar el código fuente.

- **Conexión a la Base de Datos**:

  - `DATABASE_URL`
  - `DB_HOST`
  - `DB_PORT`
  - `DB_USER`
  - `DB_PASSWORD`
  - `DB_NAME`

- **Comunicación entre Servicios**:

  - `USER_SERVICE_URL`
  - `TWEET_SERVICE_URL`

Estas variables se definen en el `docker-compose.yml` y son consumidas por los servicios al iniciar.

### 6.3 Manejo de Dependencias entre Servicios

Se utiliza la directiva `depends_on` en el `docker-compose.yml` para gestionar el orden de inicio:

- **user-service** depende de **postgres-db**.
- **tweet-service** depende de **postgres-db** y **user-service**.
- **timeline-service** depende de **tweet-service**.

Esto asegura que los servicios no intenten conectarse a otros que aún no están listos.

### 6.4 Inicialización de la Base de Datos

El archivo `init.sql` contiene comandos SQL que se ejecutan al iniciar el contenedor de PostgreSQL:

```sql
CREATE DATABASE userdb;
CREATE DATABASE tweetdb;
```

Este script crea las bases de datos necesarias para los servicios. Se monta en el contenedor mediante la directiva `volumes` en el `docker-compose.yml`.

## 7. Consideraciones Finales

Este proyecto está diseñado para ser escalable y fácil de mantener. La arquitectura de microservicios y el uso de Docker facilitan el desarrollo colaborativo y el despliegue en diferentes entornos. Todos lo relacionado con el challenge fue alcanzado, para visualizar los endpoints de como utilizar la aplicación, debe revisar el wiki de este repositorio
