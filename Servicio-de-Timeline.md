# Descripción del Servicio de Timeline

## 1. Introducción al Servicio de Timeline

El `timeline-service` es un microservicio diseñado exclusivamente para obtener y mostrar todos los tweets disponibles en la plataforma de microblogging. Este servicio interactúa directamente con el `tweet-service` para recuperar los tweets y mostrarlos como un "timeline" o línea de tiempo que los usuarios pueden consultar.

El `timeline-service` expone una única ruta `/timeline` para acceder a todos los tweets, consolidando de manera sencilla toda la actividad reciente de la plataforma.

## 2. Arquitectura del Servicio

El `timeline-service` está desarrollado utilizando `Gin` como framework web para manejar las solicitudes HTTP. Este servicio se conecta con el `tweet-service` para obtener los tweets almacenados, utilizando una configuración que permite flexibilidad en el entorno, como se explica a continuación:

- **TweetServiceURL**: La URL del `tweet-service` se toma de las variables de entorno (variable `TWEET_SERVICE_URL`). Si esta no se especifica, se utiliza `http://localhost:8081/tweets` como valor predeterminado, adecuado para desarrollo local.

El `timeline-service` se ejecuta en el puerto `8082` y proporciona la funcionalidad de obtener todos los tweets mediante una única ruta: `/timeline`.

### 2.1 Configuración del Servidor

En el archivo `main.go` se configura el servidor HTTP utilizando Gin:

```go
func main() {
    router := gin.Default()

    // Crear instancia de TimelineHandler
    timelineHandler := api.NewTimelineHandler()

    // Configurar rutas con la instancia de handler
    api.SetupRoutes(router, timelineHandler)

    // Iniciar el servidor en el puerto 8082
    log.Fatal(router.Run(":8082"))
}
```

En este archivo, se crea una instancia de `TimelineHandler`, que es responsable de gestionar las solicitudes HTTP relacionadas con la obtención de tweets.

## 3. Manejo de Rutas

> ***Es importante destacar que deben enviarse Tweets antes de visitar ************************\`\`************************ para no recibir un array vacío***

El `timeline-service` expone la ruta `/timeline` para recuperar todos los tweets disponibles:

- **Ruta**: `/timeline`
- **Método**: `GET`
- **Descripción**: Devuelve un JSON con todos los tweets en formato de línea de tiempo.
- **Respuesta**:
  ```
  {
      "timeline": [
          {
              "id": 1,
              "username": "user1",
              "content": "Este es mi primer tweet",
              "created_at": "2024-11-08T04:08:22Z",
              "updated_at": "2024-11-08T04:08:22Z"
          }
      ]
  }
  ```
  - `200 OK`: Devuelve un JSON con los tweets.
  - `500 Internal Server Error`: Error al conectarse al `tweet-service` o al procesar los datos recibidos.

### 3.1 Ejemplo de Petición cURL

Para obtener el timeline, simplemente se debe realizar una solicitud `GET` al endpoint correspondiente:

```sh
curl -X GET http://localhost:8082/timeline
```

Este endpoint no requiere parámetros adicionales y devuelve todos los tweets en la plataforma.

## 4. Implementación de `TimelineHandler`

El `TimelineHandler` maneja las solicitudes para obtener los tweets desde el `tweet-service`. Se define de la siguiente manera:

- **tweetServiceURL**: Define la URL del `tweet-service` desde donde se obtendrán los tweets.

En el método `GetTimeline`, se realiza una solicitud GET al `tweet-service` y luego se procesan los tweets devueltos para presentarlos de forma legible en el timeline.

```go
func (h *TimelineHandler) GetTimeline(c *gin.Context) {
    resp, err := http.Get(h.tweetServiceURL)
    if err != nil || resp.StatusCode != http.StatusOK {
        c.JSON(http.StatusInternalServerError, gin.H{"error": "Error al obtener el timeline"})
        return
    }
    defer resp.Body.Close()

    var tweets []domain.Tweet
    if err := json.NewDecoder(resp.Body).Decode(&tweets); err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": "Error al decodificar tweets"})
        return
    }

    // Usamos MarshalIndent para embellecer el JSON
    prettyJSON, err := json.MarshalIndent(gin.H{"timeline": tweets}, "", "    ")
    if err != nil {
        c.JSON(http.StatusInternalServerError, gin.H{"error": "Error al formatear el JSON"})
        return
    }

    // Establecemos el tipo de contenido como JSON y escribimos la respuesta
    c.Header("Content-Type", "application/json")
    c.Writer.Write(prettyJSON)
}
```

Este handler se encarga de:

- Realizar una petición GET al `tweet-service` para obtener los tweets.
- Verificar si la respuesta es correcta.
- Decodificar los tweets recibidos.
- Formatear el JSON de respuesta para una mejor legibilidad.
- Devolver el JSON con la línea de tiempo al cliente.

## 5. Conclusión

El `timeline-service` es un servicio sencillo y eficaz que proporciona una vista consolidada de todos los tweets disponibles en la plataforma de microblogging. Solo expone un endpoint `/timeline` para que los usuarios puedan acceder a todos los tweets, sin necesidad de realizar filtrados adicionales o autenticaciones complejas. Este servicio complementa al `tweet-service` al proporcionar una forma fácil y directa de visualizar todo el contenido disponible en la plataforma.

Para ver el timeline, simplemente navega a `http://localhost:8082/timeline` y podrás visualizar todos los tweets enviados de forma organizada y fácil de leer.