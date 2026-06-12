# Web de divulgación · Desacoplamiento ambiental frente al cambio estructural

Sitio interactivo de una sola página para divulgar el plan de investigación
(FLACSO Ecuador, Maestría en Economía del Desarrollo).

## Contenido

- **`index.html`** — sitio completo, autocontenido. Incluye los datos del panel embebidos.
- Tres pestañas: (1) Planteamiento del problema, con gráfico de líneas y mapa de calor;
  (2) Pregunta e hipótesis, con el mapa de hipótesis por cuadrantes;
  (3) Metodología, con la ecuación econométrica interactiva (tooltips por término).
- Gráficos hechos con [Plotly](https://plotly.com/javascript/) (vía CDN).
- Diseño minimalista basado en la paleta de `ESTILO.jpg` (charcoal, azul cielo, verde, nube).

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub (p. ej. `desacoplamiento-flacso`).
2. Sube el contenido de esta carpeta (al menos `index.html`) a la rama `main`.
   - Si quieres que la web sea la raíz del sitio, coloca `index.html` en la raíz del repo.
3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   elige `main` y carpeta `/ (root)`. Guarda.
4. En 1–2 minutos la web estará en `https://<tu-usuario>.github.io/<repo>/`.

> Requiere conexión a internet para cargar Plotly y las tipografías (Google Fonts) desde sus CDN.

## Datos

Panel balanceado de 9 países de América del Sur (Argentina, Bolivia, Brasil, Chile,
Colombia, Ecuador, Paraguay, Perú, Uruguay), 2000–2022 (207 observaciones).
Fuentes: CEPALSTAT, The Atlas of Economic Complexity (Hausmann et al. 2014), Banco Mundial.
