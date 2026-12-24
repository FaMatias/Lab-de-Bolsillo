# Lab de Bolsillo

Una caja de herramientas de laboratorio que llevo en el bolsillo: cálculos de rutina, registro de muestras y material de estudio, pensado para usar desde el móvil en planta o en el laboratorio.

**Demo:** https://famatias.github.io/Lab-de-Bolsillo/

## Qué incluye

- **Calcular:** diluciones (C₁V₁ = C₂V₂), preparación de soluciones por molaridad y peso molecular, curva de calibración por absorbancia, titulaciones y alcalinidad, entre otros cálculos de mesada.
- **Muestras:** registro de muestras con punto de toma, parámetro, resultado, unidad y límites, con aviso si el valor queda fuera de rango. Se puede exportar a CSV.
- **Estudio:** preguntas y conceptos de laboratorio (patrón primario, turbidez, conductividad, dureza, calibración de pH-metro…) para repasar.
- **Guía y ensayos:** referencia rápida de determinaciones habituales, como cloro libre y total.

Los datos quedan en tu navegador (`localStorage`); no hay cuenta ni servidor. Es una PWA: tiene manifiesto y service worker, así que se puede instalar en el móvil y seguir usándola sin conexión una vez cargada.

## Tecnologías

HTML, CSS y JavaScript en un solo `index.html`, más `manifest.webmanifest` y `sw.js` para el modo instalable/offline.

## Estado

Funciona y la uso como apoyo. Los cálculos son de ayuda para el trabajo diario: el criterio analítico y los métodos oficiales siguen mandando.
