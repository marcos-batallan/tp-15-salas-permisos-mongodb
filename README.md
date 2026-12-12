# TP15 - Reservas de salas con autenticación, permisos y protección CSRF

## 1. Presentación del proyecto

Este proyecto consiste en una aplicación web para gestionar reservas de salas de estudio, desarrollada con Node.js, Express, EJS y MongoDB.

Es una continuación del trabajo práctico anterior y amplía sus funcionalidades incorporando autenticación de usuarios, control de propiedad de las reservas y protección de los formularios frente a solicitudes CSRF.

Cada usuario puede registrarse e iniciar sesión para crear reservas. El sistema asigna automáticamente cada reserva a la cuenta que la creó y verifica esa propiedad antes de permitir modificaciones, cambios de estado o eliminaciones.

La aplicación ofrece una interfaz web y una API REST que comparten las mismas reglas de validación, autenticación y autorización.

También incorpora almacenamiento persistente de las sesiones en MongoDB, limitación de intentos fallidos de inicio de sesión y cabeceras de seguridad mediante Helmet.

## 2. Tecnologías utilizadas

- **Node.js:** entorno de ejecución de JavaScript.
- **Express 5:** framework para gestionar el servidor, las rutas y el middleware.
- **EJS:** motor de plantillas para generar las páginas HTML.
- **MongoDB Atlas:** base de datos en la nube para almacenar usuarios, reservas y sesiones.
- **Mongoose:** modelado de datos y comunicación con MongoDB.
- **express-session:** gestión de sesiones de usuario.
- **connect-mongo:** almacenamiento persistente de las sesiones en MongoDB.
- **bcryptjs:** generación y verificación de hashes de contraseñas.
- **Helmet:** configuración de cabeceras de seguridad HTTP.
- **express-rate-limit:** limitación de intentos de inicio de sesión.
- **Morgan:** registro de solicitudes HTTP.
- **Prettier y ESLint:** formato y análisis estático del código.

## 3. Requisitos previos

Para instalar y ejecutar el proyecto se necesita:

- Node.js 22.13.0 o una versión posterior.
- npm, incluido con Node.js.
- Una cuenta y una base de datos disponible en MongoDB Atlas.
- Acceso a Internet para conectarse a la base de datos.

## 4. Instalación del proyecto

Clonar el repositorio:

```bash
git clone https://github.com/marcos-batallan/tp-15-salas-permisos-mongodb.git
```

Ingresar al directorio:

```bash
cd tp-15-salas-permisos-mongodb
```

Instalar las dependencias:

```bash
npm install
```

Crear el archivo de variables de entorno a partir del ejemplo incluido en el repositorio.

En PowerShell:

```powershell
Copy-Item .env.example .env
```

En Linux o macOS:

```bash
cp .env.example .env
```

Luego completar el archivo `.env` con los datos de conexión a MongoDB Atlas y una clave secreta para las sesiones.

El archivo `.env` contiene información privada y no debe incorporarse al repositorio. El archivo `.env.example` se incluye como referencia para configurar el entorno local, es una plantilla y no contiene credenciales reales.

## 5. Configuración de variables de entorno

El proyecto utiliza las siguientes variables:

| Variable | Descripción |
|---|---|
| `PORT` | Puerto en el que se inicia el servidor. |
| `NODE_ENV` | Entorno de ejecución de la aplicación. |
| `MONGODB_URI` | Cadena de conexión a MongoDB Atlas. |
| `SESSION_SECRET` | Clave secreta utilizada para firmar las sesiones. |

Ejemplo del archivo `.env.example`:

```env
PORT=3000
NODE_ENV=development

MONGODB_URI=mongodb+srv://USUARIO:CLAVE@HOST/reservas_salas_u15?retryWrites=true&w=majority
SESSION_SECRET=
```

**Descripción de las variables:**

- `PORT`: utiliza el puerto `3000` para el entorno local.
- `NODE_ENV`: se establece en `development` durante el desarrollo. En producción se utiliza `production`.
- `MONGODB_URI`: contiene la dirección de conexión a MongoDB Atlas. El ejemplo utiliza marcadores que deben reemplazarse por los datos correspondientes al entorno de cada usuario.
- `SESSION_SECRET`: debe contener un valor de al menos 32 caracteres. Se utiliza para proteger la firma de las cookies de sesión. Debe generarse aleatoriamente y mantenerse privado. No debe compartirse ni incorporarse al repositorio.

La aplicación valida la configuración antes de iniciar el servidor. Si faltan variables obligatorias o sus valores no cumplen las condiciones establecidas, el inicio se interrumpe.

El archivo `.gitignore` excluye `.env` y `node_modules/` para evitar incorporar credenciales y dependencias instaladas al repositorio.

## 6. Conexión con MongoDB Atlas

La aplicación utiliza MongoDB Atlas como sistema de almacenamiento persistente.

La base de datos configurada para este trabajo práctico es:

`reservas_salas_u15`

Se utilizan las siguientes colecciones:

- **usuarios:** almacena las cuentas registradas.
- **reservas:** almacena las reservas y la referencia al usuario propietario.
- **sesiones:** almacena las sesiones de los usuarios mediante `connect-mongo`.

La conexión se realiza mediante Mongoose, utilizando la variable `MONGODB_URI`.

Para comprobar que la conexión con la base de datos funciona correctamente, el proyecto incluye el siguiente script:

```bash
node --env-file=.env scripts/comprobar-conexion.js
```

Cuando la conexión se establece correctamente, se informa:

```text
Conexión con MongoDB establecida
```

Este procedimiento permite verificar el acceso a la base de datos sin necesidad de iniciar toda la aplicación.

## 7. Ejecución de la aplicación

Para iniciar el servidor en el entorno local:

```bash
npm run start:local
```

Este comando ejecuta:

```bash
node --env-file=.env src/index.js
```

Una vez establecida la conexión con MongoDB y completada la inicialización, la aplicación queda disponible en:

`http://localhost:3000`

El servidor informa su disponibilidad mediante el mensaje:

```text
Aplicación disponible en http://localhost:3000
```

Para detener el servidor se puede utilizar `Ctrl + C` en la terminal.

El proyecto también incluye el comando `npm start`, que ejecuta `src/index.js` sin cargar explícitamente el archivo `.env`. Por eso, para el desarrollo local se recomienda utilizar `npm run start:local`.

## 8. Estructura de directorios y archivos

El proyecto se organiza separando la configuración, los modelos, los controladores, los servicios, los middleware, las rutas, las vistas y los recursos estáticos.

```text
tp-15-salas-permisos-mongodb/
├── public/
│   ├── css/
│   │   └── estilos.css
│   └── img/
│       ├── favicon.svg
│       └── salas-estudio.svg
├── scripts/
│   ├── comprobar-conexion.js
│   ├── crear-reservas.js
│   ├── listar-reservas.js
│   └── validar-reserva.js
├── src/
│   ├── config/
│   │   ├── base-datos.js
│   │   ├── entorno.js
│   │   └── sesion.js
│   ├── controladores/
│   │   ├── auth.js
│   │   └── reservas.js
│   ├── middleware/
│   │   ├── autenticacion.js
│   │   ├── cambios-reservas.js
│   │   ├── csrf.js
│   │   ├── errores.js
│   │   ├── limite-ingreso.js
│   │   ├── reservas.js
│   │   └── solicitudes.js
│   ├── modelos/
│   │   ├── reserva.js
│   │   └── usuario.js
│   ├── rutas/
│   │   ├── auth.js
│   │   ├── reservas-api.js
│   │   └── reservas.js
│   ├── servicios/
│   │   ├── criterios-reservas.js
│   │   ├── reservas-mongo.js
│   │   ├── reservas.js
│   │   └── usuarios.js
│   ├── app.js
│   └── index.js
├── views/
│   ├── auth/
│   │   ├── login.ejs
│   │   ├── registrado.ejs
│   │   └── registro.ejs
│   ├── layouts/
│   │   └── main.ejs
│   ├── partials/
│   │   ├── encabezado.ejs
│   │   └── pie.ejs
│   ├── reservas/
│   │   ├── autor.ejs
│   │   ├── detalle.ejs
│   │   ├── editar.ejs
│   │   ├── eliminar.ejs
│   │   ├── estado.ejs
│   │   ├── lista.ejs
│   │   └── nueva.ejs
│   ├── inicio.ejs
│   └── no-encontrado.ejs
├── .env.example
├── .gitignore
├── eslint.config.js
├── package-lock.json
├── package.json
└── README.md
```
El archivo reservas.js conserva una implementación anterior del servicio de reservas en memoria y no participa en el funcionamiento actual de la aplicación. El servicio activo es reservas-mongo.js, que realiza las operaciones sobre MongoDB.

**Responsabilidad de los directorios principales:**

- `config/`: configuración del entorno, conexión con MongoDB y sesiones.
- `controladores/`: coordinación de las operaciones solicitadas por las rutas.
- `middleware/`: autenticación, protección CSRF, validaciones, limitación de intentos y manejo de errores.
- `modelos/`: definición de los esquemas de Mongoose para usuarios y reservas.
- `rutas/`: definición de los endpoints web y de la API REST.
- `servicios/`: operaciones de acceso a datos, reglas de negocio y validaciones de criterios de consulta.
- `views/`: plantillas EJS de la interfaz.
- `public/`: hojas de estilo e imágenes.
- `scripts/`: utilidades para comprobar la conexión y consultar datos.

Los archivos `src/index.js` y `src/app.js` cumplen funciones diferentes: el primero prepara la conexión e inicia el servidor; el segundo configura la aplicación Express y sus componentes.

## 9. Modelos de datos

La aplicación utiliza dos modelos principales: `Usuario` y `Reserva`.

### 9.1. Modelo Usuario

El modelo se encuentra en `src/modelos/usuario.js` y representa las cuentas registradas en la aplicación.

Sus campos principales son:

| Campo | Características |
|---|---|
| `email` | Obligatorio y único. |
| `claveHash` | Obligatorio. Almacena el hash de la contraseña, no la contraseña original. |

La dirección de correo electrónico se normaliza antes de almacenarse, eliminando espacios externos y convirtiéndola a minúsculas.

Las contraseñas se procesan mediante `bcryptjs`. Para su almacenamiento se genera un hash con factor de costo 12.

El campo `claveHash` está configurado para no incluirse en las consultas habituales, salvo que se solicite expresamente para verificar las credenciales.

La información pública del usuario se limita a su identificador y correo electrónico. El hash de la contraseña no se devuelve en las respuestas de la API ni se muestra en las vistas.

### 9.2. Modelo Reserva

El modelo se encuentra en `src/modelos/reserva.js` y representa las reservas de salas de estudio.

Sus campos son:

| Campo | Características |
|---|---|
| `propietario` | Referencia obligatoria al usuario creador (`ObjectId`, referencia a `Usuario` e inmutable). |
| `estudiante` | Nombre del estudiante. |
| `email` | Correo electrónico de contacto. |
| `sala` | Sala seleccionada. |
| `fecha` | Fecha de la reserva, almacenada como texto. |
| `turno` | Turno seleccionado. |
| `personas` | Cantidad de personas, entero entre 1 y 6. |
| `estado` | Estado de la reserva: `pendiente` o `confirmada`. |

Las salas permitidas son:

- Sala Norte.
- Sala Sur.
- Sala Multimedia.

Los turnos permitidos son:

- Mañana.
- Tarde.
- Noche.

El estado inicial de una reserva es pendiente. Las operaciones de reemplazo completo que admiten el campo estado pueden establecer otro valor válido: pendiente o confirmada.

El campo `propietario` es obligatorio e inmutable. Se asigna desde la sesión del usuario autenticado al crear la reserva; no se acepta que el cliente determine libremente quién es su propietario.

Esta relación permite identificar qué cuenta creó cada reserva y aplicar las reglas de autorización antes de modificarla o eliminarla.

## 10. Relación entre usuarios y reservas

La relación entre ambos modelos se establece mediante el campo `propietario` de cada reserva, que almacena el identificador del usuario creador.

De esta manera, una cuenta puede tener varias reservas asociadas y cada reserva pertenece a una única cuenta.

Al crear una reserva, el servicio obtiene el identificador del usuario desde la sesión autenticada y lo utiliza para completar el campo `propietario`.

Para consultar los datos de la cuenta creadora se utiliza `populate()` de Mongoose, seleccionando únicamente el correo electrónico del usuario.

La consulta de autor está restringida al propietario de la reserva. Otros usuarios pueden consultar los datos públicos de la reserva, pero no acceder a la información de la cuenta creadora.

La aplicación no permite transferir la propiedad de una reserva mediante una modificación enviada desde el cliente.

## 11. Autenticación de usuarios

La aplicación incorpora un sistema de registro, inicio y cierre de sesión para identificar a los usuarios que realizan operaciones sobre las reservas.

La autenticación se implementa mediante sesiones administradas con `express-session` y almacenadas en MongoDB a través de `connect-mongo`.

### 11.1. Registro de usuarios

Los usuarios pueden crear una cuenta desde el formulario de registro o mediante la API.

Durante el registro se valida y normaliza el correo electrónico, y se comprueba que la contraseña cumpla las condiciones establecidas:

- El correo electrónico es obligatorio y debe tener un formato válido.
- La contraseña debe tener al menos 12 caracteres.
- Se controla que la contraseña no supere el límite de 72 bytes admitido por bcrypt.
- El correo electrónico debe ser único.

Las contraseñas no se almacenan directamente. Se utiliza `bcryptjs` para generar un hash con factor de costo 12.

Si el registro se realiza correctamente, se informa que la cuenta fue creada. El registro no inicia automáticamente una sesión.

### 11.2. Inicio de sesión

Para iniciar sesión, el usuario proporciona su correo electrónico y contraseña.

El servicio de usuarios busca la cuenta correspondiente y compara la contraseña recibida con el hash almacenado mediante bcrypt.

Cuando las credenciales son correctas:

1. Se regenera la sesión para evitar reutilizar el identificador anterior.
2. Se almacena en la sesión la información pública del usuario autenticado.
3. Se genera un nuevo token CSRF.
4. Se guarda la sesión en MongoDB.
5. Se responde según el tipo de solicitud: redirección en la interfaz web o respuesta JSON en la API.

Las credenciales incorrectas producen una respuesta de autenticación no autorizada.

### 11.3. Persistencia de las sesiones

Las sesiones se almacenan en la colección `sesiones` de MongoDB mediante `connect-mongo`.

La cookie de sesión se identifica con el nombre `reservas.sid` y tiene las siguientes características:

- `httpOnly`: impide que JavaScript del navegador acceda directamente a la cookie.
- `sameSite: "lax"`: establece una política de envío de cookies entre sitios.
- `secure`: se activa en producción para exigir HTTPS.
- `path: "/"`: permite utilizar la cookie en las distintas rutas de la aplicación.
- `maxAge`: una hora.

El almacenamiento en MongoDB permite conservar la sesión del lado del servidor aunque se reinicie el proceso de Node.js, mientras la sesión siga vigente.

### 11.4. Cierre de sesión

Al cerrar sesión se destruye la sesión almacenada y se limpia la cookie `reservas.sid`.

La interfaz web redirige al formulario de inicio de sesión. La API responde con estado `204 No Content`.

### 11.5. Protección de rutas autenticadas

El middleware `exigirSesion`, ubicado en `src/middleware/autenticacion.js`, controla el acceso a las operaciones que requieren un usuario autenticado.

Su comportamiento depende del tipo de solicitud:

- En la interfaz web, si no existe una sesión válida, redirige al usuario al inicio de sesión mediante una respuesta `303`.
- En la API, responde con estado `401 Unauthorized` y un mensaje JSON.

Este middleware comprueba que exista una sesión autenticada. La verificación de que el usuario sea propietario de una reserva se realiza posteriormente en el servicio correspondiente.

## 12. Propiedad de las reservas y control de permisos

Una de las principales incorporaciones de este trabajo práctico es el control de propiedad de las reservas.

Cada reserva tiene un campo `propietario`, que contiene una referencia al identificador del usuario que la creó.

Esta relación permite establecer que cada cuenta puede consultar las reservas públicas, pero solamente puede modificar, cambiar el estado o eliminar aquellas que le pertenecen.

### 12.1. Asignación del propietario

Al crear una reserva, el sistema obtiene el identificador del usuario desde la sesión autenticada.

El campo `propietario` no se recibe como dato confiable del formulario ni del cuerpo de una solicitud API. Se asigna desde el servidor.

De esta manera, un usuario no puede crear una reserva indicando el identificador de otra cuenta para apropiarse de ella.

Además, el campo está definido como obligatorio e inmutable en el esquema de Mongoose.

### 12.2. Comprobación de propiedad

El servicio `src/servicios/reservas-mongo.js` incorpora la comprobación de propiedad antes de realizar operaciones protegidas.

La verificación contempla las siguientes situaciones:

| Situación | Respuesta |
|---|---:|
| No existe una sesión autenticada | `401 Unauthorized` |
| El identificador de reserva no tiene un formato válido | `400 Bad Request` |
| La reserva no existe | `404 Not Found` |
| La reserva pertenece a otro usuario | `403 Forbidden` |
| La reserva pertenece al usuario autenticado | Se permite continuar con la operación, si los datos son válidos. |

Cuando la operación se rechaza por falta de permisos, se utiliza el mensaje:

`Solo la cuenta creadora puede realizar esta acción.`

### 12.3. Operaciones permitidas al propietario

El propietario puede realizar las siguientes operaciones:

- Consultar el detalle de su reserva.
- Modificar los datos completos mediante PUT.
- Actualizar la cantidad de personas o el estado mediante PATCH.
- Eliminar la reserva mediante DELETE.
- Consultar los datos de su cuenta creadora.

Las mismas reglas se aplican tanto a las operaciones realizadas desde la interfaz web como a las solicitudes de la API.

### 12.4. Protección de las operaciones de escritura

Las operaciones de modificación y eliminación utilizan filtros que incluyen el identificador de la reserva y el identificador de su propietario.

Esto evita que una solicitud pueda modificar o eliminar una reserva perteneciente a otra cuenta, incluso si se conoce su identificador.

La aplicación no confía únicamente en ocultar botones o enlaces de la interfaz: la autorización se comprueba también en el servidor.

### 12.5. Diferencia entre PUT y PATCH

El proyecto mantiene dos modalidades de actualización:

- **PUT:** reemplaza los datos de la reserva mediante una representación completa. Se validan los campos requeridos y sus valores.
- **PATCH:** permite actualizar parcialmente la reserva, pero únicamente admite los campos `personas` y `estado`.

En ambos casos se verifica la propiedad antes de efectuar la modificación.

La propiedad no puede cambiarse mediante ninguna de estas operaciones.

## 13. Consulta de la cuenta creadora

La aplicación incorpora una consulta específica para obtener información sobre el usuario que creó una reserva.

Se implementa mediante `populate()` de Mongoose, seleccionando únicamente el correo electrónico del propietario.

La información devuelta incluye el identificador de la reserva y el correo electrónico de la cuenta creadora. No se expone el hash de la contraseña ni otros datos privados de autenticación.

Esta consulta está restringida al propietario de la reserva:

- El propietario autenticado puede consultar los datos de su cuenta.
- Otro usuario autenticado recibe `403 Forbidden`.
- Una solicitud sin sesión recibe `401 Unauthorized`.

La restricción se aplica tanto en la interfaz web como en la API.

## 14. Protección CSRF

La aplicación incorpora protección contra ataques de falsificación de solicitudes entre sitios (CSRF, *Cross-Site Request Forgery*).

El objetivo es comprobar que las operaciones que modifican información hayan sido enviadas utilizando un token válido asociado a la sesión correspondiente.

La implementación se encuentra en `src/middleware/csrf.js`.

### 14.1. Generación del token

El token se genera mediante `randomBytes(32)` y se representa como una cadena hexadecimal de 64 caracteres.

Se almacena en la sesión del usuario y se utiliza para validar las solicitudes que modifican información.

El token se renueva al iniciar sesión, junto con la regeneración de la sesión.

### 14.2. Formularios de la interfaz web

Los formularios que realizan operaciones de escritura incluyen un campo oculto:

```html
<input type="hidden" name="_csrf" value="...">
```

El middleware obtiene el valor enviado en `_csrf` y lo compara con el token almacenado en la sesión.

Si el token falta o no es válido, la solicitud se rechaza con estado `403 Forbidden`.

### 14.3. Solicitudes de la API

En las solicitudes de escritura de la API, el token se envía mediante la cabecera:

```http
X-CSRF-Token: TOKEN
```

Para obtener un token se utiliza el endpoint:

```http
GET /api/auth/csrf
```

La respuesta proporciona el token asociado a la sesión y permite preparar las solicitudes posteriores.

### 14.4. Comparación segura y métodos excluidos

La comparación de los tokens se realiza mediante `timingSafeEqual`, evitando utilizar una comparación convencional de cadenas.

Los métodos `GET`, `HEAD` y `OPTIONS` están excluidos de la verificación, ya que no deben utilizarse para modificar información.

El middleware valida los tokens antes de permitir que las rutas de escritura procesen la solicitud.

### 14.5. Respuestas ante errores CSRF

Cuando la verificación falla:

- La API responde con estado `403 Forbidden` y un mensaje JSON.
- La interfaz web muestra una respuesta de error mediante la vista correspondiente.

El mensaje utilizado es:

`La verificación del formulario venció o no es válida. Volvé a abrirlo.`

Además, el middleware elimina el campo `_csrf` del cuerpo de la solicitud web una vez procesada la validación.

Esta protección se aplica a las operaciones de escritura tanto de la interfaz web como de la API.

## 15. Limitación de intentos de inicio de sesión

La aplicación utiliza `express-rate-limit` para limitar los intentos fallidos de autenticación y reducir la posibilidad de ataques de fuerza bruta sobre los formularios de inicio de sesión.

La configuración se encuentra en `src/middleware/limite-ingreso.js`.

Se establece el siguiente límite:

- Ventana de tiempo: 15 minutos.
- Máximo: 5 intentos fallidos.
- Los intentos exitosos no se contabilizan como fallidos.
- Se utiliza `standardHeaders: "draft-8"` para informar los límites mediante cabeceras HTTP.
- Se desactivan las cabeceras heredadas mediante `legacyHeaders: false`.

El mismo limitador se utiliza en las rutas de inicio de sesión de la interfaz web y de la API.

Cuando se supera el límite, la aplicación responde con estado `429 Too Many Requests`.

La respuesta se adapta al tipo de solicitud:

- En la interfaz web se muestra un mensaje informando que se deben esperar 15 minutos antes de volver a intentar.
- En la API se devuelve una respuesta JSON con el error correspondiente.

El control se aplica a los intentos fallidos, ya que las autenticaciones exitosas se excluyen del contador.

## 16. Cabeceras de seguridad con Helmet

El proyecto utiliza Helmet para configurar cabeceras HTTP que contribuyen a mejorar la seguridad de la aplicación.

La configuración se encuentra en `src/app.js`.

Entre las protecciones configuradas se incluyen:

- **Content-Security-Policy (CSP):** establece las fuentes de contenido permitidas para reducir riesgos asociados a la ejecución de contenido no autorizado.
- **X-Content-Type-Options:** evita que el navegador intente interpretar los recursos con un tipo de contenido diferente del declarado.
- **Cross-Origin-Opener-Policy:** establece restricciones sobre la relación entre el contexto de navegación y otros documentos de distinto origen.
- **Strict-Transport-Security (HSTS):** se configura para el entorno de producción, indicando al navegador que utilice HTTPS.

La política HSTS no se activa durante el desarrollo local, ya que el servidor se utiliza mediante HTTP.

La configuración de Helmet se integra con las vistas EJS y los recursos estáticos de la aplicación, manteniendo el funcionamiento de los formularios, las hojas de estilo y las imágenes.

## 17. Funcionalidades de la interfaz web

La aplicación ofrece una interfaz web desarrollada con EJS que permite gestionar las reservas y las cuentas de usuario.

### 17.1. Página de inicio

La página principal presenta la aplicación y proporciona acceso al listado de reservas y a las funcionalidades disponibles.

### 17.2. Registro e inicio de sesión

Los usuarios pueden crear una cuenta e iniciar sesión mediante formularios protegidos con tokens CSRF.

Una vez autenticados, la interfaz muestra el correo electrónico de la cuenta y habilita las opciones correspondientes a usuarios registrados.

### 17.3. Listado y consulta de reservas

El listado de reservas es público y permite consultar los registros almacenados.

Incluye filtros y opciones de ordenamiento y paginación:

- Búsqueda por estudiante.
- Filtro por sala.
- Orden por estudiante.
- Orden por cantidad de personas ascendente o descendente.
- Selección del límite de resultados por página.
- Navegación entre páginas.

También se puede acceder al detalle individual de cada reserva.

### 17.4. Creación de reservas

Los usuarios autenticados pueden acceder al formulario de alta.

El formulario solicita los datos del estudiante, correo electrónico, sala, fecha, turno y cantidad de personas.

El propietario no se selecciona desde la interfaz: el servidor lo asigna automáticamente a partir de la sesión autenticada.

### 17.5. Edición de reservas

El propietario puede acceder al formulario de edición y reemplazar los datos de su reserva.

La operación utiliza PUT y requiere enviar la información completa de la reserva, junto con un token CSRF válido.

### 17.6. Actualización del estado

El propietario puede cambiar el estado de una reserva entre:

- `pendiente`
- `confirmada`

Esta operación se realiza mediante PATCH y permite actualizar únicamente el estado.

### 17.7. Eliminación de reservas

La eliminación requiere una confirmación explícita mediante el formulario correspondiente.

La solicitud incluye el token CSRF y el valor de confirmación `confirmar=si`.

El servidor verifica la sesión y la propiedad antes de eliminar el registro.

### 17.8. Acciones según el propietario

La vista de detalle muestra las opciones de edición, cambio de estado, eliminación y consulta de autor únicamente cuando el usuario autenticado coincide con el propietario de la reserva.

Esta restricción visual mejora la experiencia de uso, pero no reemplaza la comprobación de permisos realizada en el servidor.

### 17.9. Vistas y componentes

Las plantillas se encuentran organizadas en `views/`:

- `views/auth/`: registro, inicio de sesión y confirmación de cuenta creada.
- `views/layouts/`: estructura general de las páginas.
- `views/partials/`: encabezado y pie de página compartidos.
- `views/reservas/`: listado, detalle, alta, edición, estado, eliminación y consulta del autor.
- `views/inicio.ejs`: página principal.
- `views/no-encontrado.ejs`: presentación de errores y solicitudes no completadas.

Los estilos se centralizan en `public/css/estilos.css`.

## 18. API REST

La aplicación incorpora una API REST que permite consultar y gestionar reservas mediante solicitudes HTTP.

Las rutas se organizan en:

- `src/rutas/auth.js`: registro, inicio, cierre de sesión y consulta de sesión.
- `src/rutas/reservas-api.js`: consulta y operaciones sobre reservas.

La API utiliza respuestas JSON y comparte los modelos, servicios, validaciones y reglas de autorización de la interfaz web.

### 18.1. Rutas de autenticación

| Método | Endpoint | Acceso | Función |
|---|---|---|---|
| GET | `/api/auth/csrf` | Público | Obtiene un token CSRF asociado a la sesión. |
| GET | `/api/auth/sesion` | Según sesión | Consulta la sesión actual. |
| POST | `/api/auth/registro` | Público | Registra una nueva cuenta. |
| POST | `/api/auth/login` | Público | Inicia sesión. |
| POST | `/api/auth/salir` | Según sesión | Cierra la sesión actual. |

Las rutas de inicio de sesión están protegidas por el limitador de intentos.

Las operaciones POST requieren un token CSRF válido.

### 18.2. Rutas de reservas

| Método | Endpoint | Acceso | Función |
|---|---|---|---|
| GET | `/api/reservas` | Público | Lista las reservas. |
| GET | `/api/reservas/consulta` | Público | Consulta reservas aplicando criterios de búsqueda. |
| GET | `/api/reservas/:id` | Público | Obtiene el detalle de una reserva. |
| GET | `/api/reservas/:id/autor` | Sesión y propietario | Consulta la cuenta creadora. |
| POST | `/api/reservas` | Sesión y CSRF | Crea una reserva. |
| PUT | `/api/reservas/:id` | Sesión, CSRF y propietario | Reemplaza una reserva completa. |
| PATCH | `/api/reservas/:id` | Sesión, CSRF y propietario | Actualiza parcialmente los campos permitidos. |
| DELETE | `/api/reservas/:id` | Sesión, CSRF y propietario | Elimina una reserva. |

Las operaciones de escritura requieren sesión y token CSRF válido.

Además, el servicio comprueba la propiedad de la reserva antes de permitir las modificaciones o eliminaciones.

### 18.3. Criterios de consulta

La ruta `/api/reservas/consulta` admite los siguientes parámetros:

| Parámetro | Función |
|---|---|
| `q` | Busca por nombre del estudiante. |
| `sala` | Filtra por sala. |
| `orden` | Define el criterio de ordenamiento. |
| `pagina` | Indica la página solicitada. |
| `limite` | Define la cantidad máxima de resultados por página. |

Los criterios admitidos se validan en `src/servicios/criterios-reservas.js`.

Se establecen límites para los valores recibidos y se rechazan parámetros no permitidos o valores con tipos incorrectos.

Los criterios de ordenamiento admitidos son:

- `estudiante`
- `personas-asc`
- `personas-desc`

La paginación utiliza por defecto la página 1 y un límite de 2 resultados, con un máximo de 20 resultados por página.

### 18.4. Validación de solicitudes de escritura

Las operaciones de creación y modificación utilizan middleware específico para validar los datos recibidos.

- POST valida los campos necesarios para crear una reserva.
- PUT exige una representación completa y valida todos los campos admitidos.
- PATCH permite modificar únicamente `personas` y `estado`.

Los campos adicionales no permitidos son rechazados según las reglas de cada operación.

El campo `propietario` no puede establecerse ni modificarse desde las solicitudes del cliente.

### 18.5. Respuestas y códigos HTTP

La API utiliza los códigos de estado HTTP para informar el resultado de cada operación.

| Código | Significado |
|---|---|
| `200 OK` | Consulta o modificación realizada correctamente. |
| `201 Created` | Reserva o cuenta creada correctamente. |
| `204 No Content` | Operación completada sin contenido de respuesta, como el cierre de sesión o la eliminación. |
| `400 Bad Request` | Datos inválidos o solicitud incorrecta. |
| `401 Unauthorized` | Falta una sesión autenticada o las credenciales no son válidas. |
| `403 Forbidden` | Solicitud rechazada por falta de permisos o por una verificación CSRF inválida. |
| `404 Not Found` | Recurso inexistente o ruta no encontrada. |
| `409 Conflict` | Conflicto al registrar una cuenta, por ejemplo, cuando el correo electrónico ya existe. |
| `429 Too Many Requests` | Se superó el límite de intentos de inicio de sesión. |
| `500 Internal Server Error` | Error interno no previsto.

## 19. Validaciones y manejo de errores

La aplicación utiliza middleware y servicios específicos para validar los datos recibidos y centralizar el tratamiento de errores.

Las validaciones se aplican tanto a las solicitudes de la interfaz web como a las de la API REST.

### 19.1. Validación de reservas

El middleware `src/middleware/reservas.js` valida los datos necesarios para crear una reserva.

Se comprueban los siguientes campos:

- Nombre del estudiante.
- Correo electrónico.
- Sala seleccionada.
- Fecha.
- Turno.
- Cantidad de personas.

La cantidad de personas debe ser un número entero entre 1 y 6.

Las salas y los turnos deben pertenecer a los valores permitidos por la aplicación.

El campo `propietario` no se acepta como dato enviado por el cliente, ya que se obtiene desde la sesión autenticada.

### 19.2. Validación de modificaciones

El middleware `src/middleware/cambios-reservas.js` establece reglas específicas para PUT y PATCH.

- PUT valida la representación completa de la reserva, incluyendo el estado.
- PATCH admite únicamente los campos `personas` y `estado`.
- Se rechazan los campos adicionales no permitidos.
- La cantidad de personas debe ser un entero entre 1 y 6.
- El estado debe ser `pendiente` o `confirmada`.

Estas validaciones se realizan antes de ejecutar las operaciones correspondientes en MongoDB.

### 19.3. Validación de criterios de consulta

El servicio `src/servicios/criterios-reservas.js` controla los parámetros utilizados para filtrar, ordenar y paginar resultados.

Se validan los parámetros permitidos, sus tipos y sus rangos.

Los criterios admitidos son `q`, `sala`, `orden`, `pagina` y `limite`.

No se aceptan parámetros adicionales ni valores que no cumplan las condiciones establecidas.

### 19.4. Manejo centralizado de errores

El middleware `src/middleware/errores.js` centraliza el tratamiento de errores de la aplicación.

Se contemplan, entre otros:

- Errores de validación de datos.
- Identificadores con formato incorrecto.
- Recursos inexistentes.
- Falta de autenticación.
- Falta de permisos sobre una reserva.
- Errores de solicitudes JSON mal formadas.
- Errores internos no previstos.

La respuesta se adapta al tipo de solicitud:

- En la API se devuelve una respuesta JSON con el código HTTP correspondiente.
- En la interfaz web se utilizan las vistas para informar el problema y, cuando corresponde, permitir que el usuario vuelva a intentar la operación.

La aplicación evita exponer información interna sensible en los mensajes de error.

## 20. Persistencia de datos

La aplicación utiliza MongoDB Atlas para conservar la información de usuarios y reservas.

A diferencia de un almacenamiento temporal en memoria, los registros permanecen disponibles después de detener y volver a iniciar el servidor.

La persistencia comprende:

- **Usuarios:** cuentas registradas y sus hashes de contraseña.
- **Reservas:** datos de las reservas y referencias a sus propietarios.
- **Sesiones:** información de las sesiones almacenada mediante `connect-mongo`.

La aplicación se conecta a MongoDB antes de comenzar a escuchar solicitudes HTTP.

Durante la inicialización también se prepara el modelo de usuarios mediante `Usuario.init()` y se crea el servicio de reservas conectado a MongoDB.

### 20.1. Consulta de reservas almacenadas

El proyecto incluye el script `scripts/listar-reservas.js`, que permite consultar los registros existentes y mostrarlos en una tabla en la terminal.

Se ejecuta mediante:

```bash
node --env-file=.env scripts/listar-reservas.js
```

Este procedimiento permite comprobar los datos almacenados directamente en la base de datos, sin realizar modificaciones sobre ellos.

### 20.2. Persistencia de las sesiones

Las sesiones se almacenan en la colección `sesiones`.

De esta manera, el estado de autenticación no depende exclusivamente de la memoria del proceso de Node.js.

Al reiniciar el servidor, una sesión vigente puede recuperarse mediante la cookie correspondiente, siempre que no haya vencido ni haya sido destruida.

## 21. Registro y seguimiento de solicitudes

El proyecto incorpora middleware para identificar y registrar las solicitudes HTTP.

La implementación se encuentra en `src/middleware/solicitudes.js`.

Cada solicitud recibe un identificador propio, con el formato:

`BIB-0001`

También se registra su duración, lo que permite observar información útil para el seguimiento de las operaciones.

Se incluyen datos como:

- Método HTTP.
- URL solicitada.
- Código de estado de la respuesta.
- Duración de la solicitud en milisegundos.
- Identificador de solicitud.

Además, Morgan registra las solicitudes HTTP. Utiliza el formato `dev` durante el desarrollo y `combined` en producción.

Estos mecanismos facilitan el diagnóstico de errores y el seguimiento de las solicitudes realizadas a la aplicación.

## 22. Controles de calidad y dependencias

El proyecto incluye herramientas para verificar la consistencia del código y controlar sus dependencias.

### 22.1. Prettier

Se utiliza Prettier para mantener un formato uniforme en los archivos JavaScript de `src` y `scripts`.

El comando para aplicar el formato es:

```bash
npm run format
```

Para comprobarlo sin modificar los archivos:

```bash
npm run format:check
```

### 22.2. ESLint

Se utiliza ESLint con la configuración recomendada de JavaScript para analizar los archivos de código fuente y detectar problemas estáticos.

El comando es:

```bash
npm run lint
```

La configuración se encuentra en `eslint.config.js` y utiliza CommonJS.

### 22.3. Comprobación general

El proyecto reúne las comprobaciones de formato y análisis estático en un único comando:

```bash
npm run check
```

Este comando ejecuta:

1. `npm run format:check`
2. `npm run lint`

### 22.4. Auditoría de dependencias

Se utiliza el comando:

```bash
npm audit
```

para consultar las vulnerabilidades conocidas de las dependencias instaladas.

Durante el desarrollo se actualizaron `connect-mongo` y `mongodb` para resolver vulnerabilidades detectadas en versiones anteriores.

La versión actualizada de las dependencias fue comprobada mediante la auditoría, que informó cero vulnerabilidades.

## 23. Scripts disponibles

| Comando | Función |
|---|---|
| `npm start` | Inicia `src/index.js` utilizando las variables disponibles en el entorno. |
| `npm run start:local` | Inicia la aplicación cargando las variables del archivo `.env`. |
| `npm run format` | Formatea los archivos de `src` y `scripts`. |
| `npm run format:check` | Comprueba el formato de los archivos de `src` y `scripts`. |
| `npm run lint` | Ejecuta ESLint sobre los directorios `src` y `scripts`. |
| `npm run check` | Ejecuta la comprobación de formato y lint. |

**Scripts auxiliares:**

```bash
node --env-file=.env scripts/comprobar-conexion.js
node --env-file=.env scripts/crear-reservas.js
node --env-file=.env scripts/listar-reservas.js
node --env-file=.env scripts/validar-reserva.js
```

- `comprobar-conexion.js`: establece y cierra una conexión con MongoDB para verificar su disponibilidad.
- `crear-reservas.js`: script heredado de una versión anterior. Su implementación todavía no contempla el campo obligatorio `propietario` del modelo actual de reservas.
- `listar-reservas.js`: consulta las reservas almacenadas en MongoDB y muestra sus datos mediante una tabla en la terminal - no contempla el campo obligatorio propietario.
- `validar-reserva.js`: script heredado de una versión anterior. Su implementación todavía no está adaptada al esquema actual de reservas, que requiere el campo `propietario` y almacena la fecha como texto.

Los scripts heredados se conservan en el repositorio como parte de la estructura del proyecto, pero no se consideran procedimientos de comprobación funcional de la versión actual.

## 24. Alcance del trabajo

El trabajo práctico implementa un sistema de reservas con autenticación de usuarios, control de propiedad y protección de las operaciones de escritura.

Las funcionalidades principales incluyen:

- Registro, inicio y cierre de sesión.
- Almacenamiento de contraseñas mediante hashes.
- Persistencia de usuarios, reservas y sesiones en MongoDB.
- Asignación automática del propietario al crear una reserva.
- Control de permisos para modificar, actualizar el estado y eliminar reservas.
- Consulta restringida de la cuenta creadora.
- Protección CSRF para formularios web y solicitudes API.
- Limitación de intentos fallidos de inicio de sesión.
- Configuración de cabeceras de seguridad mediante Helmet.
- Interfaz web y API REST.
- Validación de datos y manejo centralizado de errores.
- Registro y seguimiento de solicitudes HTTP.

El proyecto se limita a las funcionalidades solicitadas para este trabajo práctico. No incorpora administración de roles, recuperación de contraseñas, autenticación mediante JWT ni otros mecanismos que no forman parte de su alcance.

---

**Documentación complementaria:** el archivo `EVIDENCIAS-TP15.md` contiene el detalle de las comprobaciones realizadas, con los datos utilizados, las solicitudes enviadas, los códigos de respuesta y las verificaciones posteriores.