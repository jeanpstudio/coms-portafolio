# Portafolio de Comunicación y Proyectos

Sitio profesional construido con Astro y componentes híbridos Astro/React. Presenta experiencia en comunicación, producción multimedia, estrategia y desarrollo web mediante una landing, un currículum y páginas de casos de estudio.

## Secciones y rutas

- `/`: portada con hero, casos destacados, habilidades, galería de campo, perfil y contacto.
- `/resume`: currículum web con estilos de impresión.
- `/projects/[id]`: páginas estáticas generadas desde la colección de proyectos, con contexto, reto, solución, estrategia, tecnología e impacto.

Los casos se escriben como archivos Markdown/MDX en `src/content/projects/`; la colección valida sus metadatos en `src/content.config.ts`. La colección `blog` también tiene un esquema de contenido, con un artículo de ejemplo.

## Tecnologías

Astro 6, React, TypeScript, MDX y Tailwind CSS v4.

## Desarrollo y build

```bash
npm ci
npm run dev
```

Comandos adicionales:

```bash
npm run build
npm run preview
npm run sync-design
```

`npm run sync-design` lee los tokens marcados en `contexto.md` y actualiza fuentes y variables de diseño en `BaseLayout.astro` y `global.css`. Revisa el diff después de ejecutar el script.

## Diseño y contenido

- Componentes de inicio y navegación: `src/components/portfolio/`.
- Layout y estilos globales: `src/layouts/` y `src/assets/styles/`.
- Colecciones: `src/content/blog/` y `src/content/projects/`.
- El formulario de contacto está integrado con Formspree; revisa su configuración en `ContactCTA` antes de cambiar el destino.
- El archivo `contexto.md` documenta las secciones y los tokens visuales editables.
