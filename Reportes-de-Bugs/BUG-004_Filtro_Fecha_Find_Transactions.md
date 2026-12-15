# BUG-004 – El filtro de fecha exacta no respeta la fecha ingresada

## 1. Información general

- **ID:** BUG-004
- **Título:** El filtro de fecha exacta devuelve resultados incorrectos.
- **Módulo:** Find Transactions
- **Aplicación:** ParaBank
- **Tipo:** Error funcional
- **Severidad:** Major
- **Prioridad:** Alta
- **Estado:** Abierto

## 2. Descripción

El filtro Find by Date presenta un comportamiento inconsistente al consultar transacciones por fecha exacta.

Se realizaron dos búsquedas con resultados incorrectos:

- Al consultar el 12-14-2026, el sistema no mostró ninguna transacción, aunque existen movimientos registrados para esa fecha.
- Al consultar el 12-15-2026, el sistema devolvió 11 transacciones correspondientes al 12-14-2026.

El comportamiento se reprodujo durante las pruebas.

## 3. Precondiciones

- Usuario registrado y autenticado.
- Acceso a Find Transactions.
- Cuenta seleccionada: 14898.
- Existencia de transacciones registradas el 12-14-2026.

## 4. Pasos para reproducir

### Escenario A – Búsqueda de una fecha con movimientos

1. Ingresar a Find Transactions.
2. Seleccionar la cuenta 14898.
3. Ingresar `12-14-2026` en Find by Date.
4. Presionar Find Transactions.

**Resultado obtenido:**

La tabla Transaction Results aparece vacía.

### Escenario B – Búsqueda de una fecha sin movimientos

1. Seleccionar la cuenta 14898.
2. Ingresar `12-15-2026` en Find by Date.
3. Presionar Find Transactions.

**Resultado obtenido:**

El sistema devuelve 11 transacciones correspondientes al 12-14-2026.

## 5. Resultado esperado

El sistema debe mostrar exclusivamente las transacciones correspondientes a la fecha ingresada.

Si no existen movimientos para esa fecha, debe mostrar un resultado vacío o un mensaje informativo.

## 6. Evidencia del comportamiento

Se verificó que:

- La búsqueda por rango del 12-13-2026 al 12-15-2026 devuelve correctamente los 11 movimientos del 12-14-2026.
- La búsqueda por ID encuentra correctamente la transacción 30127.
- La búsqueda por fecha exacta presenta resultados inconsistentes.

## 7. Impacto

Los usuarios podrían consultar información financiera incorrecta o no encontrar movimientos existentes.

Esto afecta la confiabilidad de las consultas y el seguimiento de operaciones bancarias.

## 8. Clasificación

- **Severidad:** Major
- **Prioridad:** Alta
- **Estado:** Abierto
