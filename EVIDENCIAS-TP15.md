# EVIDENCIAS – TP15: Reservas de salas con autenticación y permisos

## 1. Registro, inicio y cierre de sesión

Se verificó el funcionamiento de la autenticación mediante la API REST y la interfaz web.

### 1.1. Registro de usuario mediante API

Se realizó una solicitud:

```http
POST /api/auth/registro
```

Con los datos de una cuenta ficticia:

```json
{
  "email": "prueba.tp15@ejemplo.com",
  "clave": "[valor omitido]"
}
```

**Resultado obtenido:**

- Código HTTP: `201 Created`.
- La respuesta incluyó el identificador y el correo electrónico del usuario.
- No se expuso el campo `claveHash`.
- La cuenta quedó registrada en MongoDB.

### 1.2. Consulta de sesión sin autenticación

Después del registro se consultó:

```http
GET /api/auth/sesion
```

**Resultado obtenido:**

- Código HTTP: `401 Unauthorized`.
- La cuenta estaba registrada, pero todavía no había iniciado sesión.

Esto demuestra que el registro no genera automáticamente una sesión autenticada.

### 1.3. Inicio de sesión mediante API

Se realizó una solicitud:

```http
POST /api/auth/login
```

**Resultado obtenido:**

- Código HTTP: `200 OK`.
- Se inició una sesión autenticada.
- Se obtuvo una cookie de sesión.
- Se renovó el token CSRF asociado a la sesión.

Luego se consultó nuevamente:

```http
GET /api/auth/sesion
```

Se obtuvo `200 OK`, con los datos públicos de la cuenta autenticada.

### 1.4. Cierre de sesión mediante API

Se ejecutó:

```http
POST /api/auth/salir
```

**Resultado obtenido:**

- Código HTTP: `204 No Content`.
- La sesión fue destruida.
- Se limpió la cookie de sesión.

### 1.5. Inicio y cierre de sesión desde la interfaz web

También se realizaron pruebas de autenticación desde el navegador utilizando las siguientes cuentas:

| Cuenta | Operaciones comprobadas |
|---|---|
| `mariela@ejemplo.com` | Inicio y cierre de sesión |
| `marcos@ejemplo.com` | Inicio y cierre de sesión |

**Resultados observados:**

- Ambas cuentas pudieron iniciar sesión desde el formulario web.
- La interfaz mostró la cuenta autenticada.
- Se habilitaron las opciones correspondientes a usuarios con sesión iniciada.
- Se pudo cerrar la sesión desde la interfaz.
- Después del cierre, la aplicación volvió al estado de usuario no autenticado.

**Conclusión:** se comprobó el registro mediante API y el funcionamiento del inicio y cierre de sesión tanto mediante API como desde la interfaz web.

---

## 2. Control de propiedad de las reservas

Se verificó que cada usuario puede modificar y eliminar sus propias reservas, pero no las pertenecientes a otra cuenta.

### 2.1. Cuentas utilizadas

| Usuario | Correo electrónico | ID de usuario |
|---|---|---|
| Mariela | `mariela@ejemplo.com` | `6b16deed530b7887aa523845` |
| Marcos | `marcos@ejemplo.com` | `6b16df55530b7887aa523846` |

### 2.2. Reservas permanentes utilizadas

| Propietario | Sala | Fecha | Turno | Personas | Estado | ID de reserva |
|---|---|---|---|---:|---|---|
| Mariela | Sala Norte | 2026-12-11 | Tarde | 3 | confirmada | `6b1aa404b205d72a6557e12f` |
| Marcos | Sala Multimedia | 2026-12-11 | Mañana | 5 | pendiente | `6b1aa4e2b205d72a6557e130` |

### 2.3. Pruebas de autorización

Se realizaron las siguientes comprobaciones:

1. Marcos modificó su propia reserva mediante PUT. La operación respondió `200 OK`.
2. Se intentó modificar una reserva de otro usuario. La respuesta fue `403 Forbidden`.
3. Se intentó modificar parcialmente una reserva ajena mediante PATCH. La respuesta fue `403 Forbidden`.
4. Se intentó eliminar una reserva ajena. La respuesta fue `403 Forbidden`.
5. Se consultó nuevamente la reserva ajena y se comprobó que sus datos permanecían intactos.
6. El propietario eliminó una reserva temporal propia. La respuesta fue `204 No Content`.
7. Se consultó posteriormente esa reserva y se obtuvo `404 Not Found`.

También se comprobaron los siguientes casos:

| Situación | Resultado |
|---|---:|
| Solicitud sin sesión | `401 Unauthorized` |
| Identificador con formato inválido | `400 Bad Request` |
| Identificador válido de una reserva inexistente | `404 Not Found` |

**Conclusión:** el servidor verifica la propiedad antes de permitir las operaciones de modificación y eliminación. La restricción no depende únicamente de los controles visuales de la interfaz.

---

## 3. Consulta de los datos del autor

Se comprobó el acceso a la información del usuario creador de una reserva mediante la ruta:

```http
GET /api/reservas/:id/autor
```

### 3.1. Resultados obtenidos

| Solicitante | Reserva consultada | Resultado |
|---|---|---:|
| Marcos, propietario | Su propia reserva | `200 OK` |
| Mariela, no propietaria | Reserva de Marcos | `403 Forbidden` |
| Usuario sin sesión | Reserva protegida | `401 Unauthorized` |

En la respuesta autorizada se obtuvo el identificador de la reserva y el correo electrónico del propietario.

Se verificó que no se expusiera el campo `claveHash`.

**Conclusión:** la aplicación permite consultar los datos del autor únicamente al propietario autenticado, utilizando la relación entre reservas y usuarios mediante `populate()`.

---

## 4. Protección CSRF

Se verificó la protección de formularios web y solicitudes de API mediante tokens CSRF.

### 4.1. Pruebas mediante Postman

| Operación | Resultado |
|---|---:|
| GET `/api/auth/csrf` | `200 OK` |
| POST de creación con token válido | `201 Created` |
| PATCH sin encabezado CSRF | `403 Forbidden` |
| GET posterior a PATCH rechazado | Datos sin modificaciones |
| PUT con token válido | `200 OK` |
| PATCH con token válido | `200 OK` |
| DELETE con token válido | `204 No Content` |
| GET posterior a DELETE | `404 Not Found` |
| PATCH anónimo con token válido | `401 Unauthorized` |
| PATCH de reserva ajena con token válido | `403 Forbidden` |

### 4.2. Prueba desde el navegador

Se realizó una modificación de estado mediante un formulario web con token CSRF válido.

**Resultado obtenido:**

- Código HTTP: `303 See Other`.
- La operación fue procesada y se produjo la redirección correspondiente.

Posteriormente se quitó el campo oculto `_csrf` del formulario y se repitió la operación.

**Resultado obtenido:**

- Código HTTP: `403 Forbidden`.
- El servidor rechazó la solicitud.
- El estado de la reserva permaneció sin cambios.

**Conclusión:** las operaciones que modifican información requieren un token CSRF válido. La ausencia del token impide la escritura, y disponer de un token no reemplaza los controles de autenticación y propiedad.

---

## 5. Limitación de intentos de inicio de sesión

Se comprobó el limitador de intentos configurado para el acceso web y la API.

### 5.1. Configuración

| Parámetro | Valor |
|---|---|
| Ventana de tiempo | 15 minutos |
| Límite | 5 intentos fallidos |
| Intentos exitosos | No se contabilizan |
| Respuesta al superar el límite | `429 Too Many Requests` |

### 5.2. Resultados observados

Se realizaron intentos de inicio de sesión con credenciales incorrectas.

| Intento | Respuesta |
|---:|---:|
| 1 | `401 Unauthorized` |
| 2 | `401 Unauthorized` |
| 3 | `401 Unauthorized` |
| 4 | `401 Unauthorized` |
| 5 | `401 Unauthorized` |
| 6 | `429 Too Many Requests` |

La comprobación se realizó tanto desde el formulario web como mediante la API.

Se observó que la respuesta web muestra el mensaje de limitación y que la API devuelve una respuesta JSON. También se verificaron las cabeceras relacionadas con el límite de solicitudes y el tiempo de espera.

**Conclusión:** el limitador restringe los intentos fallidos de autenticación y protege los dos mecanismos de ingreso.

---

## 6. Cabeceras de seguridad con Helmet

Se verificó la configuración de Helmet mediante las respuestas HTTP de la aplicación.

### 6.1. Cabeceras observadas

| Cabecera | Resultado |
|---|---|
| `Content-Security-Policy` | Presente |
| `X-Content-Type-Options` | `nosniff` |
| `Cross-Origin-Opener-Policy` | `same-origin` |
| `Strict-Transport-Security` | No presente en desarrollo local |

La ausencia de `Strict-Transport-Security` en el entorno local es esperada, ya que su configuración está condicionada al entorno de producción.

También se comprobó el funcionamiento de los recursos de la interfaz: hojas de estilo, imágenes SVG, favicon y formularios.

**Conclusión:** Helmet aplica las cabeceras de seguridad configuradas y la política CSP no impide el funcionamiento normal de la aplicación.

---

## 7. Persistencia de datos y sesiones en MongoDB

Se verificó la conexión con MongoDB Atlas y la persistencia de los datos.

### 7.1. Comprobación de conexión

Se ejecutó:

```bash
node --env-file=.env scripts/comprobar-conexion.js
```

**Resultado obtenido:**

```text
Conexión con MongoDB establecida
```

### 7.2. Comprobación de persistencia de sesiones

Se realizaron los siguientes pasos:

1. Se inició sesión con la cuenta `mariela@ejemplo.com`.
2. Se consultó `GET /api/auth/sesion` y se obtuvo `200 OK`.
3. Se reinició el servidor.
4. Se volvió a consultar el mismo endpoint utilizando la misma cookie de sesión.
5. Se obtuvo nuevamente `200 OK` con la cuenta de Mariela.

### 7.3. Comprobación de reservas almacenadas

Se ejecutó:

```bash
node --env-file=.env scripts/listar-reservas.js
```

Se verificó que MongoDB contenía las dos reservas permanentes:

| Estudiante | Email | Sala | Fecha | Turno | Personas | Estado |
|---|---|---|---|---|---|---:|
| Mariela Ejemplo | `mariela@ejemplo.com` | Sala Norte | 2026-12-11 | Tarde | 3 | confirmada |
| Marcos Ejemplo | `marcos@ejemplo.com` | Sala Multimedia | 2026-12-11 | Mañana | 5 | pendiente |

**Conclusión:** las reservas y las sesiones se almacenan en MongoDB Atlas. La sesión autenticada puede recuperarse después de reiniciar el servidor.

---

## 8. Operaciones de la API REST

Se verificaron las operaciones principales de la API utilizando Postman, sesiones autenticadas y tokens CSRF.

### 8.1. Resultados obtenidos

| Método | Operación | Resultado |
|---|---|---:|
| GET | Consultar reservas | `200 OK` |
| GET | Consultar sesión autenticada | `200 OK` |
| POST | Registrar usuario | `201 Created` |
| POST | Iniciar sesión | `200 OK` |
| POST | Crear reserva | `201 Created` |
| PUT | Reemplazar reserva propia | `200 OK` |
| PATCH | Modificar reserva propia | `200 OK` |
| DELETE | Eliminar reserva propia | `204 No Content` |
| GET | Consultar reserva eliminada | `404 Not Found` |
| POST | Cerrar sesión | `204 No Content` |

### 8.2. Asignación automática del propietario

Para la creación de una reserva se envió un cuerpo JSON sin el campo `propietario`.

El servidor asignó automáticamente el usuario autenticado como propietario, tomando la información de la sesión.

### 8.3. Comprobación de restricciones

También se verificaron las respuestas de rechazo ante operaciones:

- Sin sesión.
- Sin token CSRF.
- Sobre reservas pertenecientes a otra cuenta.

**Conclusión:** la API implementa las operaciones CRUD y aplica los controles de autenticación, CSRF y propiedad correspondientes.

---

## 9. Funcionamiento de la interfaz web

Se comprobó el funcionamiento de las principales vistas y formularios desde el navegador.

### 9.1. Funcionalidades verificadas

| Funcionalidad | Comprobación |
|---|---|
| Registro | Creación de cuentas desde el formulario web |
| Inicio de sesión | Acceso con las cuentas de Marcos y Mariela |
| Cierre de sesión | Finalización de la sesión desde la interfaz |
| Listado | Consulta pública de reservas |
| Detalle | Visualización de los datos de una reserva |
| Edición | Acceso a las acciones propias |
| Control de propiedad | Ocultamiento de acciones para reservas ajenas |
| Cambio de estado | Actualización mediante formulario protegido |
| Eliminación | Confirmación y protección CSRF |

### 9.2. Comprobación de permisos en la interfaz

Se verificó que:

- Marcos puede visualizar su reserva y acceder a sus acciones.
- Marcos puede visualizar la reserva de Mariela, pero no dispone de sus acciones de modificación.
- Mariela puede acceder a las acciones de su propia reserva.
- La modificación mediante formulario funciona con un token CSRF válido.
- Al quitar el campo `_csrf`, el servidor rechaza la operación con `403 Forbidden`.

**Conclusión:** la interfaz web permite consultar las reservas y ofrece las acciones de gestión correspondientes al usuario autenticado y propietario.

---

## 10. Controles finales del proyecto

Se ejecutaron los controles de formato, calidad del código, dependencias y conexión con la base de datos.

### 10.1. Formato y análisis estático

Se ejecutaron:

```bash
npm run format
npm run check
```

**Resultado obtenido:** ejecución satisfactoria, sin errores de formato ni de ESLint.

### 10.2. Auditoría de dependencias

Se ejecutó:

```bash
npm audit
```

**Resultado obtenido:**

```text
found 0 vulnerabilities
```

Durante la revisión se actualizaron `connect-mongo` y `mongodb`, y se corrigió la importación de `MongoStore` para mantener la compatibilidad con la versión instalada.

### 10.3. Conexión con MongoDB

Se ejecutó:

```bash
node --env-file=.env scripts/comprobar-conexion.js
```

**Resultado obtenido:**

```text
Conexión con MongoDB establecida
```

### 10.4. Inicio de la aplicación

Se ejecutó:

```bash
node --env-file=.env src/index.js
```

**Resultado obtenido:**

```text
Aplicación disponible en http://localhost:3000
```

También se verificó que los endpoints de CSRF, inicio de sesión y consulta de sesión respondieran correctamente después de la actualización de dependencias.

**Conclusión:** el proyecto supera los controles de formato, lint, auditoría de dependencias, conexión con MongoDB y arranque de la aplicación.

---

## Conclusión general de las evidencias

Las comprobaciones realizadas permiten verificar el funcionamiento de las principales características incorporadas en el TP15:

- Registro y autenticación de usuarios.
- Gestión de sesiones persistidas en MongoDB.
- Asignación y control de propiedad de las reservas.
- Restricción de operaciones sobre reservas ajenas.
- Consulta protegida de los datos del autor.
- Protección CSRF en formularios web y solicitudes de API.
- Limitación de intentos fallidos de inicio de sesión.
- Configuración de cabeceras de seguridad mediante Helmet.
- Funcionamiento de la interfaz web y de la API REST.
- Persistencia de datos y controles de calidad del proyecto.

Los resultados documentados corresponden a las comprobaciones efectivamente realizadas durante el desarrollo y la revisión del TP15.