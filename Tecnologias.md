# 🛠️ Tecnologías

Estas son las herramientas que usa el proyecto. Las versiones salen del archivo `package.json`.

| Herramienta | Versión | ¿Para qué sirve en este proyecto? |
|-------------|---------|-----------------------------------|
| [React](https://react.dev) | 19 | Construir la interfaz con **componentes**: piezas reutilizables como una tarjeta de producto o el encabezado |
| [TypeScript](https://www.typescriptlang.org) | 6 | JavaScript con **tipos**: avisa de errores (por ejemplo, usar mal un dato) antes de ejecutar el sitio |
| [Vite](https://vite.dev) | 8 | Levanta el sitio en modo desarrollo y genera la versión final (`build`) |
| [React Router](https://reactrouter.com) | 8 | **Navegación** entre páginas (`/catalogo`, `/carrito`, etc.) sin recargar todo el sitio |
| [Zod](https://zod.dev) | 4 | **Validación de formularios**: revisa que lo que escribe la persona sea correcto (por ejemplo, un email válido) |
| ESLint | 10 | Revisa el **estilo del código** y detecta errores comunes |

## ¿Cómo trabajan juntas?

1. **Vite** arranca el proyecto y sirve la aplicación.
2. **React** dibuja las páginas usando componentes.
3. **React Router** decide qué página mostrar según la dirección (la ruta).
4. **Zod** valida los formularios antes de enviarlos al backend.
5. **TypeScript** y **ESLint** ayudan a que el equipo escriba código más limpio y con menos errores.
