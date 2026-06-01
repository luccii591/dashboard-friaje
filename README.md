# FRIAJE+ · Tablero de priorización operativa

Tablero web para la **GEOTÓN PERÚ 2026** (Categoría Territorio Resiliente).
Prioriza la intervención ante heladas y friaje a nivel de centro poblado, sobre
datos georreferenciados oficiales de GEO Perú.

## Datos y fuentes
- CENEPRED — escenarios de riesgo heladas/friaje (SIGRID)
- INEI — población y vivienda (Censo 2017)
- MINSA — establecimientos de salud (RENIPRESS)
- MTC — red vial
- SENAMHI — pronóstico de temperaturas mínimas

## Stack
Sitio estático: HTML + MapLibre GL. Mapa coroplético de los 25 departamentos
del Perú con el Índice de Prioridad Operativa (IPO). Sin backend, sin base de datos.

## Despliegue en Vercel
```bash
npm i -g vercel
vercel --prod
```
El directorio público es `public/`. No requiere build.
