# 1. Las aplicaciones no recogen estadísticas de uso

Fecha: 2026-10-30 · Estado: aceptado

## Contexto

Desde marzo de 2026, seis aplicaciones (votación, nube de palabras, lluvia de ideas, muro, escala y tickets) cargaban `analytics-presenter.js`, que al entrar en el modo presentador hacía una petición JSONP a un contador propio en bilateria.org (`/app/estadistica/directo-<app>/track.php`). Contaba una visita como mucho cada 30 minutos por navegador y aplicación. No enviaba datos de la sesión ni de los participantes, pero ningún texto de la web lo explicaba, y el manual promete que ni el creador de la herramienta ni terceros tienen acceso a lo que ocurre en las actividades.

La evaluación con la rúbrica VCER de la guía «Vibe coding responsable» puntúa con 0 el punto de datos personales si el recurso lleva analítica, sea propia o ajena.

## Decisión

En la versión 1.2.0 se retira toda la analítica: el archivo `analytics-presenter.js`, su carga en las seis páginas y la llamada que lo activaba al entrar en el modo presentador. Los textos de privacidad del manual no la mencionaban y no cambian.

## Alternativas descartadas

- **Mantener el contador propio y explicarlo en el manual.** Aunque no enviaba datos de la sesión, seguía comunicando cada uso a un servidor, y la rúbrica VCER puntúa con 0 cualquier analítica.

## Consecuencias

- Ya no hay cifras de uso de las aplicaciones.
- Los datos de los seis contadores en el alojamiento de IONOS (`/app/estadistica/directo-*/`) se archivan y se borran del servidor en una tarea aparte.
- Los navegadores que ya usaban las aplicaciones conservan las marcas locales `analytics:last-presenter-visit:directo-*`, que ya nada lee.
