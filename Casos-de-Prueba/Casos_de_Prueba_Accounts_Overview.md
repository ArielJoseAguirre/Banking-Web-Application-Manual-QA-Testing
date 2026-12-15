# Casos de Prueba — Accounts Overview

## 1. Información general

| Campo | Detalle |
|---|---|
| Aplicación | ParaBank |
| Módulo | Accounts Overview |
| Tipo de prueba | Pruebas funcionales |
| Fecha de ejecución | 15/12/2026 |
| Entorno | Aplicación web de demostración |

## 2. Casos de prueba

### TC-ACC-001 — Visualización general de cuentas

- **Objetivo:** Verificar que se visualicen las cuentas del cliente.
- **Resultado esperado:** El sistema muestra las cuentas, sus saldos y el total.
- **Resultado obtenido:** Se visualizaron 7 cuentas y un balance total de $565.50.
- **Estado:** PASS.

### TC-ACC-002 — Detalle de cuenta 14898

- **Objetivo:** Consultar el detalle de una cuenta CHECKING.
- **Resultado esperado:** Se muestran correctamente el tipo de cuenta, balance y disponible.
- **Resultado obtenido:** CHECKING, balance -$384.50 y disponible $0.00.
- **Estado:** PASS.

### TC-ACC-003 — Detalle de cuenta 18561

- **Objetivo:** Consultar el detalle de una cuenta SAVINGS.
- **Resultado esperado:** Se muestran correctamente los datos de la cuenta.
- **Resultado obtenido:** SAVINGS, balance $550.00 y disponible $550.00.
- **Estado:** PASS.

### TC-ACC-004 — Detalle de cuenta 29217

- **Objetivo:** Consultar el detalle de una cuenta SAVINGS.
- **Resultado esperado:** Se muestran correctamente los datos de la cuenta.
- **Resultado obtenido:** SAVINGS, balance $0.00 y disponible $0.00.
- **Estado:** PASS.

### TC-ACC-005 — Detalle de cuenta 29328

- **Objetivo:** Consultar el detalle de una cuenta CHECKING.
- **Resultado esperado:** Se muestran correctamente los datos de la cuenta.
- **Resultado obtenido:** CHECKING, balance $100.00 y disponible $100.00.
- **Estado:** PASS.

### TC-ACC-006 — Detalle de cuenta 29550

- **Objetivo:** Consultar el detalle de una cuenta SAVINGS.
- **Resultado esperado:** Se muestran correctamente los datos de la cuenta.
- **Resultado obtenido:** SAVINGS, balance $100.00 y disponible $100.00.
- **Estado:** PASS.

### TC-ACC-007 — Detalle de cuenta 29661

- **Objetivo:** Consultar el detalle de una cuenta CHECKING.
- **Resultado esperado:** Se muestran correctamente los datos de la cuenta.
- **Resultado obtenido:** CHECKING, balance $100.00 y disponible $100.00.
- **Estado:** PASS.

### TC-ACC-008 — Detalle de cuenta 29772

- **Objetivo:** Consultar el detalle de una cuenta CHECKING.
- **Resultado esperado:** Se muestran correctamente los datos de la cuenta.
- **Resultado obtenido:** CHECKING, balance $100.00 y disponible $100.00.
- **Estado:** PASS.

### TC-ACC-009 — Verificación del balance total

- **Objetivo:** Comprobar que el total de balances coincida con la suma de las cuentas.
- **Resultado esperado:** El total mostrado coincide con la suma de los balances individuales.
- **Resultado obtenido:** El total mostrado fue $565.50.
- **Estado:** PASS.

### TC-ACC-010 — Filtro Activity Period: All

- **Objetivo:** Verificar la visualización de todos los movimientos de la cuenta 14898.
- **Resultado esperado:** Se muestran todos los movimientos registrados.
- **Resultado obtenido:** Se visualizaron 14 movimientos.
- **Estado:** PASS.

### TC-ACC-011 — Filtro Activity Period: December

- **Objetivo:** Filtrar los movimientos correspondientes a diciembre.
- **Resultado esperado:** Se muestran los movimientos del período seleccionado.
- **Resultado obtenido:** Se visualizaron los 14 movimientos del 14/12/2026.
- **Estado:** PASS.

### TC-ACC-012 — Filtro Type: Debit

- **Objetivo:** Filtrar los movimientos de débito de la cuenta 14898.
- **Resultado esperado:** Se muestran únicamente los movimientos de tipo Debit.
- **Resultado obtenido:** Se visualizaron 12 movimientos.
- **Estado:** PASS.

### TC-ACC-013 — Filtro Type: Credit

- **Objetivo:** Filtrar los movimientos de crédito de la cuenta 14898.
- **Resultado esperado:** Se muestran únicamente los movimientos de tipo Credit.
- **Resultado obtenido:** Se visualizaron 2 movimientos.
- **Estado:** PASS.

### TC-ACC-014 — Filtros All + All

- **Objetivo:** Verificar la combinación de Activity Period: All y Type: All.
- **Resultado esperado:** Se muestran todos los movimientos de la cuenta.
- **Resultado obtenido:** Se visualizaron 14 movimientos.
- **Estado:** PASS.

### TC-ACC-015 — Filtro de enero sin movimientos

- **Objetivo:** Verificar el comportamiento del filtro para un período sin operaciones.
- **Resultado esperado:** La tabla no debe mostrar movimientos cuando no existen operaciones en el período.
- **Resultado obtenido:** No se visualizaron movimientos al seleccionar enero.
- **Estado:** PASS.

### TC-ACC-016 — Historial de cuenta 29217

- **Objetivo:** Verificar los movimientos de una cuenta SAVINGS con balance cero.
- **Resultado esperado:** Los movimientos deben ser consistentes con el balance de la cuenta.
- **Resultado obtenido:** Se visualizaron dos movimientos: un crédito de $100.00 y un débito de $100.00. El balance fue $0.00.
- **Estado:** PASS.

### TC-ACC-017 — Filtro Debit en cuenta 29217

- **Objetivo:** Filtrar los movimientos de débito de la cuenta 29217.
- **Resultado esperado:** Se muestra únicamente el movimiento de débito.
- **Resultado obtenido:** Se visualizó 1 movimiento de $100.00.
- **Estado:** PASS.

### TC-ACC-018 — Filtro Credit en cuenta 29217

- **Objetivo:** Filtrar los movimientos de crédito de la cuenta 29217.
- **Resultado esperado:** Se muestra únicamente el movimiento de crédito.
- **Resultado obtenido:** Se visualizó 1 movimiento de $100.00.
- **Estado:** PASS.

### TC-ACC-019 — Historial de cuenta 29328

- **Objetivo:** Verificar los movimientos de una cuenta CHECKING.
- **Resultado esperado:** El historial muestra las operaciones registradas en la cuenta.
- **Resultado obtenido:** Se visualizó un movimiento Funds Transfer Received por $100.00.
- **Estado:** PASS.

### TC-ACC-020 — Detalle de transacción

- **Objetivo:** Consultar el detalle de una transacción desde el historial.
- **Resultado esperado:** El sistema muestra los datos correspondientes a la transacción seleccionada.
- **Resultado obtenido:** Se visualizaron el ID 35899, la descripción Funds Transfer Received, el tipo Credit y el importe $100.00.
- **Observación:** El historial mostraba la fecha 14/12/2026, mientras que el detalle mostraba 15/12/2026. Se registra la diferencia como observación pendiente de análisis.
- **Estado:** PASS con observación.

### TC-ACC-021 — Filtro Debit en cuenta 18561

- **Objetivo:** Verificar el filtro de movimientos de débito en la cuenta 18561.
- **Resultado esperado:** Se muestra únicamente el movimiento de tipo Debit.
- **Resultado obtenido:** Se visualizó 1 movimiento de débito por $100.00.
- **Estado:** PASS.

## 3. Resumen de ejecución

| Resultado | Cantidad |
|---|---:|
| PASS | 21 |
| FAIL | 0 |
| Total | 21 |

## 4. Observaciones

- Se detectó una diferencia entre la fecha mostrada en el historial y la fecha del detalle de la transacción con ID 35899.
- Esta diferencia queda documentada como observación pendiente de análisis y no se registra como bug confirmado.
- No se identificaron defectos funcionales nuevos durante las pruebas de este módulo.

## 5. Conclusión

Las pruebas funcionales del módulo Accounts Overview finalizaron con 21 casos aprobados.

Se verificaron la visualización general de cuentas, los detalles individuales, los balances, los historiales de movimientos y los filtros por período y tipo de operación.

El módulo presentó un comportamiento satisfactorio durante las pruebas realizadas, con una observación relacionada con la diferencia de fechas de una transacción.
