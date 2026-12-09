# 🗺️ Páginas y rutas

Una **ruta** es la dirección que aparece en el navegador después del dominio. Todas se definen en `src/App.tsx`.

## Páginas públicas

| Ruta | Página |
|------|--------|
| `/` | Home |
| `/catalogo` | Catálogo (PLP) |
| `/producto/:id` | Detalle de producto (PDP) |
| `/productores` | Productores |
| `/productores/:id` | Perfil de un productor |
| `/carrito` | Carrito |
| `/checkout` | Pago |
| `/suscripcion` | Suscripción |
| `/cuenta` | Mi cuenta (crear cuenta / iniciar sesión) |
| `/categorias` | Categorías (solo ver) |

## Páginas de administración (solo rol ADMIN)

| Ruta | Página |
|------|--------|
| `/admin/productos` | CRUD de productos |
| `/admin/categorias` | CRUD de categorías |
| `/admin/proveedores` | CRUD de productores |
| `/admin/usuarios` | CRUD de usuarios |

> **CRUD** significa Crear, Leer (*Read*), Actualizar y Borrar (*Delete*): las cuatro acciones básicas sobre los datos.

## Detalles útiles

- En `/producto/:id` y `/productores/:id`, **`:id`** es un número que cambia según el producto o productor (por ejemplo, `/producto/3`).
- Si alguien escribe una ruta `/admin/...` sin ser administrador, el sitio lo redirige a `/cuenta`. Cómo funciona esto está en [[Cuentas-y-administracion]].
