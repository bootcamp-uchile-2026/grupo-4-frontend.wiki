# 🚀 Instalación

Esta guía te lleva paso a paso para ejecutar el proyecto en tu computador.

## 1. Requisitos previos

- **Node.js 20 o superior.** Para comprobar qué versión tienes, abre una terminal y escribe:
  ```bash
  node -v
  ```
  Si aparece `v20...` o un número mayor, estás listo.
- **npm** (viene incluido con Node.js). El equipo también puede acordar usar pnpm.
- **Git**, para descargar el proyecto.

## 2. Descargar el proyecto

```bash
git clone https://github.com/bootcamp-uchile-2026/grupo-4-frontend.git
cd grupo-4-frontend
```

- `git clone` copia el repositorio de GitHub a tu computador.
- `cd grupo-4-frontend` entra a la carpeta del proyecto.

## 3. Instalar las dependencias

```bash
npm install
```

Esto lee el archivo `package.json` y descarga todas las librerías que necesita el proyecto (React, Vite, Zod, etc.). Crea una carpeta `node_modules`. Solo hace falta repetirlo cuando cambian las dependencias.

## 4. Levantar el sitio

```bash
npm run dev
```

Abre **http://localhost:5173** en el navegador. Verás el sitio funcionando, y se actualiza solo cada vez que guardas un cambio en el código.

Para detener el servidor, presiona `Ctrl + C` en la terminal.

## 5. Scripts disponibles

| Comando | Qué hace |
|---------|----------|
| `npm run dev` | Levanta el sitio en modo desarrollo |
| `npm run build` | Revisa los tipos y genera la versión final en la carpeta `dist/` |
| `npm run preview` | Muestra la versión final localmente (úsalo después de `build`) |
| `npm run lint` | Revisa el código con ESLint |

> 💡 Antes de abrir un Pull Request, corre `npm run lint` (ver [[Flujo-de-trabajo]]).

## Problemas frecuentes

- **`npm: command not found`**: Node.js no está instalado. Descárgalo desde https://nodejs.org.
- **Errores al hacer `npm install`**: revisa con `node -v` que tengas Node 20 o superior.
- **El sitio carga pero no aparecen productos**: el frontend necesita conectarse a la API (ver [[API]]). Comprueba tu conexión a internet y que el backend esté disponible.
