# Andrea González · Porfolio `<contenido>`

Porfolio web de **Andrea González**, diseñadora gráfica y creadora de contenido para Instagram, TikTok y Facebook en Valladolid.

Es la **Tarea 1 de la práctica P1 de Vibe Coding** (ESI Valladolid, curso 26-27). La web parte de una réplica hecha con IA y después se ha personalizado hasta convertirla en un porfolio propio.

- **Web publicada:** https://aandreagm.github.io/01_Porfolio-AndreaGM/
- **Repositorio:** https://github.com/aandreagm/01_Porfolio-AndreaGM
- **Web de referencia:** [mesetacrew.dimeasociacion.org](https://mesetacrew.dimeasociacion.org)

---

## Cómo se ha hecho

1. **Referencia.** Elegí la web de Meseta Crew 2026 (DIME) por su jerarquía tipográfica, sus nombres con el formato `Nombre <Apellido>`, las fichas que se quedan fijas mientras cambian las imágenes y el generador halftone interactivo. Las capturas de cada sección están en [`referencia/`](referencia/).
2. **Réplica con IA.** Usé el flujo de [`agents.md`](agents.md) (el prompt de clase): un único `index.html` con Tailwind CSS por CDN, imágenes de relleno y comparación con las capturas de la referencia.
3. **Personalización.** Sobre la réplica cambié, por pasos y con un commit por paso:
   - **Identidad:** el verde de la referencia pasa a ser mi rojo y beige.
   - **Contenido:** presentación, manifiesto, proyectos, trayectoria y contacto, todo con mis textos.
   - **Imágenes:** portadas propias en SVG en lugar de imágenes de relleno externas.

El historial de commits sigue [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/) (`feat`, `style`, `docs`, `chore`…), así que el proceso se puede seguir paso a paso.

## Qué tiene la web

| Sección | Qué hace | De dónde viene |
|---|---|---|
| Cabecera | Fija; cambia de beige a negro al salir del hero | Igual que la referencia |
| Hero | Degradado rojo animado con manchas difuminadas | Referencia, con mi paleta |
| Manifiesto | El texto se va "encendiendo" palabra a palabra con el scroll, y una bandada de puntos rojos cruza la pantalla | Referencia (boids), con texto propio |
| Proyectos | 3 fichas que se quedan fijas mientras cambian las piezas: **Clínica Libertad**, **Sumac Maritime** y **@aandreagm**. El botón "Escuchar" toca un sonido generado con Web Audio | Las fichas de ponentes, convertidas en fichas de proyecto |
| Trayectoria | AGM Agencia, clientes y estudios en la ESI | El programa del evento ("Ciclos"), convertido en trayectoria |
| Generador halftone | Subes una foto, ajustas puntos, zoom, contraste y colores, y la descargas en PNG | Referencia, con mi paleta y mis textos |
| Showreel | Espacio para el vídeo resumen | Referencia |
| Marcas | Marcas, herramientas y formación | Los patrocinadores, convertidos en marcas |
| Contacto | Enlace a Instagram y la palabra gigante `<contenido>` | Referencia, con mi paleta |

## Tecnología

- **HTML + [Tailwind CSS](https://tailwindcss.com/) (CDN)** en un único `index.html`, sin compilación.
- **JavaScript sin librerías:**
  - `<canvas>` para la bandada (boids) y los halftones.
  - Web Audio API para los sonidos.
  - Eventos de scroll para las animaciones (texto que se revela, fichas fijas, cabecera).
- **Tipografía:** [Inter Tight](https://fonts.google.com/specimen/Inter+Tight) (Google Fonts). Sustituye a *Cards Compact*, la fuente de la referencia, que es de pago.
- **Accesibilidad:**
  - Respeta `prefers-reduced-motion`.
  - Foco visible al navegar con teclado.
  - Diseño responsive pensado primero para móvil.
- **Publicación:** GitHub Pages.

### Paleta

| Token | Color | Uso |
|---|---|---|
| `accent` | `#e3261c` | Rojo principal, `< >`, botones, bandada |
| `beige` | `#efe5d6` | Texto sobre rojo, fondos de tarjeta |
| `paper` | `#fbf7f1` | Fondo general |
| `grey` | `#f3ebdf` | Etiquetas y tarjetas |
| `ink` | `#1b1716` | Texto |

## Estructura

```
01_Porfolio/
├── index.html      ← toda la web (HTML, estilos y JS)
├── img/            ← portadas SVG de los proyectos y del showreel
├── referencia/     ← capturas de la web de referencia
├── agents.md       ← prompt de clase para la réplica con IA
└── README.md
```

## Cómo verla en local

No necesita instalar nada: abre `index.html` en el navegador (hace falta internet para cargar Tailwind y la tipografía).

## Cómo cambiar el contenido

Todos los textos de proyectos, trayectoria y marcas están al principio del `<script>` de `index.html`, en los arrays `projects`, `timeline` y `brands`. Para poner fotos reales, sustituye los archivos de `img/` manteniendo los nombres (`libertad-1`, `sumac-2`…). Si cambias la extensión, cámbiala también en `index.html`.

---

Hecho con IA (Gemini en Antigravity IDE y Claude) en la asignatura de Vibe Coding · ESI Valladolid · 2026
