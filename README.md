# FORJA — Estudio de diseño digital

Landing page de una agencia/estudio de diseño ficticia, construida como
pieza de portafolio de nivel Awwwards: Next.js 14 (App Router) + Tailwind CSS
+ Framer Motion + Lenis (smooth scroll).

## Por qué está diseñada así

En vez de un "template genérico de agencia", el sitio parte de una sola
metáfora y la sostiene en cada decisión: **forjar metal** — calor, forma,
temple, entrega.

- **Color**: negro hierro (`#0E0F11`) en vez de negro plano, con un único
  acento ember (`#FF5A1F`) y un acento metálico brass (`#C9A227`) para
  detalles premium. El modo claro no es un "invert" automático: se llama
  "Templado" y usa un acero claro (`#EEEDE8`), no el crema típico de IA.
- **Tipografía**: *Bricolage Grotesque* (display, con carácter industrial)
  + *IBM Plex Sans* (cuerpo) + *IBM Plex Mono* (etiquetas, temperaturas,
  numeración de pasos) — una familia técnica que refuerza "taller/oficio"
  en vez de una sans genérica.
- **Elemento firma**: `MoltenBlob`, una masa de metal fundido (SVG +
  `feTurbulence`/`feDisplacementMap`) que respira sola y se inclina hacia
  el cursor. Aparece grande y ambiental en el Hero, y reaparece en la
  sección Proceso como la gota que viaja por la línea de tiempo según el
  scroll — el mismo elemento contando dos momentos distintos de la
  metáfora, en vez de decoración repetida.
- **Numeración (01-04) en Proceso**: aquí sí está justificada, porque el
  contenido es un proceso real y secuencial (diagnóstico → forja → temple
  → entrega), con una temperatura asociada a cada paso.
- **Glassmorphism**: tarjetas, nav y botones usan `backdrop-filter: blur()`
  con bordes de 1px al 8-10% de opacidad y sombras suaves, inspirado en
  visionOS/iOS — nunca vidrio "de fantasía" sin profundidad real.
- **Motion**: secuencia de entrada orquestada en el Hero (texto que sube
  línea por línea), reveals de scroll con fade+blur+slide reutilizables
  (`Reveal.jsx`), botones magnéticos, y un progreso de scroll real (no
  decorativo) en Proceso. Todo respeta `prefers-reduced-motion`.

## Estructura

```
app/
  layout.jsx       — fuentes, ThemeProvider, SmoothScroll
  page.jsx         — ensambla las secciones
  globals.css      — tokens de color, temas, utilidades de vidrio
components/
  Nav.jsx          — navegación flotante con vidrio
  Hero.jsx         — hero cinematográfico + MoltenBlob
  MoltenBlob.jsx   — elemento firma (SVG animado + parallax de cursor)
  Work.jsx         — bento grid de proyectos
  Process.jsx      — timeline con progreso de scroll real
  Services.jsx     — bento de servicios
  Clients.jsx       — marquesina infinita
  Testimonial.jsx  — cita destacada
  CTA.jsx          — cierre + contacto
  Footer.jsx
  Reveal.jsx       — wrapper de animación de scroll reutilizable
  Magnetic.jsx     — wrapper de botón magnético
  ThemeProvider.jsx / ThemeToggle.jsx — modo Horno / Templado
  SmoothScroll.jsx — integración de Lenis
```

## Desarrollo local

```bash
npm install
npm run dev
```

Abre http://localhost:3000

## Build de producción

```bash
npm run build
npm start
```

## Subir a GitHub

```bash
git init
git add .
git commit -m "FORJA — landing de estudio de diseño"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

> El `.gitignore` ya excluye `node_modules` y `.next`, así que el repo
> queda limpio.

## Personalizar

- Cambia nombre de marca, copy y proyectos en `components/Hero.jsx`,
  `Work.jsx` y `CTA.jsx`.
- Los colores viven todos como variables CSS en `app/globals.css`
  (`:root` y `[data-theme="light"]`) — cambia ahí para retematizar todo
  el sitio sin tocar componentes.
- Si quieres desplegar, el proyecto es 100% compatible con Vercel
  (`vercel deploy` o conectando el repo directamente).
