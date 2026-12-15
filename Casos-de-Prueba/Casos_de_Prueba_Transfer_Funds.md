# Casos de Prueba – Módulo Transfer Funds

**Proyecto:** Banking Web Application – Manual QA Testing  
**Aplicación:** ParaBank  
**Módulo:** Transferencias bancarias  
**Tipo de pruebas:** QA Manual – Pruebas funcionales y de validación

---

## TC-TRANS-001 – Transferencia válida entre cuentas

**Objetivo:** Verificar que el sistema permita transferir dinero entre dos cuentas cuando existen fondos suficientes.

**Precondiciones:** Tener dos cuentas activas y saldo suficiente en la cuenta de origen.

**Datos de prueba:**
- Cuenta de origen: 14898
- Cuenta de destino: 18561
- Importe: $50

**Pasos:**
1. Acceder a Transfer Funds.
2. Seleccionar la cuenta 14898 como origen.
3. Seleccionar la cuenta 18561 como destino.
4. Ingresar 50 en Amount.
5. Presionar Transfer.
6. Consultar los saldos de ambas cuentas.

**Resultado esperado:** La transferencia debe completarse y actualizar correctamente ambos saldos.

**Resultado obtenido:** La aplicación confirmó la transferencia. La cuenta 14898 pasó de $415.50 a $365.50 y la cuenta 18561 pasó de $100 a $150.

**Estado:** PASS.

---

## TC-TRANS-002 – Transferencia con importe cero

**Objetivo:** Verificar que el sistema rechace transferencias cuyo importe sea cero.

**Datos de prueba:**
- Cuenta de origen: 14898
- Cuenta de destino: 14898
- Importe: $0

**Pasos:**
1. Acceder a Transfer Funds.
2. Ingresar 0 en Amount.
3. Mantener seleccionada la cuenta 14898 como origen y destino.
4. Presionar Transfer.
5. Consultar el historial de la cuenta.

**Resultado esperado:** El sistema debe rechazar la operación y mostrar un mensaje de validación.

**Resultado obtenido:** La aplicación mostró `Transfer Complete!` y registró la operación en el historial.

**Estado:** FAIL – BUG-001.

---

## TC-TRANS-003 – Transferencia con importe negativo

**Objetivo:** Verificar que el sistema rechace importes negativos.

**Datos de prueba:**
- Cuenta de origen: 14898
- Cuenta de destino: 14898
- Importe: -$100

**Pasos:**
1. Acceder a Transfer Funds.
2. Ingresar -100 en Amount.
3. Mantener seleccionada la cuenta 14898 como origen y destino.
4. Presionar Transfer.
5. Consultar el historial de la cuenta.

**Resultado esperado:** El sistema debe rechazar el importe negativo y no registrar ninguna operación.

**Resultado obtenido:** La aplicación mostró `Transfer Complete!` y registró la operación en el historial.

**Estado:** FAIL – BUG-001.

---

## TC-TRANS-004 – Transferencia superior al saldo disponible

**Objetivo:** Verificar que el sistema impida transferir un importe superior al saldo disponible.

**Datos de prueba:**
- Cuenta de origen: 14898
- Saldo disponible inicial: $365.50
- Cuenta de destino: 18561
- Importe: $500

**Pasos:**
1. Acceder a Transfer Funds.
2. Seleccionar la cuenta 14898 como origen.
3. Seleccionar la cuenta 18561 como destino.
4. Ingresar 500 en Amount.
5. Presionar Transfer.
6. Consultar los saldos de ambas cuentas.

**Resultado esperado:** El sistema debe rechazar la operación por fondos insuficientes y mantener los saldos sin modificaciones.

**Resultado obtenido:** La aplicación aceptó la transferencia. La cuenta 14898 quedó con -$134.50 y la cuenta 18561 pasó a $650.

**Estado:** FAIL – BUG-002.

---

## Resumen de resultados

| Métrica | Resultado |
|---|---:|
| Casos ejecutados | 4 |
| PASS | 1 |
| FAIL | 3 |
| Bugs relacionados | 2 |

**Conclusión:** Las pruebas permitieron verificar una transferencia válida e identificar defectos en la validación de importes y fondos disponibles.
