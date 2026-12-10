# INAMHI GEOGLOWS — frontend

Interfaz web de la plataforma de monitoreo y pronóstico hidrometeorológico de Ecuador
(https://inamhi.geoglows.org), de Fundación EcoCiencia y el Instituto Nacional de Meteorología e
Hidrología (INAMHI). Es una aplicación Angular 17 que pide datos, gráficos y capas a los servicios
de `services.geoglows.org`: la API (`/api`), GeoServer (`/geoserver`, mapas WMS) y Martin
(`/martin`, teselas vectoriales). Las direcciones están en `src/environments/environment.ts`.

## Aplicaciones

| Ruta | Vista | Qué muestra |
|---|---|---|
| `/` | `views/home` | Portada |
| `/apps` | `views/apps` | Lista de aplicaciones |
| `/apps/met-data-explorer` | `views/met-data-explorer` | Mapa con satélite GOES, precipitación satelital (IMERG, PERSIANN), modelo WRF, FFGS, incendios, eventos del SNGRE y alertas meteorológicas, con animación y descarga |
| `/apps/hydroviewer` | `views/hydroviewer` | Red de ríos con las alertas por inundación del pronóstico GEOGLOWS, índices de sequía y, por río, simulación histórica y pronóstico |
| `/apps/hydropower` | `views/hydropower` | Tablero de las centrales hidroeléctricas: caudal observado y pronóstico |
| `/apps/hydromet-report-tool` | `views/hydromet-report` | Editores de reportes de tormentas severas y de focos de calor |
| `/apps/enso` | `views/enso` | Vigilancia de El Niño: índices, temperatura del mar, caudal esperado por fase y pronósticos oficiales |

El resto del código está en `src/app/components` (componentes compartidos), `src/app/modules`
(capas WMS con tiempo, exportación de imagen y video, plantillas de gráficos) y
`src/app/services`.

## Requisitos

- Node 20. Angular 17 no compila con versiones más nuevas.
- Las dependencias se instalan con `npm ci`, que respeta `package-lock.json`.

## Llave de CARTO

Los mapas base son de CARTO y necesitan una llave, que no se guarda en el repo. Va en
`src/environments/carto-key.ts`, que está en `.gitignore`; la plantilla es `carto-key.example.ts`.
Al correr `npm start`, `npm run build` o `npm run watch`, el script `scripts/ensure-carto-key.mjs`
crea ese archivo si falta: con la llave de la variable de entorno `CARTO_KEY` si está definida, o
sin llave, en cuyo caso la aplicación compila pero las capas de CARTO no cargan. Si se usa
`ng serve` o `ng build` directamente, el archivo tiene que existir antes.

La llave está restringida en el panel de CARTO al dominio `inamhi.geoglows.org`, así que en local
las capas de CARTO responden 403 aunque la llave sea correcta.

## Comandos

```bash
npm ci
npm start                       # servidor de desarrollo en http://localhost:4200
CARTO_KEY=<llave> npm run build # compilación de producción en dist/
```

`npm run build` termina con el error `bundle initial exceeded maximum budget`: el paquete inicial
pasa del presupuesto de tamaño de `angular.json`. Es conocido y la compilación queda completa en
`dist/`. Cualquier otro error sí es un fallo.

En desarrollo, la aplicación usa los servicios de producción: `angular.json` no reemplaza archivos
de entorno, así que siempre se carga `environment.ts`.

## Pruebas

No hay pruebas unitarias. Cada pull request pasa por el CI (`.github/workflows/ci.yml`):
gitleaks sobre sus commits, comprobación de tipos con `tsc` y la compilación, que solo admite el
error de presupuesto conocido.

## Contribuir

Cada cambio va en su rama y con su pull request desde `main`. Las fechas de la interfaz se
muestran en hora de Ecuador (UTC−5).
