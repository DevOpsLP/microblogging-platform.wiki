# Descripción del Servicio de Tweets

## 1. Introducción al Servicio de Tweets

El `tweet-service` es un microservicio encargado de gestionar todas las operaciones relacionadas con la creación, recuperación y eliminación de tweets en la plataforma de microblogging. Este servicio interactúa con el `user-service` para validar y asociar los tweets a usuarios registrados. Las operaciones incluyen:

- Creación de tweets.
- Recuperación de tweets (por ID, todos los tweets, o tweets de un usuario).
- Eliminación de tweets.

## 2. Arquitectura y Conexión a la Base de Datos

El `tweet-service` utiliza GORM como ORM para conectarse a una base de datos PostgreSQL. En el archivo `main.go` se configuran los detalles de la conexión y se inicializan las dependencias necesarias:

- Se obtiene la configuración de la base de datos desde las variables de entorno (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_PORT`).
- Se define y migra el modelo `Tweet` para la base de datos.
- Se crea un repositorio de usuario (`userRepo`) que se comunica con el `user-service` mediante peticiones HTTP.
- Se inicializa el servidor HTTP usando el framework `Gin` para manejar las rutas y solicitudes HTTP.

El siguiente es un ejemplo de la configuración del servidor en `main.go`:

```go
func main() {
    dbHost := os.Getenv("DB_HOST")
    dbUser := os.Getenv("DB_USER")
    dbPassword := os.Getenv("DB_PASSWORD")
    dbName := os.Getenv("DB_NAME")
    dbPort := os.Getenv("DB_PORT")
    userServiceURL := os.Getenv("USER_SERVICE_URL")

    tweetDBDSN := "host=" + dbHost + " user=" + dbUser + " password=" + dbPassword + " dbname=" + dbName + " port=" + dbPort + " sslmode=disable"

    tweetDB, err := gorm.Open(postgres.Open(tweetDBDSN), &gorm.Config{})
    if err != nil {
        log.Fatalf("Error al conectar a tweetdb: %v", err)
    }

    if err := tweetDB.AutoMigrate(&domain.Tweet{}); err != nil {
        log.Fatalf("Error al migrar el modelo Tweet: %v", err)
    }

    userRepo := persistence.NewHTTPUserRepository(userServiceURL)
    tweetRepo := persistence.NewTweetRepository(tweetDB, userRepo)

    router := gin.Default()
    api.SetupRoutes(router, tweetRepo)

    if err := router.Run(":8081"); err != nil {
        log.Fatalf("Error al iniciar el servidor de Tweet-Service: %v", err)
    }
}
```

## 3. Modelo de Dominio

### 3.1 Modelo `Tweet`
El modelo `Tweet` se define en el paquete `domain` y contiene la siguiente estructura:

```go
type Tweet struct {
    ID        uint      `gorm:"primaryKey"`
    UserID    uint      `gorm:"not null"`
    Content   string    `gorm:"size:280"`
    CreatedAt time.Time `gorm:"autoCreateTime"`
    UpdatedAt time.Time `gorm:"autoUpdateTime"`
}
```
- **ID**: Identificador único del tweet.
- **UserID**: Identificador del usuario que publicó el tweet.
- **Content**: Contenido del tweet (límite de 280 caracteres).
- **CreatedAt** y **UpdatedAt**: Tiempos de creación y última actualización.

## 4. Implementación de la API con Gin

### 4.1 Configuración de Rutas

El `tweet-service` define varias rutas para interactuar con los tweets. Las rutas se configuran en el archivo `routes.go` y se describen a continuación:

```go
func SetupRoutes(router *gin.Engine, tweetRepo *persistence.TweetRepository) {
    handler := NewTweetHandler(tweetRepo)

    router.POST("/tweets", handler.CreateTweet)
    router.GET("/tweets", handler.GetAllTweets)
    router.GET("/tweets/:id", handler.GetTweet)
    router.GET("/tweets/user/:username", handler.GetTweetsByUser)
    router.DELETE("/tweets/:id", handler.DeleteTweet)
}
```

A continuación se proporciona una descripción de los endpoints y cómo utilizarlos.

### 4.2 Endpoints

#### 1. Crear un Tweet
- **Ruta**: `/tweets`
- **Método**: `POST`
- **Descripción**: Crea un nuevo tweet asociado a un usuario.
- **Parámetros del Header**:
  - `Username` (string, requerido): Nombre del usuario que está creando el tweet.
- **Parámetros del Body**:
  - `content` (string, requerido): Contenido del tweet (límite de 280 caracteres).
- **Respuesta**:
  - `201 Created`: Tweet creado exitosamente con detalles del tweet.
  - `400 Bad Request`: Datos inválidos.
  - `500 Internal Server Error`: Error al crear el tweet.

#### 2. Obtener Todos los Tweets
- **Ruta**: `/tweets`
- **Método**: `GET`
- **Descripción**: Obtiene una lista de todos los tweets, incluyendo los nombres de usuario.
- **Respuesta**:
  - `200 OK`: Lista de todos los tweets con sus detalles.
  - `500 Internal Server Error`: Error al obtener los tweets.

#### 3. Obtener un Tweet por ID
- **Ruta**: `/tweets/:id`
- **Método**: `GET`
- **Descripción**: Obtiene un tweet por su identificador único.
- **Parámetros**:
  - `id` (uint, requerido): ID del tweet a recuperar.
- **Respuesta**:
  - `200 OK`: Detalles del tweet solicitado.
  - `400 Bad Request`: ID inválido.
  - `404 Not Found`: Tweet no encontrado.

#### 4. Obtener Tweets de un Usuario
- **Ruta**: `/tweets/user/:username`
- **Método**: `GET`
- **Descripción**: Obtiene todos los tweets creados por un usuario específico.
- **Parámetros**:
  - `username` (string, requerido): Nombre del usuario.
- **Respuesta**:
  - `200 OK`: Lista de tweets del usuario.
  - `400 Bad Request`: Username inválido.
  - `500 Internal Server Error`: Error al obtener los tweets.

#### 5. Eliminar un Tweet
- **Ruta**: `/tweets/:id`
- **Método**: `DELETE`
- **Descripción**: Elimina un tweet por su identificador único.
- **Parámetros**:
  - `id` (uint, requerido): ID del tweet a eliminar.
- **Respuesta**:
  - `200 OK`: Tweet eliminado exitosamente.
  - `400 Bad Request`: ID inválido.
  - `500 Internal Server Error`: Error al eliminar el tweet.

### 4.3 Ejemplos de Peticiones cURL

A continuación se proporcionan ejemplos de cómo realizar solicitudes a cada uno de los endpoints usando `cURL`:

#### 1. Crear un Tweet
```sh
curl -X POST http://localhost:8081/tweets \
  -H "Content-Type: application/json" \
  -H "Username: user1" \
  -d '{"content": "Este es mi primer tweet"}'
```

#### 2. Obtener Todos los Tweets
```sh
curl -X GET http://localhost:8081/tweets
```

#### 3. Obtener un Tweet por ID
```sh
curl -X GET http://localhost:8081/tweets/1
```

#### 4. Obtener Tweets de un Usuario
```sh
curl -X GET http://localhost:8081/tweets/user/user1
```

#### 5. Eliminar un Tweet
```sh
curl -X DELETE http://localhost:8081/tweets/1
```

## 5. Repositorio de Tweets y User-Service

### 5.1 Repositorio de Tweets

El repositorio de tweets (`TweetRepository`) se encarga de las operaciones de base de datos relacionadas con los tweets. Implementa métodos para crear, obtener y eliminar tweets. Utiliza GORM para interactuar con la base de datos.

- **CreateTweet**: Crea un nuevo tweet después de obtener el `UserID` del `user-service`.
- **GetTweetsByUsername**: Obtiene todos los tweets publicados por un usuario.
- **GetAllTweets**: Recupera todos los tweets de la base de datos, incluyendo los datos del usuario.
- **GetTweetByID**: Recupera un tweet por su ID.
- **DeleteTweetByID**: Elimina un tweet por su ID.

### 5.2 Interacción con el User-Service

Para obtener información de los usuarios, el `tweet-service` interactúa con el `user-service` mediante peticiones HTTP. Esto se realiza a través del `HTTPUserRepository`, que implementa dos métodos principales:

- **FindUserByUsername**: Busca un usuario por su nombre de usuario usando el endpoint `/user/:username` del `user-service`.
- **FindUserByID**: Busca un usuario por su ID utilizando el endpoint `/user-by-id/:id` del `user-service`.

## 6. Conclusión

El `tweet-service` proporciona la funcionalidad esencial para crear, recuperar y eliminar tweets dentro de la plataforma de microblogging, con una fuerte integración con el `user-service` para la gestión de usuarios. Utiliza GORM para interactuar con la base de datos y Gin para manejar las rutas HTTP, logrando una arquitectura modular y escalable.

