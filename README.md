# RIS

Sitio de consulta de reportes, propuestas y plan de acción de Meta Ads para RIS.

## Contenido

- `index.html`: página principal.
- `tableros/reporte-semanal.html`: reporte semanal de Meta con filtro de fechas, frente a las metas del flow.
- `informes/resultados-google-nov-2026.html`: resultados de Google Search y Demand Gen Gmail en noviembre de 2026: cifras, búsquedas de marca y genéricas, versiones de Gmail, visitas y solicitudes antes y después de activar Google, medición pendiente y próximos pasos.
- `informes/mejores-piezas-meta-nov-2026.html`: mejores piezas de Meta del 1 al 25 de noviembre de 2026: print, pilar, mensaje, impresiones, alcance, clics, CTR y VTR (imágenes en `assets/img/mejores-piezas-nov-2026/`).
- `implementaciones/implementacion-meta-cdm-diciembre-2026-12-02.html`: implementación en Meta de las 9 piezas estáticas del CDM de diciembre: dónde quedó cada fase (remarketing por etapa y prospección), IDs de anuncios, piezas y textos, control frente al CDM y reels pendientes.
- `implementaciones/implementacion-google-search-2026-11-06.html`: implementación de la campaña de Google Search de solicitud de crédito: ficha técnica, landing, anuncios, palabras clave, negativas y extensiones (logo, nombre, fragmento e imágenes, actualizado 18/11).
- `implementaciones/implementacion-google-demandgen-gmail-2026-11-13.html`: implementación de Demand Gen solo Gmail (solicitud de crédito): ficha técnica, vista en Gmail, piezas, textos, audiencia y reparto del presupuesto de Google.
- `planes/flow-diciembre-2026.html`: propuesta del flow de diciembre 2026: 350 desembolsos a $35.000 ($12,25M), reparto por campaña de Meta y Google, criterios, referencia histórica y compromisos de ADCOM y RIS.
- `planes/ruta-750-desembolsos.html`: ruta a 750 desembolsos de noviembre 2026: cierre de octubre, cuello de botella en identidad, escenarios, Google y remarketing, compromisos ADCOM y RIS.
- `planes/plan-de-choque.html`: plan de choque de octubre 2026: rendimientos decrecientes, prioridades con RIS y acciones en Meta.
- `tableros/funnel-desembolsos.html`: funnel de desembolsos octubre vs septiembre (días 1–13) y plan conjunto con RIS.
- `planes/propuesta-medios-adicionales.html`: propuesta de medios adicionales (Google Search y TikTok): objetivo de CPA, flow de prueba y estado actual. La presentación original está en `planes/propuesta-medios-presentacion.html`.
- `informes/caso-exito-costo-desembolso-2026.html`: caso de éxito 2026, costo por desembolso con corte a noviembre y nuevos medios.
- `cierres/`: PDFs de cierre mensual del dashboard de Looker: Meta en julio, agosto y octubre de 2026; Meta y Google en noviembre de 2026.
- `planes/flow-general.html`: propuesta del flow general de medios, octubre 2026 a junio 2027.
- `planes/ris-meta-credit-action-plan.html`: informe y plan de acción.
- `data/ris_meta_daily.js`: datos diarios de Meta que lee el reporte semanal.
- `assets/`: recursos visuales y estilos del sitio.

## Uso local

Abre `index.html` en un navegador para acceder al informe.

## Convención de nombres

Los archivos de contenido usan `kebab-case`. Los documentos estándar de GitHub conservan sus nombres convencionales, por ejemplo `README.md`.

## Actualizar el reporte semanal

Los datos se generan desde el repositorio Meta-Ads-CLI:

```
.venv/bin/python scripts/clients/ris/build_ris_weekly.py --out ../GitHub/ris/data/ris_meta_daily.js
```
