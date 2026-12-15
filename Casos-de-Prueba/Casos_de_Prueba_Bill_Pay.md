# Casos de Prueba – Bill Pay (Pago de servicios)

## Información general

- **Proyecto:** Banking Web Application – Manual QA Testing
- **Módulo:** Bill Pay
- **Aplicación:** ParaBank
- **Tipo de prueba:** Funcional
- **Entorno:** QA / Demo

---

## TC-BILL-001 – Envío del formulario vacío

**Objetivo:** Verificar que el sistema valide los campos obligatorios del formulario.

**Precondiciones:** Acceder a la opción Bill Pay.

**Pasos:**
1. Ingresar a Bill Pay.
2. Dejar todos los campos vacíos.
3. Presionar Send Payment.

**Resultado esperado:** El sistema debe mostrar mensajes indicando que los campos son obligatorios.

**Resultado obtenido:** El sistema mostró errores indicando que los campos son requeridos.

**Estado:** PASS

---

## TC-BILL-002 – Números de cuenta no coincidentes

**Objetivo:** Verificar que el sistema controle la coincidencia entre Account # y Verify Account #.

**Pasos:**
1. Completar los datos del beneficiario.
2. Ingresar `123456` en Account #.
3. Ingresar `654321` en Verify Account #.
4. Ingresar un importe de `10`.
5. Seleccionar la cuenta de origen 14898.
6. Presionar Send Payment.

**Resultado esperado:** El sistema debe rechazar la operación e informar que los números de cuenta no coinciden.

**Resultado obtenido:** Se mostró el mensaje: `The account numbers do not match.`

**Estado:** PASS

---

## TC-BILL-003 – Pago con importe cero

**Objetivo:** Verificar que el sistema rechace pagos con importe igual a cero.

**Pasos:**
1. Completar los datos del beneficiario.
2. Ingresar `123456` en Account # y Verify Account #.
3. Ingresar `0` en Amount.
4. Seleccionar la cuenta 14898.
5. Presionar Send Payment.

**Resultado esperado:** El sistema debe rechazar el pago y mostrar un mensaje de validación.

**Resultado obtenido:** El sistema confirmó el pago exitosamente por `$0.00` y lo registró en Account Activity.

**Estado:** FAIL

**Observación:** Posible defecto de validación de importes.

---

## TC-BILL-004 – Pago con importe negativo

**Objetivo:** Verificar que el sistema rechace pagos con importes negativos.

**Pasos:**
1. Completar los datos del beneficiario.
2. Ingresar `123456` en Account # y Verify Account #.
3. Ingresar `-100` en Amount.
4. Seleccionar la cuenta 14898.
5. Presionar Send Payment.

**Resultado esperado:** El sistema debe rechazar el pago y no registrar ninguna operación.

**Resultado obtenido:** El sistema confirmó exitosamente el pago por `-$100.00` y lo registró en Account Activity.

**Estado:** FAIL

**Observación:** El sistema acepta importes negativos como pagos válidos.

---

## TC-BILL-005 – Pago con importe válido

**Objetivo:** Verificar que el sistema permita realizar un pago con un importe positivo y válido.

**Pasos:**
1. Completar los datos del beneficiario.
2. Ingresar `123456` en Account # y Verify Account #.
3. Ingresar `50` en Amount.
4. Seleccionar la cuenta 14898.
5. Presionar Send Payment.

**Resultado esperado:** El sistema debe procesar el pago y mostrar una confirmación exitosa.

**Resultado obtenido:** Se mostró el mensaje de pago exitoso por `$50.00`.

**Estado:** PASS

---

## Resumen de ejecución

| Indicador | Resultado |
|---|---:|
| Casos ejecutados | 5 |
| PASS | 3 |
| FAIL | 2 |
| Porcentaje de aprobación | 60% |
| Defectos identificados | 1 |

**Conclusión:** El módulo Bill Pay permite completar correctamente el flujo de pago válido y valida campos obligatorios y coincidencia de cuentas. Sin embargo, se detectó un defecto en la validación del importe, ya que permite procesar pagos con valores cero y negativos.
