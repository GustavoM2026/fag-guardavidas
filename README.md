# FAG — Federación Argentina de Guardavidas

Sitio institucional estático (HTML + SASS) desarrollado como proyecto final.
Temática: una federación nacional que nuclea, forma y certifica a los guardavidas
de Argentina, con un observatorio propio de estadísticas de seguridad acuática.

## Estructura del proyecto

```
fag-guardavidas/
├── index.html                 ← única página HTML en la raíz
├── pages/
│   ├── quienes-somos.html
│   ├── formacion.html
│   ├── estadisticas.html
│   └── contacto.html
├── assets/
│   ├── img/                   ← favicon e imágenes propias
│   └── js/
│       └── main.js            ← navbar, reveal on scroll, contadores, validación
├── scss/                      ← arquitectura 7-1 simplificada (código fuente)
│   ├── abstracts/              _variables.scss, _mixins.scss
│   ├── base/                   _reset.scss, _typography.scss, _bootstrap-overrides.scss
│   ├── layout/                 _hero.scss, _sections.scss
│   ├── components/             navbar, buttons, cards, flag-status, stats, timeline, forms, footer
│   ├── pages/                  estilos puntuales por página
│   └── main.scss               orquesta todos los partials
├── css/
│   ├── style.css               ← CSS compilado (expandido, el que consumen los HTML)
│   └── style.min.css           ← versión minificada para producción
├── robots.txt
├── sitemap.xml
└── README.md
```

## Identidad visual

- **Color:** navy profundo (`#0B3D5C`) + acento rescate (`#FF5A36`), sobre la
  lógica real de las banderas de guardavidas (verde / amarilla / roja).
- **Elemento firma:** el componente `.flag-status` reproduce el protocolo de
  banderas de estado del mar y se repite en el hero, el footer y la página de
  estadísticas como hilo conductor de la identidad.
- **Tipografía:** Oswald (display, tipo señalética) + Source Sans 3 (texto) +
  JetBrains Mono (datos/estadísticas).
- **Bootstrap** se usa únicamente por su grid, utilidades y componentes JS
  (navbar collapse, accordion); toda su piel visual por defecto fue
  reemplazada por clases propias (`.btn-fag-*`, `.card-fag`, `.form-fag`, etc.).

## Cómo compilar el SASS

El CSS ya está compilado en `css/style.css`. Para volver a generarlo tras
modificar los archivos `.scss`:

```bash
npm install
npx sass scss/main.scss css/style.css --style=expanded
# versión minificada para producción
npx sass scss/main.scss css/style.min.css --style=compressed
```

## Cómo verlo localmente

Al ser un sitio 100% estático, alcanza con abrir `index.html` en el navegador,
o servirlo con cualquier servidor estático, por ejemplo:

```bash
npx serve .
```

## Despliegue

1. **GitHub:** inicializar el repo (`git init`), hacer commits temáticos y
   subirlo a un repositorio remoto (`git remote add origin <url>` y
   `git push -u origin main`).
2. **Vercel / Netlify:** importar el repositorio de GitHub como proyecto
   estático (sin build command, output directory = raíz del proyecto).

## Estado del formulario de contacto

El formulario de `pages/contacto.html` valida en el cliente (HTML5 + JS) y
simula el envío con un mensaje de confirmación. No está conectado a un backend
real: para producción debería integrarse con un servicio de formularios
(Netlify Forms, Formspree, etc.) o un endpoint propio.
