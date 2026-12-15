# Informe de Ejecución – Find Transactions

## 1. Información general

- **Proyecto:** Banking Web Application – Manual QA Testing
- **Aplicación:** ParaBank
- **Módulo:** Find Transactions
- **Tipo de prueba:** Pruebas funcionales manuales
- **Entorno:** QA / Demo
- **Cuenta utilizada:** 14898
- **Estado:** Ejecución completada

## 2. Resumen de ejecución

| Indicador | Resultado |
|---|---:|
| Casos ejecutados | 6 |
| Casos PASS | 4 |
| Casos FAIL | 2 |
| Casos BLOCKED | 0 |
| Porcentaje de aprobación | 66,7% |
| Defectos potenciales identificados | 1 |

## 3. Detalle de resultados

| ID | Caso de prueba | Resultado |
|---|---|---|
| TC-FIND-001 | Búsqueda por ID existente | PASS |
| TC-FIND-002 | Búsqueda por fecha existente | FAIL |
| TC-FIND-003 | Búsqueda por rango de fechas | PASS |
| TC-FIND-004 | Búsqueda por importe | PASS |
| TC-FIND-005 | Búsqueda por fecha sin movimientos | FAIL |
| TC-FIND-006 | Búsqueda por ID inexistente | PASS |

## 4. Análisis del defecto potencial

### Filtro de fecha exacta

Se identificó un comportamiento inconsistente en la búsqueda por fecha:

**Prueba 1:**
- Fecha consultada: 12-14-2026.
- Resultado: tabla vacía.
- Situación real: existen movimientos registrados para esa fecha.

**Prueba 2:**
- Fecha consultada: 12-15-2026.
- Resultado: 11 transacciones correspondientes al 12-14-2026.

**Prueba 3:**
- Rango consultado: 12-13-2026 a 12-15-2026.
- Resultado: 11 movimientos del 12-14-2026.

El comportamiento indica que el filtro por fecha exacta no estaría respetando correctamente el valor ingresado.

## 5. Funcionalidades verificadas correctamente

- Búsqueda por ID de transacción existente.
- Búsqueda por rango de fechas.
- Búsqueda por importe.
- Búsqueda por ID inexistente.

## 6. Conclusión

El módulo Find Transactions presenta un funcionamiento parcial.

Las búsquedas por identificador, rango de fechas e importe respondieron correctamente durante las pruebas.

Sin embargo, el filtro por fecha exacta presentó inconsistencias reproducibles que afectan la confiabilidad de las consultas.

Se recomienda investigar el defecto y realizar pruebas de regresión una vez corregido.

**Resultado general: 4 PASS y 2 FAIL.**
