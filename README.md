# md-prev

Editor de Markdown con vista previa en tiempo real, en dos paneles redimensionables.

## Características

- Editor [CodeMirror 6](https://codemirror.net/) vía `svelte-codemirror-editor`, con resaltado de sintaxis Markdown, tema `oneDark` y ajuste de línea.
- Vista previa renderizada con `markdown-it`.
- Soporte de expresiones LaTeX (`$inline$` y `$$bloque$$`) con `markdown-it-mathjax3` (SVG).
- Panel divisor arrastrable (20%–80%) y ajustable con las flechas izquierda/derecha cuando tiene foco.

## Requisitos

Node.js y [pnpm](https://pnpm.io/).

## Uso

```bash
pnpm install
pnpm dev      # servidor de desarrollo
pnpm build    # build de producción en dist/
pnpm preview  # sirve el build
```

## Estructura

- `src/App.svelte` — editor, vista previa y lógica del divisor.
- `src/app.css` — estilos globales y tipografía del Markdown.
- `vite.config.js` — configuración de Vite + Svelte.
