# 🌿 Flujo de trabajo y convenciones

Reglas que sigue el equipo para trabajar en el mismo código sin pisarse.

## Ramas

| Rama | Para qué sirve |
|------|----------------|
| `main` | Versión estable |
| `develop` | Integración: aquí se juntan los cambios del equipo |
| `feature/<número-de-issue>` | Una rama por tarea (ejemplo: `feature/53`) |

## Paso a paso para una tarea

1. Parte desde `develop` actualizado y crea tu rama:
   ```bash
   git checkout develop
   git pull
   git checkout -b feature/53
   ```
2. Haz tus cambios y guárdalos con commits (ver más abajo).
3. Antes de subir, revisa el código:
   ```bash
   npm run lint
   ```
4. Sube tu rama:
   ```bash
   git push -u origin feature/53
   ```
5. Abre un **Pull Request hacia `develop`** en GitHub.
6. Espera **al menos 1 revisión** de alguien del equipo antes de integrar.

## Mensajes de commit

En **español** y en **presente**. Ejemplo:

```
Se agrega el componente Productor
```

## Convenciones de código

- Componentes en **PascalCase** (`TarjetaPlan`).
- Archivos en **snake_case** (`tarjeta_plan.tsx`).
- Comentarios en español, explicando el **"por qué"** y no solo el "qué".
- Correr `npm run lint` antes de abrir un PR.

Más sobre la organización de carpetas en [[Estructura-del-proyecto]].
