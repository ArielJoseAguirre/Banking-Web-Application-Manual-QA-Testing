# Informe de Ejecución – Bill Pay

## 1. Información general

- **Proyecto:** Banking Web Application – Manual QA Testing
- **Aplicación:** ParaBank
- **Módulo:** Bill Pay
- **Tipo de prueba:** Pruebas funcionales manuales
- **Entorno:** QA / Demo
- **Resultado:** Ejecución completada

## 2. Resumen de ejecución

| Indicador | Resultado |
|---|---:|
| Casos ejecutados | 5 |
| Casos PASS | 3 |
| Casos FAIL | 2 |
| Casos BLOCKED | 0 |
| Porcentaje de aprobación | 60% |
| Defectos identificados | 1 |

## 3. Detalle de resultados

| ID | Caso de prueba | Resultado |
|---|---|---|
| TC-BILL-001 | Formulario vacío | PASS |
| TC-BILL-002 | Números de cuenta no coincidentes | PASS |
| TC-BILL-003 | Importe cero | FAIL |
| TC-BILL-004 | Importe negativo | FAIL |
| TC-BILL-005 | Pago válido | PASS |

## 4. Defectos identificados

### BUG-003 – El sistema permite pagos con importes cero y negativos

**Descripción:**

El sistema permite procesar pagos con importes iguales a cero y negativos, mostrando mensajes de confirmación exitosa.

**Comportamiento observado:**

- Pago de $0.00 aceptado.
- Pago de -$100.00 aceptado.
- Ambas operaciones quedaron registradas en Account Activity.

**Comportamiento esperado:**

El sistema debería rechazar importes iguales o inferiores a cero y mostrar un mensaje de validación.

**Impacto:**

La aceptación de importes inválidos puede generar movimientos financieros incorrectos y afectar la integridad de las operaciones.

## 5. Verificación del historial y saldo

Se verificó Account Activity de la cuenta 14898.

Las siguientes operaciones quedaron registradas:

| Operación | Importe |
|---|---:|
| Pago a Carlos Ramirez | $0.00 |
| Pago a Carlos Ramirez | -$100.00 |
| Pago a Carlos Ramirez | $50.00 |

**Saldo observado posteriormente:** $84.50.

## 6. Conclusión

El módulo Bill Pay cumple parcialmente con las validaciones funcionales probadas.

Se verificó que:
- El formulario controla los campos obligatorios.
- El sistema valida que los números de cuenta coincidan.
- El flujo de pago con importe positivo funciona correctamente.

Sin embargo, se identificó un defecto importante: el sistema permite procesar pagos con importes cero y negativos.

Se recomienda corregir la validación del importe antes de considerar el módulo completamente confiable.
