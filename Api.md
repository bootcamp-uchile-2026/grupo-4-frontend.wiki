# 🔌 API (backend)

El frontend consume la API **LaSobremesa API**.

- **URL base:** http://13.184.190.150:3000/
- **Documentación (Swagger):** http://13.184.190.150:3000/api

> La conexión con la API está centralizada en `src/datos/api.ts`.

## Endpoints que usa cada página

| Página | Endpoint | Cómo se usa |
|--------|----------|-------------|
| Catálogo | `GET /productos`, `GET /proveedores`, `GET /categorias` | Filtros por categoría y productor (`?categoria=1&productor=2`) |
| Home | `GET /categorias`, `GET /productos/top-ventas`, `GET /proveedores` | Categorías principales, productos y productores destacados |
| Producto | `GET /productos/{id}`, `GET /proveedores/{id}`, `GET /categorias/{id}` | Ficha del producto con "Agregar al carrito" |
| Productores | `GET /proveedores` | Se cargan solos al abrir la página |
| Productor | `GET /proveedores/{id}`, `GET /productos?proveedorId={id}` | Perfil y sus productos con "Agregar" |
| Admin | `POST /productos/{id}/imagenes`, `POST /proveedores/{id}/imagenes` | Subir fotos (archivo con FormData) |
| Suscripción | `GET /suscripciones` | Se cargan solos; si viene vacía, se usan los planes locales |
| Categorías | `GET /categorias` | Lista pública de categorías |
| Mi cuenta | `POST /registro` | Crear cuenta (siempre rol CLIENTE) |
| Mi cuenta | `POST /autenticacion/login` | Iniciar sesión; devuelve `{ access_token }` (dura 15 minutos) |
| Mi cuenta | `GET /usuarios/me` | Datos de quien inició sesión (nombre, apellido, email, rol) |
| Admin | `/productos`, `/categorias`, `/proveedores`, `/usuarios` | CRUD completo con `Authorization: Bearer <token>` (solo rol ADMIN) |

## Conceptos para entender la tabla

- **`GET`** pide datos; **`POST`** crea algo nuevo; **`PATCH`** modifica; **`DELETE`** borra.
- **`{id}`** se reemplaza por el número del elemento (por ejemplo, `/productos/5`).
- **`?categoria=1&productor=2`** son *filtros*: se agregan al final de la dirección para pedir solo parte de los datos.
- **Token (`access_token`)**: una "llave" temporal que entrega el backend al iniciar sesión. Se envía en cada acción de administración. Más en [[Cuentas-y-administracion]].
