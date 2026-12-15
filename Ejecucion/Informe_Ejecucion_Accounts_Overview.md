# Informe de Ejecución — Accounts Overview

## 1. Información general

| Campo | Detalle |
|---|---|
| Proyecto | Banking Web Application — Manual QA Testing |
| Aplicación bajo prueba | ParaBank |
| Módulo | Accounts Overview |
| Tipo de prueba | Pruebas funcionales manuales |
| Fecha de ejecución | 15/12/2026 |
| Ejecución | Manual |
| Resultado general | PASS |

## 2. Resumen de resultados

| Resultado | Cantidad |
|---|---:|
| Casos ejecutados | 21 |
| PASS | 21 |
| FAIL | 0 |
| Bloqueados | 0 |
| Total | 21 |

**Porcentaje de aprobación: 100 %.**

## 3. Alcance de las pruebas

Se verificaron las siguientes funcionalidades:

- Visualización general de cuentas.
- Consulta del detalle de las cuentas.
- Visualización de balances y saldos disponibles.
- Verificación del balance total.
- Consulta del historial de movimientos.
- Filtros por período.
- Filtros por tipo de movimiento: Debit y Credit.
- Consulta del detalle de una transacción.

## 4. Resultados relevantes

Todas las pruebas ejecutadas finalizaron satisfactoriamente.

Se verificó que los balances individuales coincidieran con la información mostrada en el detalle de las cuentas y que los filtros permitieran consultar los movimientos correspondientes.

También se comprobó que los movimientos de las cuentas 29217 y 29328 fueran consistentes con sus balances.

## 5. Observaciones

Durante la consulta de la transacción ID 35899 se detectó una diferencia en la fecha:

- Historial de cuenta: 14/12/2026.
- Detalle de transacción: 15/12/2026.

La diferencia quedó documentada como observación pendiente de análisis. No se registró como bug confirmado.

## 6. Defectos detectados

No se registraron nuevos defectos funcionales en el módulo Accounts Overview.

## 7. Conclusión

El módulo Accounts Overview superó los 21 casos de prueba ejecutados.

Las funcionalidades evaluadas presentaron resultados satisfactorios. Se mantiene una observación pendiente relacionada con la visualización de la fecha de una transacción.

**Estado final del módulo: APROBADO CON OBSERVACIÓN.**
