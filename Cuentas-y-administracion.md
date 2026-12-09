# 🔐 Cuentas y panel de administración

Hay **un solo ingreso** para todas las personas, en `/cuenta` (también aparece en Checkout y Suscripción).

Las cuentas creadas desde la web quedan siempre con rol **CLIENTE**. Solo un **ADMIN** puede cambiar roles.

## Cómo funciona, paso a paso

1. **Crear cuenta o iniciar sesión.** En `/cuenta` hay un enlace para pasar de una opción a la otra ("Inicia sesión" / "Crea una"). Crear una cuenta llama a `POST /registro`.
2. **Login.** La función `iniciarSesion()` (en `src/datos/api.ts`) hace dos cosas:
   - llama a `POST /autenticacion/login` y recibe un `access_token`;
   - llama a `GET /usuarios/me` con ese token y obtiene nombre, apellido, email y rol.
3. **La app guarda al usuario** (con su rol y token) y lo saluda, por ejemplo "Hola, Camilo".
4. **Si el rol es ADMIN**, el encabezado muestra el menú **Administrar** (Productos / Categorías / Productores / Usuarios) y el menú de Mi cuenta incluye "🔐 Panel de administración".
5. **Protección de rutas.** Si alguien escribe `/admin/productos` sin ser ADMIN, el componente `RutaAdmin` lo redirige a `/cuenta`.
6. **Acciones del panel.** Cada acción envía `Authorization: Bearer <token>`:
   - Crear → `POST`
   - Editar → `PATCH /…/id`
   - Borrar → `DELETE /…/id`
7. **Expiración.** El token dura **15 minutos**. Pasado ese tiempo, el backend responde 401 y el sitio muestra "Tu sesión expiró…".

## Diagrama del flujo

```
Crear cuenta ── POST /registro (rol CLIENTE) ──┐
      ↕ (enlace "Inicia sesión" / "Crea una") │
Iniciar sesión ────────────────────────────────┤
                                               ▼
                    iniciarSesion() en datos/api.ts
                       ├─ POST /autenticacion/login → { access_token }
                       └─ GET /usuarios/me (con el token) → nombre, apellido, email, rol
                                               ▼
                    App guarda el usuario (con rol y token) → "Hola, Camilo"
                                               │
                    ¿rol === "ADMIN"? → el header muestra "Administrar ▼"
                                         (Productos / Categorías / Productores / Usuarios)
                                         y el menú de Mi cuenta, "🔐 Panel de administración"

Alguien escribe /admin/productos
   └─ RutaAdmin: ¿no hay usuario o su rol no es ADMIN? → <Navigate to="/cuenta" />

Dentro del panel, cada acción envía "Authorization: Bearer <token>"
   ├─ Crear  → POST
   ├─ Editar → PATCH /…/id
   ├─ Borrar → DELETE /…/id
   └─ Después de 15 min → 401 → "Tu sesión expiró…"
```

Los endpoints se explican en [[API]] y las rutas en [[Paginas-y-rutas]].
