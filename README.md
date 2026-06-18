# Inventario PDA Expedición v6

Aplicación HTML/CSS/JS preparada para GitHub Pages y Chrome instalable como PWA.

## Archivos

- `index.html`
- `css/styles.css`
- `js/app.js`
- `manifest.json`
- `service-worker.js`
- `icons/icon-192.png`
- `icons/icon-512.png`

## Funcionamiento

- Inventario único de Expedición.
- PDA precargadas: CA001-CA080 y EX001-EX080.
- Guardado local en el navegador mediante `localStorage`.
- Exportación Excel mediante `.xls` generado desde tabla HTML.
- Exportación PDF usando impresión del navegador.


## Cambio v6.1

Cuando se marca cualquier incidencia en una PDA, el estado pasa automáticamente a `Operativa con incidencias`.
