# 📁 Estructura del proyecto

Todo el código vive dentro de la carpeta `src/`.

```
src/
├── pages/        # Una página por ruta (Home, PLP, PDP, Carrito...)
├── components/   # Piezas reutilizables, agrupadas por sección
├── datos/        # Conexión con la API (api.ts), carrito, planes de suscripción y tipos
├── hooks/        # Hooks propios (useEstadoGuardado → localStorage)
├── assets/       # Imágenes
├── App.tsx       # Todas las rutas
└── main.tsx      # Punto de entrada
```

## ¿Qué hay en cada lugar?

| Carpeta / archivo | Qué contiene |
|-------------------|--------------|
| `pages/` | Cada **página completa** del sitio, una por ruta. PLP = lista de productos (catálogo) y PDP = detalle de un producto |
| `components/` | **Piezas reutilizables** (tarjetas, botones, encabezado...) ordenadas por sección, para no repetir código |
| `datos/` | Todo lo relacionado con **datos**: la conexión con el backend (`api.ts`), el carrito, los planes de suscripción y los tipos de TypeScript |
| `hooks/` | **Hooks propios**. Por ejemplo, `useEstadoGuardado` guarda información en el `localStorage` del navegador |
| `assets/` | **Imágenes** del proyecto |
| `App.tsx` | Define **todas las rutas** del sitio (ver [[Paginas-y-rutas]]) |
| `main.tsx` | **Punto de entrada**: es lo primero que se ejecuta al abrir la aplicación |

## ¿Cómo se conectan las piezas?

1. `main.tsx` arranca la aplicación y carga `App.tsx`.
2. `App.tsx` decide, según la ruta, qué página de `pages/` mostrar.
3. Cada página se arma con piezas de `components/`.
4. Cuando una página necesita datos (productos, productores...), los pide a través de `datos/api.ts` (ver [[API]]).

## Convenciones de nombres

- Componentes en **PascalCase** (`TarjetaPlan`).
- Archivos en **snake_case** (`tarjeta_plan.tsx`).

Más detalles en [[Flujo-de-trabajo]].
