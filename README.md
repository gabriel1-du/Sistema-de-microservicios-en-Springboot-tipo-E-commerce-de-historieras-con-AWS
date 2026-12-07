# Sistema de Microservicios — Tienda de Historietas

> Sistema completo de microservicios desarrollado con **Spring Boot** y **Java**, que incluye API Gateway centralizado con autenticación JWT, gestión de usuarios, inventario de historietas, compras y transporte.

---

## 📋 Índice

- [Instrucciones de Acceso](#-instrucciones-de-acceso-a-las-apis)
- [ApiGateway](#apigateway)
- [ApiUsuarios](#apiusuarios)
- [ApiInventario](#apiinventario)
- [ApiCompras](#apicompras)
- [ApiTransporte](#apitransporte)
- [Uso de AWS en los microservicios](#uso-de-aws-en-los-microservicios)

---


## 📂 Instrucciones de Acceso a las APIs

> **IMPORTANTE:** Para ingresar a cada una de las APIs, debe navegar a la carpeta **`microservicios`** (ubicada dentro de la carpeta del repositorio de GitHub) para acceder a los submódulos correspondientes.

La estructura general del repositorio es la siguiente:

```text
├── microservicios/    ← Entrar aquí para acceder a las APIs
│   ├── ApiGateway/
│   ├── ApiUsuarios/
│   ├── ApiInventario/
│   ├── ApiCompras/
│   └── ApiTransporte/
├── README.md          ← (este archivo)
```

> 🐳 **Docker:** por ahora los archivos Docker están disponibles en `microservicios/api_compras` y `microservicios/api_transportes`. En cada sección se muestran los comandos para ejecutarlos en **local** (archivo que **no** tiene `.prod`) y en **producción** (archivo que sí lo tiene; en `api_transportes` se llama `docker-compose-prod.yml`).

## Arquitectura de los microservicios 

![arq](<diagrama_microservicios.jpg>)
---

## ApiGateway

> API Gateway centralizado para el sistema de microservicios. Gestiona autenticación JWT, control de acceso y redirección de peticiones hacia los distintos microservicios.

### Arquitectura de Carpetas

```text
ApiGateWay/src/main/java/com/gateway/
├── AuthApiSpringBootApplication.java    → Clase principal Spring Boot
├── config/
│   ├── AppConfig.java                   → Bean RestTemplate con interceptor anti-compresión
│   └── OpenApiConfig.java               → Configuración OpenAPI/Swagger
├── jwt/                                 → Módulo de autenticación
│   ├── controller/
│   │   └── AuthController.java          → Endpoint POST /api/auth/login
│   ├── dto/
│   │   ├── LoginRequest.java            → Body de login (email + password)
│   │   └── AuthResponse.java            → Respuesta con token JWT
│   ├── model/
│   │   └── Usuario.java                → Entidad JPA (tabla USUARIOS)
│   ├── repository/
│   │   └── UsuarioRepository.java       → JPA Repository (findByEmail)
│   ├── security/
│   │   ├── JwtFilter.java              → Filtro que extrae y valida el token
│   │   ├── JwtUtil.java                → Generación y parseo de JWT
│   │   ├── JwtAuthorizationHelper.java  → Helper para validar admins en proxies
│   │   ├── SecurityConfig.java          → Cadenas de seguridad y rutas públicas
│   │   ├── PublicRoutes.java           → Rutas JWT públicas (login, ping)
│   │   ├── UserDetailsImpl.java        → Adaptador UserDetails desde Usuario
│   │   ├── UserDetailsServiceImpl.java  → Carga usuario desde BD
│   │   └── GlobalExceptionHandler.java  → Manejador global de errores
│   └── service/
│       ├── AuthService.java             → Lógica de login
│       └── JwtService.java              → Extracción de claims
└── redireccionApis/                    → Redirecciones a microservicios
    ├── ApiUsuarios/                     → usuarios, regiones, comunas
    ├── ApiInventarios/                  → autor, genero, historieta, serie, tipo
    ├── ApiCompras/                      → boletas, carritos, historial, listaDeseos, mediosPago, productoCart, productoListaDeseos
    └── ApiTransporte/                   → empresaTransporte, pedidos, transportistas
```

### Endpoints de Controlador

| Recurso | Ruta base | Métodos |
|---|---|---|
| Autenticación | `/api/auth/login` | POST |
| Proxy Usuarios | `/api/proxy/usuariosApi` | GET, POST, PUT, DELETE |
| Proxy Regiones | `/api/proxy/regionesApi` | GET, POST, PUT, DELETE |
| Proxy Comunas | `/api/proxy/comunasApi` | GET, POST, PUT, DELETE |
| Proxy Inventario | `/api/proxy/autorHistApi`, `/api/proxy/generoHistApi`, `/api/proxy/historietaApi`, `/api/proxy/serieHistApi`, `/api/proxy/tipoHistApi` | GET, POST, PUT, DELETE |
| Proxy Compras | `/api/proxy/boletasApi`, `/api/proxy/carritosApi`, `/api/proxy/historialComprasApi`, `/api/proxy/ListaDeseosApi`, `/api/proxy/mediosPagoApi`, `/api/proxy/ProductoCartApi`, `/api/proxy/productoListaDeseosApi` | GET, POST, PUT, DELETE |
| Proxy Transporte | `/api/proxy/EmpresaTransporteApi`, `/api/proxy/PedidosApi`, `/api/proxy/TransportistasApi` | GET, POST, PUT, DELETE |

### Diagrama de Base de datos

| Tabla | Descripción |
|---|---|
| `USUARIOS` | Usuarios del sistema con autenticación |

---

### Autorización y Seguridad JWT

El Gateway implementa seguridad centralizada a través de **JWT (JSON Web Tokens)**:

- **Flujo de Login:** El cliente envía credenciales a `POST /api/auth/login`, el cual valida con BCrypt y genera un token JWT con claims: `sub` (email), `username` (email), `userId` (id de BD) y `permiso_admin` (boolean).

- **Filtro JWT (`JwtFilter`):** Intercepta todas las peticiones, extrae el token del header `Authorization: Bearer <token>` y lo valida antes de permitir el acceso.

- **ProxyControllers con validación de permisos:** Cada proxy reconstruye la URL del microservicio destino y valida permisos según el método HTTP y la entidad antes de reenviar la petición.

- **Tabla de permisos:**
  - **GET** endpoints: ✅ Acceso general (todos los usuarios autenticados)
  - **POST/PUT/DELETE** endpoints: 🔒 Requieren `permiso_admin = true` en el token JWT
  - **Excepción:** PUT y DELETE en `/api/proxy/usuariosApi` están permitidos si el `id` coincide con el `userId` del token o si el usuario es admin

---

### Integración con AWS Lambda (consulta de conexiones)

El gateway expone un estado de conexiones consultable bajo demanda que es consumido por una **AWS Lambda** independiente ubicada en `lambda-gateway-client/`. La Lambda **no usa Spring**, no accede a la base de datos y no posee el código del microservicio: solo realiza una petición HTTP al API Gateway desplegado en EC2 y reenvía la respuesta tal cual.

> El submódulo del gateway se encuentra en `microservicios/ApiGateway/ApiGateWay` y apunta a:
> `https://github.com/gabriel1-du/api_gateway-Historietas-E-Commerce-.git` (rama `master`).

#### Flujo de interacción

```text
AWS Lambda (GatewayLambdaHandler)
   │  GET http://<IP_EC2>:8888/api/start-up/conexiones
   ▼
API Gateway (Spring Boot :8888)
   │  ConnectionStatusController → ConnectionStatusService
   │  RestClient con timeout de 3 s hacia Usuarios / Inventario / Compras / Transporte
   ▼
JSON: puerto del gateway + fecha de verificación + estado de cada microservicio
```

#### Endpoints que invoca la Lambda

| Acción | Método | Ruta del API Gateway | Descripción |
|---|---|---|---|
| `conexiones` (por defecto) | GET | `/api/start-up/conexiones` | Verifica **ahora** los cuatro microservicios y guarda el resultado en memoria. |
| `ultimo` | GET | `/api/start-up/conexiones/ultimo` | Devuelve la última verificación guardada sin volver a conectarse. |
| `check-resume` | GET | `/api/start-up/check-resume` | Resumen en `text/plain` con el dibujo del payaso, el puerto y los estados. |

Alias admitidos: `estado` → `conexiones`, `last` → `ultimo`, `resumen` → `check-resume`.

- `ConnectionStatusService` considera “conectado” cualquier respuesta HTTP recibida, incluso un `404` o `500`, porque eso prueba que el servicio responde.
- Las rutas `/api/start-up/**` están declaradas como **públicas** en `PublicRoutes`, por lo que la Lambda no necesita token JWT.
- `ConnectionStatusRepository` guarda el último snapshot en memoria (`volatile`), no en una tabla.

#### Configuración de la Lambda

| Parámetro | Valor |
|---|---|
| Runtime | Java 21 |
| Handler | `com.gateway.lambda.GatewayLambdaHandler::handleRequest` |
| Variable de entorno | `GATEWAY_BASE_URL=http://<IP_EC2>:8888` (sin barra final) |
| Memoria | 256 MB |
| Timeout | 30 s (timeouts internos: 10 s de conexión y 20 s de petición) |

Compilación del JAR a subir a AWS Lambda:

```bash
cd microservicios/ApiGateway/ApiGateWay/lambda-gateway-client
mvn clean package
# JAR correcto: target/lambda-gateway-client.jar
# NO subir: target/original-lambda-gateway-client.jar
```

Prueba desde la consola de Lambda:

```json
{
  "accion": "conexiones"
}
```

También funciona por Function URL:

```text
https://<function-url>?accion=ultimo
https://<function-url>/check-resume
```

Errores posibles: `500` si falta `GATEWAY_BASE_URL`, `400` si la acción no es válida y `502` si hay problema de red o timeout. Si el gateway responde aunque sea con `404`/`500`, la Lambda reenvía su `statusCode` y su `body` sin modificarlos.

---

## ApiUsuarios

> Microservicio de gestión de usuarios, regiones y comunas para una tienda de historietas.

### Arquitectura de Carpetas

```text
api_usuarios/
└── api_usuarios/
    ├── pom.xml
    └── src/main/
        ├── resources/
        │   └── application.properties  # Puerto, conexión MySQL y configuración JPA
        └── java/com/example/api_usuarios/
            ├── ApiUsuariosApplication.java
            ├── Controller/             # Endpoints REST
            ├── Service/                # Interfaces con el contrato de la lógica de negocio
            ├── ServiceImpl/            # Implementación de la lógica de negocio
            ├── Repository/             # Interfaces Spring Data JPA
            ├── Model/                  # Entidades JPA (tablas)
            ├── DTO/                    # DTOs y Mappers por entidad
            │   └── usuarioDTO/         # DTOs de usuario (GET, POST, PUT, Admin)
            ├── RestClient/             # Comunicación con otros microservicios
            │   ├── RestClientConfig.java
            │   ├── CrearCarritoDTO.java
            │   └── CrearListaDeDeseosDTO.java
            └── Seguridad/              # Configuración de Spring Security
                └── SecurityConfig.java
```

### Endpoints de Controlador

| Recurso | Ruta base | Métodos |
|---|---|---|
| Usuarios | `/api/usuariosApi` | GET, POST, PUT, DELETE |
| Regiones | `/api/regionesApi` | GET, POST, PUT, DELETE |
| Comunas | `/api/comunasApi` | GET, POST, PUT, DELETE |

### Diagrama de Base de datos

![MerUsuarios](Diagramas/MER/diagramaApiuUsuarios.png)

Relaciones principales:
- `COMUNAS` N ──► 1 `REGIONES` (relación física por `id_region`)
- `USUARIOS` N ──► 1 `REGIONES` (relación física por `id_region`)
- `USUARIOS` N ──► 1 `COMUNAS` (relación física por `id_comuna`)

---

### Autorización a través de DTO y Seguridad

- **DTOs y Mappers:** Se utilizan DTOs diferenciados por operación (`GET`, `POST`, `PUT`, `Admin`) para controlar exactamente qué información se expone en cada endpoint. El DTO `Admin` permite ver y editar información sensible (como la contraseña encriptada).

- **Spring Security con BCryptPasswordEncoder:** Las contraseñas se almacenan de forma segura usando hashing BCrypt. El campo `permiso_admin` determina si el usuario tiene privilegios administrativos.

- **Endpoints `/admin`:** Permiten ver y editar usuarios con información sensible (como la contraseña encriptada). Estos endpoints están protegidos y requieren permisos de administrador.

- **Comunicación con otros microservicios vía RestClient:** Al registrar un nuevo usuario, se crea automáticamente un carrito y una lista de deseos asociados mediante peticiones HTTP al microservicio de compras (puerto 8081).

- **CSRF deshabilitado:** Permite peticiones POST/PUT sin token CSRF.

---

### Auditoría con AWS SQS

`ApiUsuarios` usa una cola **SQS** para desacoplar la generación de eventos de auditoría de su persistencia en RDS. Actualmente el evento emitido es `USUARIO_CREADO`, cuando `UsuarioServiceImpl` crea un usuario correctamente.

#### Flujo de interacción

```text
POST /api/usuariosApi
   │
   ▼
UsuarioServiceImpl → AuditoriaProducer
   │  SendMessage: {"evento":"USUARIO_CREADO","referenciaId":"<id_usuario>"}
   ▼
Cola SQS (AWS_SQS_AUDITORIA_URL)
   │
   ▼
AuditoriaConsumer (@Scheduled cada 5 s, long polling de 5 s)
   │  ReceiveMessage (máx. 10) → guarda en RDS → DeleteMessage
   ▼
Tabla auditoria_eventos (RDS)
```

#### Componentes

| Archivo | Función |
|---|---|
| `Auditoria/SqsConfig.java` | Crea el `SqsClient` con `DefaultCredentialsProvider` (cadena estándar de AWS / rol IAM de la EC2) y la región `aws.region`. |
| `Auditoria/AuditoriaProducer.java` | Serializa el evento con Jackson y hace `sendMessage` a la cola configurada. |
| `Auditoria/AuditoriaConsumer.java` | Consulta la cola cada 5 s, guarda cada mensaje como `AuditoriaEvento` y solo borra el mensaje de SQS **después** de guardar con éxito. |
| `Model/AuditoriaEvento.java` | Entidad JPA mapeada a `auditoria_eventos`. |
| `Repository/AuditoriaEventoRepository.java` | `JpaRepository` para persistir los eventos. |
| `application-prod.properties` | Define `aws.sqs.auditoria-url` y `aws.region` solo cuando el perfil `prod` está activo. |
| `init.sql` | Crea la tabla `auditoria_eventos` con `fecha_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP`. |

#### Tabla `auditoria_eventos`

| Columna | Tipo | Descripción |
|---|---|---|
| `id` | BIGINT AUTO_INCREMENT | Clave primaria. |
| `evento` | VARCHAR(100) | Nombre del evento, por ejemplo `USUARIO_CREADO`. |
| `referencia_id` | VARCHAR(100) | Identificador de la entidad relacionada (id del usuario). |
| `fecha_registro` | TIMESTAMP | Fecha de registro generada por la base de datos. |

#### Variables de entorno

| Variable | Uso |
|---|---|
| `AWS_SQS_AUDITORIA_URL` | URL de la cola SQS de auditoría. |
| `AWS_REGION` | Región usada por el `SqsClient` (por defecto `us-east-1`). |

Ejemplo para producción:

```bash
cd microservicios/api_usuarios

cp .env.example .env
# Editar .env:
# AWS_SQS_AUDITORIA_URL=https://sqs.<region>.amazonaws.com/<account>/<cola>
# AWS_REGION=us-east-1

docker compose -f docker-compose.prod.yml up --build -d
docker compose -f docker-compose.prod.yml logs -f api-usuarios-prod
```

> `docker-compose.prod.yml` activa `SPRING_PROFILES_ACTIVE: prod`, que es lo que habilita `application-prod.properties` y, por lo tanto, la cola SQS. En local, sin esa variable, `queueUrl` queda vacío: el productor solo avisa por log y el consumidor no hace nada.

> **Confiabilidad:** si falla el guardado en RDS, el mensaje **no** se elimina de SQS y vuelve a hacerse visible para un nuevo intento. Si falla la comunicación con SQS, el error se registra en logs pero no detiene la aplicación ni el scheduler. El envío de auditoría tampoco aborta la creación del usuario.

---

## ApiInventario

> Microservicio de gestión de inventario para una tienda de historietas. Gestiona autores, géneros, historietas, series y tipos.

### Arquitectura de Carpetas

```text
api_inventario/
└── api_inventario/
    ├── pom.xml
    └── src/main/
        ├── resources/
        │   └── application.properties  # Puerto, conexión MySQL y configuración JPA
        └── java/com/example/api_inventario/
            ├── ApiInventarioApplication.java
            ├── Controller/             # Endpoints REST
            ├── Service/                # Interfaces con el contrato de la lógica de negocio
            ├── ServiceImpl/            # Implementación de la lógica de negocio
            ├── Repository/             # Interfaces Spring Data JPA
            ├── Model/                  # Entidades JPA (tablas)
            └── DTO/                    # DTOs y Mappers por entidad
```

### Endpoints de Controlador

| Recurso | Ruta base | Métodos |
|---|---|---|
| Autor | `/api/autorHistApi` | GET, POST, PUT, DELETE |
| Género | `/api/generoHistApi` | GET, POST, PUT, DELETE |
| Historieta | `/api/historietaApi` | GET, POST, PUT, DELETE |
| Serie | `/api/serieHistApi` | GET, POST, PUT, DELETE |
| Tipo | `/api/tipoHistApi` | GET, POST, PUT, DELETE |

### Diagrama de Base de datos

![MerInventario](Diagramas/MER/MERInventario.png)

---

### Autorización y Seguridad

- **DTOs y Mappers:** Todos los microservicios utilizan DTOs transversales para transferir datos limpios entre capas sin exponer el Modelo directamente, facilitando el cuerpo en las peticiones y protegiendo la integridad de los datos.

- **Autorizacion JWT centralizada:** La seguridad se maneja a través del API Gateway, donde se valida el token JWT y los permisos de administrador antes de redigir las peticiones al microservicio.

---

## ApiCompras

> Microservicio de gestión de compras para una tienda de historietas. Gestiona carritos, listas de deseos, medios de pago, boletas e historial de compras.

### Arquitectura de Carpetas

```text
api_compras/
├── Base de datos/
│   └── compras_bda.txt                 # Script SQL de la base de datos
└── api_compras/
    ├── pom.xml
    └── src/main/
        ├── resources/
        │   └── application.properties  # Puerto, conexión MySQL y configuración JPA
        └── java/com/example/api_compras/
            ├── ApiComprasApplication.java
            ├── Controller/             # Endpoints REST
            ├── Service/                # Interfaces con el contrato de la lógica de negocio
            ├── ServiceImpl/            # Implementación de la lógica de negocio
            ├── Repository/             # Interfaces Spring Data JPA
            ├── Model/                  # Entidades JPA (tablas)
            ├── DTO/                    # DTOs y Mappers por entidad
            │   ├── BoletaDTO/
            │   ├── CarritoDTO/
            │   ├── HistorialComprasDTO/
            │   ├── ListaDeseosDTO/
            │   ├── ProductoCarritoDTO/
            │   ├── ProductoListaDeseosDTO/
            │   └── RestClientDTO/      # DTOs de las respuestas de microservicios externos
            └── RestClient/             # Comunicación con otros microservicios
                ├── RestClientConfig.java
                ├── UsuarioClient.java
                └── HistorietaClient.java
```

### Docker

Archivos Docker disponibles en `microservicios/api_compras/`:

| Archivo | Uso |
|---|---|
| `Dockerfile` | Construcción multi-etapa: compila el JAR con Maven y lo ejecuta sobre Java 21 (JRE Alpine). |
| `docker-compose.yml` | **Local**. Levanta la API y un MySQL 8.0 dentro de Docker. |
| `docker-compose.prod.yml` | **Producción**. Solo levanta la API; la base de datos es externa (por ejemplo, AWS RDS). |
| `.env.example` | Plantilla de variables de entorno para la base de datos. |
| `.env` | Variables reales del entorno. **No se versiona** (está en `.gitignore`). |
| `init.sql` | Script que crea las tablas cuando se inicializa el MySQL local. |

> **Local vs. producción:** el archivo **sin** `.prod` es el de local. En este microservicio: `docker-compose.yml` → local y `docker-compose.prod.yml` → producción.

#### Ejecución local (con MySQL incluido)

`docker-compose.yml` levanta la API en el puerto `8081` y un MySQL 8.0 en el puerto `3307` del host. La base se inicializa con `init.sql` la primera vez y los datos quedan persistidos en el volumen `db_data_local`.

```bash
cd microservicios/api_compras

# Crear el archivo .env a partir de la plantilla
cp .env.example .env

# Editar .env con los datos del MySQL local
# DB_HOST=mysql-db
# DB_PORT=3306
# DB_USER=root
# DB_PASSWORD=hola123
# DB_NAME=compras_db
# SERVER_PORT=8081

docker compose -f docker-compose.yml up --build
```

- API: `http://localhost:8081`
- MySQL: `localhost:3307` (contenedor `api-compras-local`)

Comandos útiles:

```bash
# Ver logs de la API
docker compose -f docker-compose.yml logs -f api-compras

# Detener los contenedores
docker compose -f docker-compose.yml down

# Detener y borrar también los datos de MySQL
docker compose -f docker-compose.yml down -v
```

#### Ejecución en producción / nube

`docker-compose.prod.yml` **no** incluye MySQL: solo construye y levanta la API. La conexión a la base de datos y demás variables se toman desde `.env` (por ejemplo, apuntando a un RDS de AWS).

```bash
cd microservicios/api_compras

# .env debe apuntar a la base de datos y servicios reales
docker compose -f docker-compose.prod.yml up --build -d
```

```bash
# Ver logs
docker compose -f docker-compose.prod.yml logs -f

# Detener
docker compose -f docker-compose.prod.yml down
```

### Endpoints de Controlador

| Recurso | Ruta base | Métodos |
|---|---|---|
| Carritos | `/api/carritosApi` | GET, POST, PUT, DELETE |
| Productos del carrito | `/api/ProductoCartRequest` | GET, POST, PUT, DELETE |
| Listas de deseos | `/api/ListaDeseosApi` | GET, POST, PUT, DELETE |
| Productos de la lista de deseos | `/api/productoListaDeseosRequest` | GET, POST, DELETE |
| Medios de pago | `/api/mediosPagoApi` | GET, POST, PUT, DELETE |
| Boletas | `/api/boletas` | GET, POST, DELETE |
| Historial de compras | `/api/historialCompras` | GET, POST |

### Diagrama de Base de datos

![MerCompras](Diagramas/MER/MERCompras.png)

Relaciones principales:
- `HISTORIAL_COMPRAS` 1 ──► N `BOLETAS` (relación física por `id_historial`)
- `MEDIOS_PAGO` 1 ──► N `BOLETAS` (relación física por `id_medio_pago`)
- `CARRITOS` 1 ──► N `PRODUCTOS_CARRITO` y `CARRITOS` 1 ──► N `BOLETAS`
- `LISTAS_DESEOS` 1 ──► N `PRODUCTOS_LISTA_DESEOS`
- `id_usuario` e `id_producto` son **referencias lógicas** a otros microservicios (usuarios e historietas), no tienen llave foránea en esta base de datos.

---

### Autorización a través de DTO y Seguridad

- **DTOs por entidad:** Cada entidad tiene su propio conjunto de DTOs y Mappers para controlar el flujo de datos: `BoletaDTO`, `CarritoDTO`, `HistorialComprasDTO`, `ListaDeseosDTO`, `ProductoCarritoDTO`, `ProductoListaDeseosDTO`.

- **RestClientDTO:** DTOs especializados (`UsuarioExternoDTO`, `HistorietaExternoDTO`) para manejar las respuestas de microservicios externos.

- **Comunicación inter-servicio vía RestClient:** El microservicio consulta a los servicios de usuarios (puerto 8080) e historietas (puerto 8083) para enriquecer las respuestas. Los DTOs externos se combinan con los datos locales para entregar información completa al cliente.

- **Autorizacion JWT centralizada:** La seguridad se maneja a través del API Gateway, donde se valida el token JWT y los permisos de administrador antes de redirigir las peticiones al microservicio.

---

## ApiTransporte

> Microservicio de gestión de transporte y pedidos. Gestiona empresas de transporte, transportistas y pedidos con seguimiento de entregas.

### Arquitectura de Carpetas

```text
api_transporte/
├── Base de datos/
│   └── transporte_dba.sql               # Script SQL de la base de datos
└── api_transporte/
    ├── pom.xml
    └── src/main/
        ├── resources/
        │   └── application.properties  # Puerto, conexión MySQL y configuración JPA
        └── java/com/example/api_transporte/
            ├── ApiTransporteApplication.java
            ├── Controller/             # Endpoints REST
            ├── Service/                # Interfaces con el contrato de la lógica de negocio
            ├── ServiceImpl/            # Implementación de la lógica de negocio
            ├── Repository/             # Interfaces Spring Data JPA
            ├── Model/                  # Entidades JPA (tablas)
            ├── DTO/                    # DTOs y Mappers por entidad
            └── RestClient/             # Comunicación con otros microservicios
                ├── UsuarioClient.java
                └── BoletaClient.java
```

### Docker

Archivos Docker disponibles en `microservicios/api_transportes/`:

| Archivo | Uso |
|---|---|
| `Dockerfile` | Construcción multi-etapa: compila el JAR con Maven y lo ejecuta sobre Java 21 (JRE Alpine). |
| `docker-compose.yml` | **Local**. Levanta la API y un MySQL 8.0 dentro de Docker. |
| `docker-compose-prod.yml` | **Producción** (con guion, no con punto). Solo levanta la API; la base de datos es externa. |
| `.env` | Variables de entorno (base de datos, puerto y URLs de otros microservicios). **No se versiona**. |
| `init.sql` | Script que crea las tablas cuando se inicializa el MySQL local. |

> **Local vs. producción:** el archivo **sin** `.prod` es el de local. En este microservicio el archivo de producción se llama **`docker-compose-prod.yml`** (con guion), no `docker-compose.prod.yml`.

#### Ejecución local (con MySQL incluido)

`docker-compose.yml` levanta la API en el puerto `8084` y un MySQL 8.0 en el puerto `3307` del host. El compose **sobrescribe** `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` y `SERVER_PORT` para que el contenedor use el MySQL local, por lo que las variables de base de datos del `.env` no se usan en local. La base se inicializa con `init.sql` la primera vez y los datos quedan en el volumen `db_data_local`.

El archivo `.env` debe existir (aunque sea local) porque el compose lo referencia con `env_file`; úsalo para las URLs de los otros microservicios:

```bash
cd microservicios/api_transportes

# Crear/editar .env con las URLs de los servicios externos
# USUARIOS_URL=http://localhost:8080/api/usuariosApi
# INVENTARIO_URL=http://localhost:8083/api/historietaApi
# COMPRAS_URL=http://localhost:8081/api/boletasApi

docker compose -f docker-compose.yml up --build
```

- API: `http://localhost:8084`
- MySQL: `localhost:3307` (contenedor `api-transporte-local`)

Comandos útiles:

```bash
# Ver logs de la API
docker compose -f docker-compose.yml logs -f api-transporte

# Detener los contenedores
docker compose -f docker-compose.yml down

# Detener y borrar también los datos de MySQL
docker compose -f docker-compose.yml down -v
```

#### Ejecución en producción / nube

`docker-compose-prod.yml` **no** incluye MySQL: solo construye y levanta la API. La conexión a la base de datos y las URLs de los otros servicios se toman desde `.env`.

```bash
cd microservicios/api_transportes

# .env debe apuntar a la base de datos y servicios reales
docker compose -f docker-compose-prod.yml up --build -d
```

```bash
# Ver logs
docker compose -f docker-compose-prod.yml logs -f

# Detener
docker compose -f docker-compose-prod.yml down
```

> ⚠️ **Nota:** la versión actual de `docker-compose-prod.yml` define el servicio como `api-compras` y declara `depends_on: mysql-db`, pero ese archivo no incluye el servicio `mysql-db`. Antes de usarlo, renombra el servicio a `api-transporte` y elimina el `depends_on`; de lo contrario Docker Compose fallará indicando que la dependencia no existe. La base de datos externa se configura con las variables de `.env`.

### Endpoints de Controlador

| Recurso | Ruta base | Métodos |
|---|---|---|
| Empresa de Transporte | `/api/EmpresaTransporteApi` | GET, POST, PUT, DELETE |
| Transportistas | `/api/TransportistasApi` | GET, POST, PUT, DELETE |
| Pedidos | `/api/PedidosApi` | GET, POST, PUT, DELETE |

### Diagrama de Base de datos

![MerTransportes](Diagramas/MER/MerTransportes.png)

Tablas principales:
- **EMPRESA_TRANSPORTE**: Empresas de transporte registradas.
- **TRANSPORTISTAS**: Transportistas asociados a una empresa (FK a EMPRESA_TRANSPORTE).
- **PEDIDOS**: Pedidos asignados a un transportista, con referencias lógicas externas a usuarios y boletas.

---

### Automatización a través de DTO y Mapper

- **Entrada simplificada (savePedidoDTO):** El cliente envía componentes de fecha por separado (`anio`, `mes`, `dia`, `hora`). El Mapper valida rangos y construye automáticamente `LocalDateTime fecha_de_envio` junto con `entregado = false` por defecto.

- **Corroboración automática de entidades externas:** Antes de guardar, el Mapper consulta automáticamente las APIs externas (usuario vía `UsuarioClient`, boleta vía `BoletaClient`) para verificar que los IDs existan. Si no existen, se lanza una excepción con mensaje descriptivo.

- **Salida enriquecida (getPedidosDTO):** Al consultar, el Mapper combina datos de varias fuentes: formatea fechas, construye nombres y apellidos desde la API externa, y construye `rut_completo` desde la API de usuarios.

- **PUT inteligente (putPedidoDTO):** Para marcar un pedido como entregado, el cliente envía únicamente `{ "entregado": 1 }`. El Mapper setea automáticamente `fecha_de_entrega` con `LocalDateTime.now()`.

- **Autorizacion JWT centralizada:** La seguridad se maneja a través del API Gateway, donde se valida el token JWT y los permisos de administrador antes de redigir las peticiones al microservicio.

---

## Uso de AWS en los microservicios

Los microservicios usan servicios de AWS en dos puntos concretos: **Amazon SQS** en `ApiUsuarios` para auditoría y **AWS Lambda** para consultar el estado de conexiones del `ApiGateway`. La configuración de conexiones se realiza mediante archivos `.env` y variables de entorno.

### 1. Conexiones mediante `.env`

Las credenciales y endpoints no se escriben en el código; se cargan desde variables de entorno.

| Dónde se configura | Cómo se usa |
|---|---|
| `.env` / `.env.example` / `.env.prod.example` | Plantillas y valores reales por entorno (BD, puerto, URLs entre microservicios y parámetros AWS). |
| `application.properties` | Lee valores con placeholders: `${DB_HOST}`, `${DB_PORT}`, `${DB_NAME}`, `${DB_USER}`, `${DB_PASSWORD}`, `${SERVER_PORT}`, etc. |
| `docker-compose.prod.yml` | Inyecta el `.env` al contenedor con `env_file: - .env`. |
| Perfil `prod` | En producción se activa `SPRING_PROFILES_ACTIVE=prod` para cargar propiedades específicas (por ejemplo, SQS). |

**Ejemplo (`microservicios/api_usuarios/.env`):**

```env
# Base de datos (local o RDS en AWS)
DB_HOST=mi-cluster.xxx.us-east-1.rds.amazonaws.com
DB_PORT=3306
DB_NAME=usuarios_db
DB_USER=admin
DB_PASSWORD=********
SERVER_PORT=8080

# AWS
AWS_REGION=us-east-1
AWS_SQS_AUDITORIA_URL=https://sqs.us-east-1.amazonaws.com/<account-id>/<nombre-cola>
```

> En local se pueden usar valores locales (`localhost`, MySQL del `docker-compose.yml`). En producción, el mismo código apunta a RDS/SQS cambiando solo el `.env`.

**Credenciales AWS:** no hay llaves hardcodeadas. El SDK usa `DefaultCredentialsProvider` (cadena estándar: variables de entorno, configuración del sistema y rol IAM de la instancia EC2, como `LabInstanceProfile`).

### 2. Amazon SQS en ApiUsuarios (registro de auditoría)

`ApiUsuarios` usa una cola SQS para guardar auditoría de forma asíncrona al crear usuarios.

**Flujo:**

```text
POST /api/usuariosApi
  -> UsuarioServiceImpl crea el usuario
  -> AuditoriaProducer envía mensaje JSON a SQS (USUARIO_CREADO + id)
  -> Cola SQS (AWS_SQS_AUDITORIA_URL)
  -> AuditoriaConsumer lee mensajes cada 5 s
  -> Guarda en tabla auditoria_eventos (RDS)
  -> Elimina el mensaje de SQS solo si el guardado fue exitoso
```

**Detalles de implementación:**

- **Producer (`Auditoria/SqsConfig.java` + `AuditoriaProducer.java`):** crea el cliente SQS con la región (`AWS_REGION`) y publica mensajes como `{"evento":"USUARIO_CREADO","referenciaId":"..."}`.
- **Consumer (`AuditoriaConsumer.java`):** usa `@Scheduled(fixedDelay = 5000)`, recibe hasta 10 mensajes con long polling (`waitTimeSeconds=5`) y los persiste en `auditoria_eventos`.
- **Confiabilidad:** si falla el guardado en BD, el mensaje no se borra y SQS lo vuelve a entregar. Si falla SQS, se registra el error sin detener la aplicación.
- **Activación:** solo funciona con cola configurada en perfil `prod` (`application-prod.properties` define `aws.sqs.auditoria-url` y `aws.region`).

### 3. AWS Lambda para consultar conexiones del ApiGateway

El gateway incluye una Lambda liviana (`microservicios/ApiGateway/ApiGateWay/lambda-gateway-client`) que consulta por HTTP el estado de conexión del gateway desplegado en EC2. Esto permite verificar desde AWS si el gateway puede comunicarse con los microservicios (incluyendo **ApiUsuarios**).

**Flujo:**

```text
AWS Lambda (GatewayLambdaHandler)
  -> GET ${GATEWAY_BASE_URL}/api/start-up/conexiones
  -> ApiGateway (ConnectionStatusController / ConnectionStatusService)
  -> Verifica conectividad con Usuarios, Inventario, Compras y Transporte
  -> Responde JSON con el estado de cada microservicio
```

**Configuración en Lambda:**

| Configuración | Valor |
|---|---|
| Runtime | Java 21 |
| Handler | `com.gateway.lambda.GatewayLambdaHandler::handleRequest` |
| Variable de entorno | `GATEWAY_BASE_URL=http://<IP_EC2>:8888` |

**Acciones disponibles:** `conexiones` (por defecto), `ultimo` y `check-resume` (también alias `estado`, `last`, `resumen`).

**Ejemplo de prueba:**

```json
{
  "accion": "conexiones"
}
```

**Compilación del paquete:**

```bash
cd microservicios/ApiGateway/ApiGateWay/lambda-gateway-client
mvn clean package
# Subir a AWS Lambda: target/lambda-gateway-client.jar
```
