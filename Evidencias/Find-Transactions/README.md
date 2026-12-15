# Evidencias – Find Transactions

Esta carpeta contiene las evidencias de ejecución de las pruebas funcionales del módulo Find Transactions de ParaBank.

## Casos de prueba

| Archivo | Descripción |
|---|---|
| TC-FIND-001_Busqueda_ID_Existente.png | Búsqueda de la transacción 30127. |
| TC-FIND-002_Busqueda_Fecha_Existente.png | Búsqueda por fecha con resultado vacío. |
| TC-FIND-003_Busqueda_Rango_Fechas.png | Búsqueda por rango con 11 movimientos. |
| TC-FIND-004_Busqueda_Importe.png | Búsqueda de operaciones por $50.00. |
| TC-FIND-005_Busqueda_Fecha_Sin_Movimientos.png | Resultados incorrectos para el 12-15-2026. |
| TC-FIND-006_Busqueda_ID_Inexistente.png | Búsqueda del ID 999999 sin resultados. |

## Defecto identificado

**BUG-004:** El filtro de fecha exacta devuelve resultados inconsistentes.

Se observó que:
- La búsqueda del 12-14-2026 no devuelve movimientos existentes.
- La búsqueda del 12-15-2026 devuelve movimientos del 12-14-2026.

## Observación

Las evidencias permiten respaldar los resultados registrados en los casos de prueba y en el informe de ejecución.

Las capturas no disponibles deberán identificarse como pendientes y no como evidencias adjuntas.
