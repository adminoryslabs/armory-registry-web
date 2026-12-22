> Generado desde el vault. No editar aquí; para cambiarlo, usa OrysLabsSystem.

# armory-registry-web

El sitio público del catálogo Armory (`armory.oryslabs.com`): busca y muestra las skills, los prompts y los MCP, y deja copiar el comando de instalación o el prompt. Solo lee de `armory-registry-api`; no tiene base de datos propia.

## Stack

- Next.js 16 (App Router), React 19, TypeScript y Tailwind CSS 4.
- Design System de OrysLabs (`@adminoryslabs/design-system`), línea **academy**.
- Salida `standalone` para la imagen Docker.

## Qué hay

- `src/app/page.tsx`: Server Component. Trae en el servidor la primera lista de skills, prompts y MCP, y se la pasa a `HomeClient`. Usa `dynamic = "force-dynamic"`, porque el catálogo cambia.
- `src/app/layout.tsx`: fuentes y estilos del Design System, script anti-parpadeo y `<html data-line="academy" data-theme-default="system">`.
- `src/app/api/health/route.ts`: `GET /api/health`, que usa el chequeo del despliegue.
- `src/components/`:
  - `HomeClient.tsx`: la búsqueda y el modal;
  - `Header.tsx`: el buscador y el botón de tema (`ThemeToggle.tsx`);
  - `Hero.tsx`, `CatalogSection.tsx`, `ItemCard.tsx`, `ItemModal.tsx`, `CopyButton.tsx`, `HarnessesSection.tsx`, `ComingSoonBadge.tsx` y `Footer.tsx`.
- `src/lib/api.ts`: el cliente de la API: `fetchItems`, `fetchItemDetail`, `buildInstallCommand` y `ApiError` (mensajes en español listos para mostrar).
- `src/lib/useDebouncedValue.ts` y `src/types/` (`item.ts` y los tipos del Design System, que el paquete no trae).

## Cómo se levanta en local

El Design System es un paquete privado: hace falta un token de GitHub con `read:packages` en `NODE_AUTH_TOKEN` (ver la guía de uso del Design System).

```bash
npm install
cp .env.example .env.local   # NEXT_PUBLIC_API_URL apunta a registry-api
npm run dev
```

- Para ver datos, levanta antes `armory-registry-api` en otra terminal. Los dos usan el puerto `3000` por defecto; si ya está ocupado, Next.js toma el siguiente libre (`3001`).
- Sin la API, la página carga igual y muestra el mensaje de error en cada sección.
- Otros scripts: `npm run build`, `npm start` y `npm run lint`. No hay pruebas automáticas.

## Despliegue

- Cada push a `main` construye la imagen en GitHub Actions y la despliega en el servidor compartido de OrysLabs, detrás de Traefik. Los cambios que solo tocan archivos `.md`, `docs/` o `.gitignore` no despliegan.
- `NEXT_PUBLIC_API_URL` se fija **al construir** la imagen (en producción, `https://api-armory.oryslabs.com`). Cambiarla obliga a construir de nuevo.
- Al terminar, el workflow comprueba que `https://armory.oryslabs.com/api/health` responda 200.

## Reglas

- **Todo lo visual sale del Design System:** tokens `--orys-*` y clases `orys-*`. Nada de colores, radios, sombras ni fuentes escritos a mano.
- **Claro y oscuro:** el sitio abre con el tema del sistema y el usuario puede cambiarlo con el botón del encabezado.
- **Textos del sitio en español, tratando de tú.**

## Decisiones tomadas

- **El comando de instalación se arma en el cliente** (`buildInstallCommand`: `npx skills add adminoryslabs/Armory --skill <name>`) para no pedir el detalle solo para copiarlo. El modal usa `install_command` de la API cuando viene.
- **Copiar un prompt sí pide el detalle**, porque la lista no trae `body`. Mientras espera, el botón dice "Copiando...".
- **Una sola búsqueda para todo:** el buscador del encabezado espera 300 ms y pasa el texto a las tres secciones, y cada una hace su propio `GET /items?type=…&q=…`.
- **El servidor solo arma la primera carga.** Las búsquedas siguientes ocurren en el navegador.
- **Lista vacía y búsqueda sin resultados son mensajes distintos** ("Todavía no hay prompts publicados" frente a "sin resultados").
- **La sección Harnesses es fija** y no usa la API. La tarjeta de gentle-ai enlaza a su repo y dice que no es un desarrollo de OrysLabs; el aviso "próximamente" es para los harnesses propios.

## Relación con los otros repos

- `armory-registry-api`: la única fuente de datos.
- `adminoryslabs/Armory`: el contenido. Este sitio no lo lee directamente.

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
