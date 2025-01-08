Equipos:
* Equipo 1: José Antonio Media García y Alex García Lanero
* Equipo 2: Antonio Cabrero García y Luis Alfonso de Alarcón Roldán
* Equipo 3: Manuel Otero Barbasán y Claudia Teresa Heredia Ceballos
* Equipo 4: Javier Fernández Castillo y Marta Pineda Gisbert
* Equipo 5: Ismael Mesa Zyout y Juan Quirós Portillo
## Descripción de la aplicación
Horizon Clouds es un ecosistema social diseñado para optimizar la experiencia de planificación, interacción y descubrimiento de viajes. Con un enfoque modular y basado en microservicios, permite a los usuarios gestionar sus perfiles, compartir itinerarios personalizados, conectarse con amigos y explorar publicaciones y recomendaciones en tiempo real.

Los principales componentes de la aplicación incluyen:

*Equipo 1. Gestión de Usuarios*
Facilita la creación, autenticación y edición de perfiles, así como la conexión entre usuarios a través de sistemas de amistad, seguidores y notificaciones.

*Equipo 2. Creación y Personalización de Publicaciones*
Un espacio donde los usuarios comparten experiencias, fotografías y opiniones sobre destinos y viajes, con funcionalidades interactivas como comentarios, reacciones y reseñas.

*Equipo 3. Creación y Personalización de Itinerarios*
Herramientas para diseñar itinerarios detallados, consultar climatología en tiempo real y fomentar la interacción social mediante comentarios y reseñas.

*Equipo 4. Feeds y chat entre usuarios*
Un sistema dinámico de recomendaciones que muestra contenido relevante como publicaciones e itinerarios, utilizando algoritmos basados en preferencias. Además permite la interacción entre usuarios a través de un chat privado.

*Equipo 5. Análisis de Interacciones, Reportes y Notificaciones*
Proporciona estadísticas sobre los usuario. Permite realizar reportes sobre a otros usuarios y tener una bandeja de notificaciones.

## Descomposición en microservicios

| *Nombre del Microservicio* | *Puerto* | *Descripción*                           | *Pareja Asociada*          |
|------------------------------|------------|-------------------------------------------|------------------------------|
| API Gateway                  | 6900       | Punto de entrada a los microservicios.    | -                            |
| Frontend                     | 6902       | Interfaz de usuario del sistema.          | -                            |
| Logger                       | 6901       | Registro centralizado de eventos.         | -                            |
| Feeds                        | 6101       | Gestión de contenido y actualizaciones.   | Javier y Marta               |
| Chats                        | 6103       | Sistema de mensajería en tiempo real.     | Javier y Marta               |
| Users [link](https://github.com/HorizonClouds/users)                 | 6201       | Gestión de usuarios y autenticación.      | José y Alex                  |
| Analytics-Reports            | 6301       | Generación de reportes y análisis.        | Ismael y Juan                |
| Notifications                | 6303       | Envío de notificaciones.                  | Ismael y Juan                |
| Itineraries                  | 6401       | Gestión de itinerarios de viaje.          | Claudia y Manuel             |
| Meteo                        | 6403       | Servicio de información meteorológica.    | Claudia y Manuel             |
| Publications                 | 6501       | Gestión de publicaciones.                 | Luis y Antonio               |

## Diagrama de arquitectura de la infraestructura
![INFRAS drawio](https://github.com/user-attachments/assets/8e051b79-3397-44a2-9c66-e87f5c73fa5e)

## Customer Agreement
En este enlace se puede encontrar en CA de la aplicación: [link](https://github.com/HorizonClouds/horizon-infrastructure/wiki/Customer-Agreement-Horizon)

## Microservicio de Usuarios

El microservicio de usuarios es un componente esencial del sistema Horizon, diseñado para gestionar las operaciones relacionadas con los usuarios. Proporciona funcionalidades clave como autenticación, recuperación de contraseñas, gestión de perfiles, solicitudes de amistad, seguimiento entre usuarios y registro de inicios de sesión.

###  **Funcionalidades Principales**

**1. Gestión de Usuarios**

Permite almacenar y administrar información básica de usuarios, autenticación y solicitudes de amistad.

* Datos a almacenar
  * `user_id`, `name`, `photo`,`biography`, `email`, `passWord`, `registrationDate`, `accountStatus`, `friendRequestStatus`.


**2. Gestión del Historial de Inicio de Sesión**

Registro de los inicios de sesión de los usuarios para análisis y seguridad.

* Datos a almacenar
  * `loginHistory_id`, `userId`, `loginDate`.

**3. Gestión de Cambio de Contraseña**

Permite a los usuarios cambiar la contraseña actual.

* Datos a almacenar
  * `userId`, `password`.

**4. Gestión de Seguimientos de Usuarios**

Permite a los usuarios seguir a otros usuarios en el sistema, creando una relación de seguimiento entre ellos.

* Datos a almacenar
  * `following_id`, `followerUserId`, `followedUserId`, `followUpDate`.

**5. Gestión de Solicitudes de Amistad**

Permite a los usuarios enviar, aceptar, rechazar y gestionar solicitudes de amistad dentro del sistema.

* Datos a almacenar
  * `userId`, `recipientUserId`, `friendRequestStatus`.

## Descripción de los Servicios Externos del Microservicio Usuarios 

El microservicio de **Usuarios** utiliza varios servicios externos para almacenar datos, manejar la mensajería, y proporcionar autenticación segura.

#### 1. **MongoDB (Base de Datos)**
MongoDB es el sistema de base de datos utilizado para almacenar información relacionada con los usuarios.
- **MongoDB URI:**
  `mongodb://localhost:6202/itineraries`

MongoDB facilita el almacenamiento flexible de datos no estructurados relacionados con los usuarios, permitiendo un acceso eficiente y escalable.

#### 2. **Kafka (Mensajería y Notificaciones)**

Kafka es una plataforma de procesamiento de eventos que se utiliza para la transmisión de datos en tiempo real entre microservicios. Aunque la funcionalidad completa de Kafka no está implementada aún, el microservicio de usuarios está configurado para emitir eventos de notificación de solicitud de seguimiento.

* Configuración de Kafka:

`kafkaEnabled: true`

`kafkaBroker: localhost:9092`

`kafkaTopic: logs`

`kafkaServiceName: users`

#### 3. **JWT (Autenticación y Autorización)**

El microservicio de Usuarios utiliza JSON Web Tokens (JWT) para manejar la autenticación y autorización de los usuarios.

* Configuración JWT:
`jwtSecret: horizon-secret`

jwtServiceName: users-service
`
Este enfoque proporciona un sistema seguro de autenticación que protege los datos de los usuarios y permite un control preciso sobre los accesos al sistema.

## Descripción del API REST del Microservicio Usuarios

El microservicio expone una API REST que permite a los clientes interactuar con las funcionalidades ofrecidas.

### 1. Gestión de Usuarios

La funcionalidad principal del microservicio es la gestión de itinerarios personalizados. Este servicio permite a los usuarios crear, consultar y eliminar itinerarios, facilitando la planificación detallada de viajes.

#### Endpoints

- **Crear un usuario**
  - Los usuarios pueden registrarse proporcionando información clave como nombre, correo electrónico y contraseña.
  - **Endpoint:** `POST /v1/users`
  - **Propósito:** Facilitar el registro de nuevos usuarios en el sistema, garantizando que los datos se validen antes de ser almacenados de manera segura en la base de datos.

- **Obtener todos los usuarios**
  - Recupera una lista de todos los usuarios registrados en el sistema.
  - **Endpoint:** `GET /v1/users`
  - **Propósito:** Permitir que administradores u otros servicios accedan a una lista general de usuarios para propósitos de análisis, monitoreo o integración.

- **Obtener un usuario por ID**
  - Recupera la información detallada de un usuario específico según su ID.
  - **Endpoint:** `GET /v1/users/:id`
  - **Propósito:** Proporcionar acceso a los datos de un usuario en particular para personalización o visualización de perfil.

- **Actualizar un usuario**
  - Permite a los usuarios actualizar su información personal, como nombre, correo electrónico o contraseña.
  - **Endpoint:** `PUT /v1/users/:id`
  - **Propósito:** Garantizar que los usuarios puedan mantener su perfil actualizado con información relevante.

- **Eliminar un usuario**
  - Permite eliminar la cuenta de un usuario de manera permanente.
  - **Endpoint:** `DELETE /v1/users/:id`
  - **Propósito:** Garantizar que los usuarios tengan control total sobre sus datos y puedan ejercer su derecho a la eliminación.

- **Autenticar un usuario**
  - Valida las credenciales (correo y contraseña) de un usuario para otorgar acceso al sistema.
  - **Endpoint:** `POST /v1/users/authenticate`
  - **Propósito:** Permitir que los usuarios inicien sesión de manera segura mediante el uso de credenciales válidas y, posiblemente, generar un token JWT para sesiones posteriores.

---

### 2. Gestión de Cambio de Contraseña

La funcionalidad principal de este módulo es facilitar el cambio de contraseñas para usuarios.

#### Endpoints

- **Crear una solicitud de cambio de contraseña**
  - Permite hacer un cambio de contraseña a un usuario siempre que se sepa la contraseña actual.
  - **Endpoint:** `POST /v1/password/change`
  - **Propósito:** Permitir que los usuarios cambiar su contraseña.

---

### 3. Gestión del Historial de Inicios de Sesión

La funcionalidad principal de este módulo es rastrear y gestionar los registros de inicio de sesión de los usuarios. Esto incluye la creación de nuevos registros, la consulta de historiales y la eliminación de entradas específicas.

#### Endpoints

- **Obtener todo el historial de inicios de sesión**
  - Recupera todos los registros de inicio de sesión almacenados en el sistema.
  - **Endpoint:** `GET /v1/loginHistory`
  - **Propósito:** Proporcionar una visión completa de los intentos de inicio de sesión, útil para auditorías y monitoreo de actividad.

- **Crear un registro de inicio de sesión**
  - Registra un nuevo intento de inicio de sesión en el sistema, incluyendo información como la fecha, hora y detalles del usuario.
  - **Endpoint:** `POST /v1/loginHistory`
  - **Propósito:** Facilitar el monitoreo de la actividad de inicio de sesión, identificando posibles accesos no autorizados o patrones anómalos.

- **Obtener un registro específico por ID**
  - Recupera los detalles de un registro de inicio de sesión específico mediante su identificador único.
  - **Endpoint:** `GET /v1/loginHistory/:id`
  - **Propósito:** Permitir el análisis detallado de un intento de inicio de sesión específico en caso de investigaciones o revisiones.

- **Eliminar un registro específico por ID**
  - Elimina un registro de inicio de sesión específico del sistema mediante su identificador único.
  - **Endpoint:** `DELETE /v1/loginHistory/:id`
  - **Propósito:** Proporcionar control total sobre el historial de inicios de sesión, eliminando registros innecesarios o que ya no sean relevantes.

---

### 4. Gestión de Solicitudes de Amistad

Este módulo permite a los usuarios gestionar solicitudes de amistad en el sistema, facilitando la creación, aceptación, rechazo, consulta y eliminación de solicitudes.

#### Endpoints

- **Crear una solicitud de amistad**
  - Permite a un usuario enviar una solicitud de amistad a otro usuario.
  - **Endpoint:** `POST /v1/friend-request`
  - **Propósito:** Facilitar la conexión entre usuarios dentro del sistema.

- **Aceptar una solicitud de amistad**
  - Cambia el estado de una solicitud de amistad a “aceptada”, estableciendo la conexión entre dos usuarios.
  - **Endpoint:** `PUT /v1/friend-request/accept/:requestId`
  - **Propósito:** Confirmar la relación de amistad entre usuarios y permitir la interacción según las políticas del sistema.

- **Rechazar una solicitud de amistad**
  - Cambia el estado de una solicitud de amistad a “rechazada”, indicando que no se acepta la conexión propuesta.
  - **Endpoint:** `PUT /v1/friend-request/reject/:requestId`
  - **Propósito:** Permitir a los usuarios declinar una solicitud no deseada, mejorando la experiencia de control sobre sus interacciones.

- **Obtener solicitudes de amistad de un usuario**
  - Recupera todas las solicitudes de amistad relacionadas con un usuario específico.
  - **Endpoint:** `GET /v1/friend-requests/:userId`
  - **Propósito:** Proveer a los usuarios una visión general de las solicitudes de amistad pendientes, aceptadas o rechazadas.

- **Eliminar una solicitud de amistad**
  - Permite eliminar una solicitud de amistad específica del sistema.
  - **Endpoint:** `DELETE /v1/friend-request/:requestId`
  - **Propósito:** Brindar a los usuarios el control total sobre las solicitudes que hayan enviado o recibido.

---

### 5. Gestión de Seguimientos

Este módulo permite a los usuarios gestionar relaciones de seguimiento dentro del sistema, facilitando la creación, consulta y eliminación de seguimientos entre usuarios.

#### Endpoints

- **Crear un seguimiento**
  - Permite que un usuario comience a seguir a otro usuario.
  - **Endpoint:** `POST /v1/follow`
  - **Propósito:** Establecer una relación de seguimiento entre usuarios, permitiendo que uno siga las actividades del otro.

- **Obtener los seguidores de un usuario**
  - Recupera la lista de usuarios que siguen a un usuario específico.
  - **Endpoint:** `GET /v1/followers/:userId`
  - **Propósito:** Proporcionar al usuario información sobre quién está interesado en sus actividades.

- **Obtener los usuarios seguidos por un usuario**
  - Recupera la lista de usuarios que un usuario específico está siguiendo.
  - **Endpoint:** `GET /v1/followed/:userId`
  - **Propósito:** Permitir a los usuarios acceder fácilmente a la lista de personas o entidades que están siguiendo.

- **Eliminar un seguimiento**
  - Permite que un usuario deje de seguir a otro usuario.
  - **Endpoint:** `DELETE /v1/unfollow/:followerUserId/:followedUserId`
  - **Propósito:** Brindar a los usuarios control total sobre sus relaciones de seguimiento, permitiendo gestionar sus intereses dinámicamente.

---
## Descripción de los microservicios comunes y comunicación entre microservicios

El microservicio Usuario interactúa con varios microservicios internos a la infraestructura que garantizan la modularidad y la escalabilidad. Estos servicios permiten ampliar sus funcionalidades y facilitar su integración en un ecosistema más amplio. Los servicios principales son:

### 1. API Gateway:
- Sirve como un único punto de acceso a todos los microservicios de la infraestructura.

### 2. Logger:
- Sistema de comunicación asíncrono con cola de mensajes utilizando Kafka.
- Sirve como punto común de logs de todos los microservicios.

### 3. Front-end:
- Interfaz de usuario en React con Vite para consumir las APIs de los microservicios.

## Justificación de Requisitos

### Requisitos Básicos:

### 1. API REST con métodos GET, POST, PUT, DELETE y códigos de estado adecuados

Una API REST (Representational State Transfer) permite la interacción entre sistemas utilizando operaciones estándar de HTTP como GET, POST, PUT y DELETE. Estas operaciones están diseñadas para realizar tareas CRUD (Crear, Leer, Actualizar, Eliminar) en recursos como itinerarios o actividades. El uso de códigos de estado adecuados asegura que los clientes puedan entender las respuestas y manejar errores de manera efectiva, mejorando la experiencia del usuario y la interoperabilidad del sistema.

* Evidencias:
  * GET /v1/user: Recupera todos los itinerarios.

`router.get('/v1/users, getAllUsers)`


  * POST /v1/user: Crea un nuevo usuario.

  `router.post('/v1/users', userValidator, createUser);`

  * PUT /v1/user/:id: Actualiza un usuario existente por su ID.

  `router.put('/v1/users/:id', userValidator, updateUsers);`

  * DELETE /v1/users/:id: Elimina un itinerario específico por su ID.

  `router.delete('/v1/users/:id', deleteUsers);`

#### Códigos de estado:

El uso de respuestas estandarizadas en una API REST es esencial para mantener la claridad y la interoperabilidad. Esto permite que los clientes de la API manejen las respuestas de manera predecible, sin necesidad de interpretar diferentes estructuras para éxito o error. Este enfoque también simplifica la depuración y asegura que se sigan las mejores prácticas para la comunicación HTTP.

El middleware `standardResponseMiddleware `mejora la implementación de la API REST al proporcionar un formato uniforme para las respuestas de éxito y error. Esto asegura que todas las operaciones de la API sean consistentes y fáciles de consumir, facilitando tanto el desarrollo como el mantenimiento.

El middleware `standardResponseMiddleware `proporciona métodos reutilizables (`res.sendSuccess` y `res.sendError`) para enviar respuestas con un formato consistente. Esto asegura que cada endpoint de la API cumpla con las expectativas de los desarrolladores y los estándares de REST.

* Códigos de estado adecuados:

  El middleware y el manejador aseguran que las respuestas de la API sigan los 
  códigos de estado estándar del protocolo HTTP:

  * 200 OK para respuestas exitosas.
  * 201 Created cuando se crea un nuevo recurso.
  * 400 Bad Request para datos inválidos.
  * 404 Not Found si un recurso no existe.
  * 500 Internal Server Error para errores no manejados.

### 2. Mecanismo de autenticación

La autenticación asegura que solo los usuarios autorizados puedan interactuar. En este microservicio, se utiliza JWT (JSON Web Tokens) para autenticar usuarios, controlar permisos y aplicar restricciones específicas.

Evidencias: Middleware de autenticación que verifica la validez del token JWT enviado en el encabezado Authorization. Soporte para niveles de acceso basado en roles (por ejemplo, usuario estándar y moderador) y funcionalidades adicionales para administradores. Códigos de estado utilizados:

401 Unauthorized: Token ausente o inválido. 403 Forbidden: Acceso denegado por restricciones de rol o permisos. 200 OK: Acceso autorizado.

### 3. Frontend para realizar todas las operaciones de la API

El frontend es la interfaz visible que permite a los usuarios interactuar con la API. Les permite registrarse, hacer login,cambiar la contraseña, ver y editar su perfil, además de enviar peticiones de amistad.

Evidencias: Documentación interactiva utilizando Swagger UI, que permite probar y visualizar los endpoints de la API desde la interfaz. El archivo users-oas.yaml define las rutas y operaciones del microservicio siguiendo el estándar OpenAPI 3.0, asegurando que todos los endpoints sean accesibles y comprensibles para desarrolladores.

### 4. Despliegue accesible desde la nube

El microservicio está desplegado en la nube, asegurando su disponibilidad global y escalabilidad.

Evidencias: Utilización de plataformas como AWS, Azure o Heroku para hospedar el microservicio. Configuración de dominios y SSL para garantizar un acceso seguro desde cualquier ubicación.

### 5. API accesible con versionado

El versionado en la API asegura la compatibilidad a lo largo del tiempo y permite implementar cambios sin afectar a usuarios de versiones anteriores. Normalmente, el versionado se implementa en la URL del endpoint, como /v1/users.

### 6. Documentación de operaciones API (petición y respuesta)

La documentación detalla las operaciones de la API, incluyendo los tipos de datos esperados en las solicitudes y las respuestas, así como los posibles errores.

Evidencias: Archivo users-oas.yaml que describe los endpoints, parámetros y respuestas. Definición clara de los esquemas de datos para usuarios.

### 7. Persistencia con MongoDB o NoSQL

El microservicio utiliza MongoDB para almacenar datos relacionados con usuarios. Esto asegura un acceso eficiente y rápido a los datos.

Evidencias: Esquemas definidos en usersModel.js , followingModel.js u otros para estructurar los datos almacenados en MongoDB.

### 8. Validación pre-guardado en DB (ej. mongoose)

Las validaciones previas al guardado aseguran que los datos cumplan con los requisitos antes de almacenarse en la base de datos, evitando inconsistencias o errores en la aplicación.

### 9. Código fuente en GitHub usando GitHub Flow

GitHub Flow es una metodología de desarrollo que utiliza ramas para gestionar cambios, facilitando la colaboración y asegurando que el código en main siempre esté en un estado funcional.

### 10. Imagen Docker del proyecto

Docker facilita la creación de entornos reproducibles y portables mediante imágenes que encapsulan la aplicación y sus dependencias.

### 11. Pruebas (positivas y negativas) funciones backend.

Se han implementado pruebas automatizadas para asegurar la funcionalidad correcta del backend en escenarios válidos e inválidos.

Evidencias: Pruebas en userService.test.js y otros tests que validan operaciones de usuario, así como la gestión de errores.

### 12. Pruebas de integración con la base de datos

Las pruebas de integración garantizan que el backend interactúe correctamente con la base de datos, validando operaciones como guardar, consultar o eliminar datos.

Evidencias: Uso de MongoDB Memory Server para realizar pruebas sin afectar a una base de datos en producción. Validación de operaciones completas en los modelos userModel.js y followingModel.js, entre otros.

### Requisitos Avanzados

### 1. Frontend con rutas y navegación

El sistema de rutas y navegación permite a los usuarios desplazarse fácilmente entre diferentes secciones del microservicio, como el feed de publicaciones, los chats individuales o grupales, y las configuraciones de usuario. Esto mejora significativamente la experiencia de usuario al proporcionar una navegación fluida y dinámica.

### 2. Pruebas en la interfaz de usuario

Se han implementado pruebas en la interfaz para validar que los elementos clave del frontend, como el registro o la edición del perfil, funcionan correctamente en diferentes escenarios, garantizando una experiencia de usuario confiable.

### 3. Patrón "Materialized View"

El microservicio utiliza el patrón "Materialized View" para optimizar el acceso a datos del usuario. Este patrón precompila y almacena las publicaciones más recientes y relevantes, evitando cálculos complejos en tiempo real y mejorando los tiempos de respuesta.

### 4. Caché o mecanismo de optimización de acceso a datos

La caché almacena datos consultados frecuentemente en memoria, reduciendo tiempos de espera y carga en el sistema principal.

### 5. Consumo de API externa o almacenamiento en cloud como Amazon S3

Consumir APIs externas o usar almacenamiento en la nube permite extender la funcionalidad del sistema, como agregar información o guardar imágenes.

Evidencias: config.js: Configura endpoints y credenciales para el almacenamiento en S3. Swagger.js: Documenta la interacción con la API y el almacenamiento externo, incluyendo endpoints y parámetros necesarios.

### 6. Mecanismo de autenticación con JWT

JWT ofrece un método seguro para autenticar usuarios en aplicaciones distribuidas, con tokens que incluyen información cifrada y fecha de expiración.

### 7. Extensión acordada con profesor

Un sistema de Rate Limiting avanzado y validación de servicios autorizados asegura que el microservicio maneje solicitudes de manera eficiente y segura.

Evidencias: rateLimiter.js: Define límites de solicitudes y lanza errores en caso de abuso. allowedServices.js: Asegura que solo servicios autorizados interactúen con el microservicio, validando solicitudes entrantes.

### Aplicación Básica

| *Criterio*                               | *Cumplido* | *Evidencia*                 |
|--------------------------------------------|--------------|--------------------------------|
| Integración completa entre microservicios  | ✅            | [USERS](https://github.com/HorizonClouds/users/blob/main/src/services/friendRequestService.js)                           |

### Aplicación Avanzada

| *Criterio*                                               | *Cumplido* | *Evidencia*                              |
|------------------------------------------------------------|--------------|--------------------------------------------|
| Frontend común que integre los frontends de microservicios | ✅            | [Frontend](https://github.com/HorizonClouds/horizon-frontend/tree/main)                                                                            |
| Uso de un API Gateway avanzado                             | ✅            | [API Gateway](https://github.com/HorizonClouds/api-gateway)                                |
| Sistema de comunicación asíncrona                          | ✅            | [Logger](https://github.com/HorizonClouds/logger)                                 |
| Mecanismo de deshacer transacciones distribuidas           |   [ ]          |          |

### Hasta 5 puntos

| *Criterio*                       | *Cumplido* | *Evidencia*                   |
|------------------------------------|--------------|----------------------------------|
| Microservicio básico               | ✅            | [Cumplido](https://github.com/HorizonClouds/users/wiki/Microservicio-Usuarios-(Jose-Medina,-Alex-García))           |
| CA de la aplicación                | ✅            | [CA](https://github.com/HorizonClouds/horizon-infrastructure/wiki/Customer-Agreement-Horizon)              |
| Documentación del equipo | ✅            | [Wiki](https://github.com/HorizonClouds/users/wiki/Microservicio-Usuarios-(Jose-Medina,-Alex-García))                            |
| Clockify |    ✅          |  [ENLACE](https://app.clockify.me/shared/677dfb67060a2a4e14186ff2)  |
| Vídeo del microservicio o app funcionando |   ✅           |    [Vídeo](https://youtu.be/VWsYiQpAhk0)                              |
| Presentación                       | ✅            | [Presentación](https://www.canva.com/design/DAGbikq7J2k/sG3Sp1NZHK1IK3zs97TgWg/view?utm_content=DAGbikq7J2k&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h6306a098e4)                    |


### Hasta 7 puntos

| *Criterio*              | *Cumplido* | *Evidencia*           |
|---------------------------|--------------|-------------------------|
| Aplicación básica         | ✅            | Mostrado previamente    |
| 3 Microservicios avanzados | ✅            | Mostrado previamente    |

### Hasta 9 puntos

| *Criterio*                                   | *Cumplido* | *Evidencia*           |
|-----------------------------------------------|--------------|-------------------------|
| 20 pruebas implementadas (escenarios positivos y negativos) | ✅            | [USERS](https://github.com/HorizonClouds/users/tree/main/src/test)                 |
| API-REST con OpenAPI                          | ✅            | [USERS](https://github.com/HorizonClouds/users/blob/main/src/api/oas.yaml)                   |
| 5 Microservicios avanzados                    | ✅            | Mostrado previamente    |
| 3 Aplicaciones avanzadas                      | ✅            | Mostrado previamente    |

### Hasta 10 puntos

| *Criterio*               | *Cumplido* | *Evidencia*           |
|----------------------------|--------------|-------------------------|
| 6 Microservicios avanzados | ✅            | Mostrado previamente    |
| 4 Aplicaciones avanzadas   | ✅            | Mostrado previamente    |

Nota: Cuando un usuario realiza una petición al microservicio es necesario un token. Dicho token se consigue al hacer un login en el microservicio de usuarios. El token encripta la información sobre el rol del usuario, el plan de precio y los addons que tiene. Cuando la petición llega al microservicio el token se desencripta y se comprueba a través de un middleware si el usuario puede acceder a la funcionalidad. 

## Capturas del Front-end