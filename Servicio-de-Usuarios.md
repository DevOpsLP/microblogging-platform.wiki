# Descripción del Servicio de Usuario

## 1. Introducción al Servicio de Usuario

El `user-service` es un microservicio dedicado a gestionar todas las operaciones relacionadas con los usuarios en la plataforma de microblogging. Esto incluye:

- Registro de usuarios.
- Gestión de perfiles de usuario.
- Seguir y dejar de seguir a otros usuarios.
- Recuperación de información de usuarios y sus relaciones (seguidores y seguidos).

## 2. Gestión de la Base de Datos con GORM

### 2.1 ¿Por qué GORM?

Elegimos GORM como el ORM (Object-Relational Mapping) para interactuar con PostgreSQL debido a:

- **Simplicidad y Facilidad de Uso**: GORM ofrece una API intuitiva que simplifica las operaciones CRUD y reduce el código repetitivo.
- **Soporte para Relaciones**: Maneja las relaciones entre tablas sin esfuerzo, lo cual es esencial para modelar seguidores y seguidos.
- **Integración con Go**: GORM está escrito en Go y es ampliamente adoptado en la comunidad de Go, lo que hace que los recursos y el soporte sean fácilmente accesibles.

### 2.2 Configuración de la Conexión a la Base de Datos

La función `NewDB()` se utiliza para establecer una conexión con la base de datos:

```go
func NewDB() *gorm.DB {
    // Cargar configuraciones desde las variables de entorno
    dbHost := os.Getenv("DB_HOST")
    dbUser := os.Getenv("DB_USER")
    dbPassword := os.Getenv("DB_PASSWORD")
    dbName := os.Getenv("DB_NAME")
    dbPort := os.Getenv("DB_PORT")

    // Construir DSN
    dsn := fmt.Sprintf("host=%s user=%s password=%s dbname=%s port=%s sslmode=disable", dbHost, dbUser, dbPassword, dbName, dbPort)
    db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
    if err != nil {
        log.Fatalf("No se pudo conectar a la base de datos: %v", err)
    }

    // Migrar automáticamente el modelo User
    if err := db.AutoMigrate(&domain.User{}); err != nil {
        log.Fatalf("Error al migrar el modelo User: %v", err)
    }

    // Sembrar datos iniciales
    seedUsers(db)

    return db
}
```

### 2.3 Sembrado de Datos Iniciales

Para facilitar el desarrollo y las pruebas, inicializamos la base de datos con algunos usuarios de ejemplo:

```go
func seedUsers(db *gorm.DB) {
    var count int64
    db.Model(&domain.User{}).Count(&count)
    if count == 0 {
        users := []domain.User{
            {Username: "user1", Email: "user1@example.com"},
            {Username: "user2", Email: "user2@example.com"},
            {Username: "user3", Email: "user3@example.com"},
            {Username: "user4", Email: "user4@example.com"},
        }
        db.Create(&users)
    }
}
```

## 3. Implementación del Repositorio con GORM

### 3.1 Definición de UserRepository

Utilizamos el patrón Repository para abstraer las operaciones de base de datos, facilitando las pruebas y el mantenimiento:

```go
type UserRepository struct {
    db *gorm.DB
}

func NewUserRepository(db *gorm.DB) *UserRepository {
    return &UserRepository{db: db}
}
```

### 3.2 Métodos del Repositorio

#### Encontrar Usuario por Nombre de Usuario

```go
func (repo *UserRepository) FindUserByUsername(username string) (*domain.User, error) {
    var user domain.User
    if err := repo.db.Where("username = ?", username).First(&user).Error; err != nil {
        return nil, err
    }
    return &user, nil
}
```

#### Registrar Usuario

```go
func (repo *UserRepository) RegisterUser(username, email string) (*domain.User, error) {
    user := domain.User{
        Username: username,
        Email:    email,
    }
    if err := repo.db.Create(&user).Error; err != nil {
        return nil, err
    }
    return &user, nil
}
```

#### Seguir y Dejar de Seguir Usuarios

```go
func (repo *UserRepository) FollowUser(userID, followID uint) error {
    var user, followUser domain.User
    if err := repo.db.First(&user, userID).Error; err != nil {
        return err
    }
    if err := repo.db.First(&followUser, followID).Error; err != nil {
        return err
    }
    return repo.db.Model(&user).Association("Following").Append(&followUser)
}

func (repo *UserRepository) UnfollowUser(userID, unfollowID uint) error {
    var user, unfollowUser domain.User
    if err := repo.db.First(&user, userID).Error; err != nil {
        return err
    }
    if err := repo.db.First(&unfollowUser, unfollowID).Error; err != nil {
        return err
    }
    return repo.db.Model(&user).Association("Following").Delete(&unfollowUser)
}
```

## 4. Implementación de la API con Gin

### 4.1 Configuración de Rutas

Usamos Gin como el framework web para manejar las rutas y solicitudes HTTP:

```go
func SetupRoutes(router *gin.Engine, userRepo persistence.UserRepository) {
    handler := NewUserHandler(userRepo)

    router.POST("/follow", handler.FollowUser)
    router.POST("/unfollow", handler.UnfollowUser)
    router.POST("/register", handler.RegisterUser)
    router.GET("/followers", handler.GetFollowers)
    router.GET("/following", handler.GetFollowing)
    router.GET("/users", handler.GetAllUsers)
    router.GET("/user/:username", handler.GetUserByUsername)
    router.GET("/user-by-id/:id", handler.GetUserByID)
}
```

A continuación se proporciona una guía completa de los métodos disponibles en el `user-service`, sus rutas y cómo utilizarlos:

### 4.2 Endpoints

#### 1. Registrar Usuario

- **Ruta**: `/register`
- **Método**: `POST`
- **Descripción**: Registra un nuevo usuario en la plataforma.
- **Parámetros del Body**:
  - `username` (string, requerido): Nombre del usuario.
  - `email` (string, requerido): Email del usuario.
- **Respuesta**:
  - `200 OK`: Usuario registrado exitosamente, retorna `user_id`, `username` y `email`.
  - `409 Conflict`: Usuario ya registrado.
  - `400 Bad Request`: Datos inválidos.

#### 2. Obtener Usuario por ID

- **Ruta**: `/user-by-id/:id`
- **Método**: `GET`
- **Descripción**: Obtiene un usuario por su ID.
- **Parámetros**:
  - `id` (uint, requerido): ID del usuario.
- **Respuesta**:
  - `200 OK`: Información del usuario (`user_id`, `username`).
  - `404 Not Found`: Usuario no encontrado.
  - `400 Bad Request`: ID inválido.

#### 3. Obtener Usuario por Nombre de Usuario

- **Ruta**: `/user/:username`
- **Método**: `GET`
- **Descripción**: Obtiene un usuario por su nombre de usuario.
- **Parámetros**:
  - `username` (string, requerido): Nombre del usuario.
- **Respuesta**:
  - `200 OK`: Información del usuario (`user_id`, `username`).
  - `404 Not Found`: Usuario no encontrado.

#### 4. Obtener Todos los Usuarios

- **Ruta**: `/users`
- **Método**: `GET`
- **Descripción**: Obtiene la lista de todos los usuarios registrados.
- **Respuesta**:
  - `200 OK`: Lista de usuarios con `user_id` y `username`.
  - `500 Internal Server Error`: Error al obtener los usuarios.

#### 5. Seguir a un Usuario

- **Ruta**: `/follow`
- **Método**: `POST`
- **Descripción**: Permite a un usuario seguir a otro.
- **Parámetros del Header**:
  - `Username` (string, requerido): Nombre del usuario que realiza la solicitud.
- **Parámetros del Body**:
  - `follow_username` (string, requerido): Nombre del usuario a seguir.
- **Respuesta**:
  - `200 OK`: Usuario seguido exitosamente.
  - `404 Not Found`: Usuario a seguir no encontrado.
  - `400 Bad Request`: Username inválido.

#### 6. Dejar de Seguir a un Usuario

- **Ruta**: `/unfollow`
- **Método**: `POST`
- **Descripción**: Permite a un usuario dejar de seguir a otro.
- **Parámetros del Header**:
  - `Username` (string, requerido): Nombre del usuario que realiza la solicitud.
- **Parámetros del Body**:
  - `unfollow_username` (string, requerido): Nombre del usuario a dejar de seguir.
- **Respuesta**:
  - `200 OK`: Usuario dejado de seguir exitosamente.
  - `404 Not Found`: Usuario a dejar de seguir no encontrado.
  - `400 Bad Request`: Username inválido.

#### 7. Obtener Seguidores

- **Ruta**: `/followers`
- **Método**: `GET`
- **Descripción**: Obtiene la lista de seguidores del usuario.
- **Parámetros del Header**:
  - `Username` (string, requerido): Nombre del usuario para obtener seguidores.
- **Respuesta**:
  - `200 OK`: Lista de seguidores (`username`).
  - `500 Internal Server Error`: Error al obtener los seguidores.
  - `400 Bad Request`: Username inválido.

#### 8. Obtener Usuarios Seguidos

- **Ruta**: `/following`
- **Método**: `GET`
- **Descripción**: Obtiene la lista de usuarios seguidos.
- **Parámetros del Header**:
  - `Username` (string, requerido): Nombre del usuario para obtener usuarios seguidos.
- **Respuesta**:
  - `200 OK`: Lista de usuarios seguidos (`username`).
  - `500 Internal Server Error`: Error al obtener los usuarios seguidos.
  - `400 Bad Request`: Username inválido.

### 4.3 Ejemplos de Peticiones cURL

A continuación, se proporcionan ejemplos de cómo realizar solicitudes a cada uno de los endpoints utilizando `cURL`:

#### 1. Registrar Usuario
```sh
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{"username": "nuevo_usuario", "email": "nuevo_usuario@example.com"}'
```

#### 2. Obtener Usuario por ID
```sh
curl -X GET http://localhost:8080/user-by-id/1
```

#### 3. Obtener Usuario por Nombre de Usuario
```sh
curl -X GET http://localhost:8080/user/nuevo_usuario
```

#### 4. Obtener Todos los Usuarios
```sh
curl -X GET http://localhost:8080/users
```

#### 5. Seguir a un Usuario
```sh
curl -X POST http://localhost:8080/follow \
  -H "Content-Type: application/json" \
  -H "Username: nuevo_usuario" \
  -d '{"follow_username": "user1"}'
```

#### 6. Dejar de Seguir a un Usuario
```sh
curl -X POST http://localhost:8080/unfollow \
  -H "Content-Type: application/json" \
  -H "Username: nuevo_usuario" \
  -d '{"unfollow_username": "user1"}'
```

#### 7. Obtener Seguidores
```sh
curl -X GET http://localhost:8080/followers \
  -H "Username: nuevo_usuario"
```

#### 8. Obtener Usuarios Seguidos
```sh
curl -X GET http://localhost:8080/following \
  -H "Username: nuevo_usuario"
```

## 5. Uso de `testing` y `Testify`

Utilizamos el paquete `testing` estándar de Go junto con `Testify` para hacer las pruebas más legibles y proporcionar mejores aserciones.

### 5.2 Configuración de la Base de Datos de Pruebas

La configuración de la base de datos de pruebas es la siguiente:

```go
func setupTestDB() {
    dsn := "host=localhost user=devuser password=devpassword dbname=userdb port=5432 sslmode=disable"
    var err error
    db, err = gorm.Open(postgres.Open(dsn), &gorm.Config{})
    if err != nil {
        panic("No se pudo conectar a la base de datos de pruebas")
    }
    db.AutoMigrate(&domain.User{})
    userRepo = persistence.NewUserRepository(db)
}
```

### 5.3 Prueba del Flujo de Seguir y Dejar de Seguir

```go
func TestUserFollowUnfollowFlow(t *testing.T) {
    setupTestDB()
    user1, _ := generateRandomUser()
    user2, _ := generateRandomUser()
    defer cleanDatabase(user1.ID, user2.ID)

    router := setupTestRouter()

    t.Run("Usuario1 sigue a Usuario2", func(t *testing.T) {
        followRequest := fmt.Sprintf(`{"follow_username": "%s"}`, user2.Username)
        req, _ := http.NewRequest("POST", "/follow", strings.NewReader(followRequest))
        req.Header.Set("Username", user1.Username)
        req.Header.Set("Content-Type", "application/json")
        w := httptest.NewRecorder()
        router.ServeHTTP(w, req)
        assert.Equal(t, http.StatusOK, w.Code)
    })
}
```

## 6. Esquema de la Base de Datos

### 6.1 Modelo de Usuario

El modelo `User` y sus campos:

```go
type User struct {
    ID        uint    `gorm:"primaryKey"`
    Username  string  `gorm:"uniqueIndex;not null"`
    Email     string  `gorm:"uniqueIndex;not null"`
    Following []*User `gorm:"many2many:user_followers;joinForeignKey:UserID;joinReferences:FollowerID"`
    Followers []*User `gorm:"many2many:user_followers;joinForeignKey:FollowerID;joinReferences:UserID"`
    CreatedAt time.Time
    UpdatedAt time.Time
}
```

### 6.2 Relaciones de Seguimiento

- **Tabla Intermedia**: `user_followers`
- **Campos de Unión**:
  - `UserID`: ID del usuario que sigue a otro usuario.
  - `FollowerID`: ID del usuario que es seguido.

## 7. Conclusión

El `user-service` está diseñado para ser robusto y escalable, empleando herramientas y mejores prácticas modernas para el desarrollo en **Go**. Al combinar **GORM** para la gestión de la base de datos, Gin para la creación de la **API** y `Testify` con el paquete `testing` para las pruebas, aseguramos:

- Desarrollo rápido de funcionalidades con menos código repetitivo.
- Código limpio y organizado que es fácil de mantener y colaborar.
- Alta calidad del servicio mediante pruebas exhaustivas.

Este servicio es fundamental para la plataforma, ya que gestiona toda la información de los usuarios y sus interacciones sociales dentro de la aplicación.

