# Portafolio de Aiberson Montilla

Portafolio estático en HTML + Tailwind CSS (CDN) + Vanilla JS.

## Estructura

- `index.html` → Landing principal
- `proyectos/index.html` → Galería de proyectos
- `proyecto-*/index.html` → Páginas de detalle de cada proyecto
- `contacto/index.html` → Página de contacto
- `privacidad/index.html` → Aviso de privacidad
- `css/style.css` → Estilos compartidos (badges, botones, cards)
- `js/main.js` → Efecto glow del cursor
- `assets/capturas/` → Screenshots de los proyectos
- `sitemap.xml` → Mapa del sitio para SEO
- `robots.txt` → Reglas para crawlers

## Pendiente antes de publicar

1. **Workflow Core** → Añadir screenshots reales:
   - `assets/capturas/workflow-editor.png` (lienzo con nodos)
   - `assets/capturas/workflow-dashboard.png` (historial de ejecuciones)
2. **Workflow Core** → Reemplazar `https://workflowcore.aibersondev.cv` por la URL real cuando despliegues.
3. **Workflow Core** → Reemplazar el placeholder de Open Graph (`og:image`) cuando tengas screenshot.

## Deploy

Este sitio se despliega en GitHub Pages (archivo `CNAME` = `aibersondev.cv`).

## Convenciones

- Todos los proyectos terminan en `-core` (excepto el dashboard y el bot).
- Paleta: fondo `#0a0a0c`, acento `#8b5cf6`, bordes `rgba(255,255,255,0.08)`.
- Tipografía: Inter + JetBrains Mono.