# Extensión TDD de Hello Server

Extensión de `hello-server` siguiendo TDD (RED-GREEN) para añadir `GET /api/info` y comprobar el recorrido completo de una petición HTTP en el servidor.

## Versiones y herramientas

- Java: OpenJDK 25.0.4.1 (Eclipse Adoptium)
- Maven Wrapper: Apache Maven 3.9.11 (`./mvnw`, para usar siempre la misma versión de Maven sin depender de la instalada en el equipo)
- Spring Boot: 4.0.8 (arranca Tomcat embebido, gestiona Spring MVC y serializa a JSON)
- JUnit 5 + `MockMvc` con `@WebMvcTest(HelloController.class)` (permite probar las rutas y respuestas HTTP del controlador sin levantar el servidor completo)

## Línea base

```bash
./mvnw --version
./mvnw test
```

```text
Apache Maven 3.9.11 (3e54c93a704957b63ee3494413a2b544fd3d825b)
Java version: 25.0.4.1, vendor: Eclipse Adoptium
...
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

## Paso 1 - RED

Se añade el test `servesApplicationInfo` en `HelloControllerTest` para `GET /api/info` esperando `200`, `application/json`, `application = "hello-server"` y `purpose = "observe-server-execution"`.

Ejecución aislada de la prueba nueva:

```bash
./mvnw -Dtest=HelloControllerTest#servesApplicationInfo test
```

Falla porque el endpoint todavía no existe (`404`, no error de compilación):

```text
MockHttpServletRequest:
      HTTP Method = GET
      Request URI = /api/info

Resolved Exception:
             Type = org.springframework.web.servlet.resource.NoResourceFoundException

MockHttpServletResponse:
           Status = 404
    Error message = No static resource api/info.

[ERROR] Failures:
[ERROR]   HelloControllerTest.servesApplicationInfo:45 Status expected:<200> but was:<404>
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0
BUILD FAILURE
```

## Paso 2 - GREEN

Se implementa `GET /api/info` en `HelloController` devolviendo un `Map.of("application", "hello-server", "purpose", "observe-server-execution")`, sin añadir dependencias ni configuración extra.

```bash
./mvnw test
```

```text
[INFO] Running edu.iesrafaelalberti.dwes.helloserver.HelloControllerTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

## Paso 3 - Evidencia HTTP

```bash
./mvnw spring-boot:run
curl --include http://localhost:8080/api/info
```

```http
HTTP/1.1 200 
Content-Type: application/json
Content-Length: 67
Date: Wed, 09 Dec 2026 08:14:15 GMT

{"purpose":"observe-server-execution","application":"hello-server"}
```

## Recorrido de la petición

1. `curl` (cliente HTTP) envía la petición `GET /api/info` por TCP al puerto `8080`. No ejecuta código Java; solo envía texto HTTP y espera la respuesta.
2. El proceso JVM de Spring Boot permanece en ejecución escuchando en el puerto `8080` mediante Tomcat embebido. Tomcat recibe la petición HTTP y la pasa al `DispatcherServlet` de Spring MVC.
3. `DispatcherServlet` busca qué método atiende `GET /api/info` y despacha la petición al método `info()` de `HelloController`.
4. `HelloController.info()` se ejecuta en el servidor y devuelve un `Map<String, String>` en memoria.
5. Como la clase tiene `@RestController`, Spring pasa ese mapa al conversor JSON (`HttpMessageConverter` con Jackson), que lo convierte a texto JSON y añade `Content-Type: application/json`.
6. Tomcat escribe el estado `200`, las cabeceras y los bytes del cuerpo JSON en la conexión de vuelta a `curl`.

El `Map` de Java no se puede enviar por la red tal cual porque es un objeto en la memoria de la JVM, con referencias internas que solo entiende ese proceso Java. Por HTTP únicamente viajan bytes, y el cliente (`curl`, navegador, etc.) no tiene por qué usar Java; por eso hace falta serializar el mapa a un formato de texto estándar como JSON.
