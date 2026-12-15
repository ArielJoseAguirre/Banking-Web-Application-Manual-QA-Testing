# Casos de Prueba – Find Transactions

## 1. Información general

- **Proyecto:** Banking Web Application – Manual QA Testing
- **Aplicación:** ParaBank
- **Módulo:** Find Transactions
- **Tipo de prueba:** Funcional
- **Entorno:** QA / Demo
- **Cuenta utilizada:** 14898

---

## TC-FIND-001 – Búsqueda por ID de transacción existente

**Objetivo:** Verificar que el sistema permita localizar una transacción mediante su identificador.

**Pasos:**
1. Seleccionar la cuenta 14898.
2. Ingresar `30127` en Find by Transaction ID.
3. Presionar Find Transactions.

**Resultado esperado:** El sistema debe mostrar la transacción correspondiente al identificador ingresado.

**Resultado obtenido:** Se encontró el pago a Carlos Ramirez por $50.00, con fecha 12-14-2026.

**Estado:** PASS

---

## TC-FIND-002 – Búsqueda por fecha con movimientos existentes

**Objetivo:** Verificar que el sistema muestre las transacciones correspondientes a una fecha determinada.

**Pasos:**
1. Seleccionar la cuenta 14898.
2. Ingresar `12-14-2026` en Find by Date.
3. Presionar Find Transactions.
4. Repetir la búsqueda para confirmar el resultado.

**Resultado esperado:** El sistema debe mostrar las transacciones registradas el 12-14-2026.

**Resultado obtenido:** La tabla Transaction Results apareció vacía en ambas ejecuciones, aunque existen movimientos registrados para esa fecha.

**Estado:** FAIL

---

## TC-FIND-003 – Búsqueda por rango de fechas

**Objetivo:** Verificar que el sistema permita consultar transacciones dentro de un período determinado.

**Pasos:**
1. Seleccionar la cuenta 14898.
2. Ingresar `12-13-2026` como fecha inicial.
3. Ingresar `12-15-2026` como fecha final.
4. Presionar Find Transactions.

**Resultado esperado:** El sistema debe mostrar las transacciones comprendidas dentro del rango seleccionado.

**Resultado obtenido:** Se encontraron 11 movimientos correspondientes al 12-14-2026.

**Estado:** PASS

---

## TC-FIND-004 – Búsqueda por importe

**Objetivo:** Verificar que el sistema permita localizar transacciones por importe.

**Pasos:**
1. Seleccionar la cuenta 14898.
2. Ingresar `50` en Find by Amount.
3. Presionar Find Transactions.

**Resultado esperado:** El sistema debe mostrar las transacciones cuyo importe coincida con el valor ingresado.

**Resultado obtenido:** Se encontraron dos operaciones por $50.00:
- Funds Transfer Sent.
- Bill Payment to Carlos Ramirez.

**Estado:** PASS

---

## TC-FIND-005 – Búsqueda por fecha sin movimientos

**Objetivo:** Verificar que el sistema no muestre transacciones cuando no existen movimientos para la fecha seleccionada.

**Pasos:**
1. Seleccionar la cuenta 14898.
2. Ingresar `12-15-2026` en Find by Date.
3. Presionar Find Transactions.

**Resultado esperado:** El sistema debe mostrar un resultado vacío o informar que no existen transacciones para esa fecha.

**Resultado obtenido:** El sistema mostró 11 transacciones correspondientes al 12-14-2026, aunque se había solicitado el 12-15-2026.

**Estado:** FAIL

---

## TC-FIND-006 – Búsqueda por ID inexistente

**Objetivo:** Verificar el comportamiento del sistema cuando se consulta un identificador de transacción inexistente.

**Pasos:**
1. Seleccionar la cuenta 14898.
2. Ingresar `999999` en Find by Transaction ID.
3. Presionar Find Transactions.

**Resultado esperado:** El sistema debe mostrar un resultado vacío, sin transacciones asociadas.

**Resultado obtenido:** La tabla Transaction Results apareció vacía.

**Estado:** PASS

---

## 2. Resumen de ejecución

| Indicador | Resultado |
|---|---:|
| Casos ejecutados | 6 |
| PASS | 4 |
| FAIL | 2 |
| Porcentaje de aprobación | 66,7% |
| Posibles defectos identificados | 1 |

## 3. Conclusión

El módulo Find Transactions permite realizar búsquedas por identificador, rango de fechas e importe.

Sin embargo, se detectó un comportamiento incorrecto en el filtro de fecha exacta:

- No encuentra movimientos para una fecha que sí tiene transacciones registradas.
- Devuelve movimientos de otra fecha cuando se consulta un día sin operaciones.

Se recomienda investigar y corregir el comportamiento del filtro antes de considerar confiable esta funcionalidad.
