# Informe de Ejecución – Open New Account

## 1. Información general

- **Aplicación:** ParaBank
- **Módulo:** Open New Account
- **Tipo de prueba:** Pruebas funcionales manuales
- **Fecha de ejecución:** 15/12/2026
- **Estado:** Finalizado

## 2. Resumen de resultados

| Resultado | Cantidad |
|---|---:|
| PASS | 6 |
| FAIL | 0 |
| Total ejecutados | 6 |
| Porcentaje de aprobación | 100% |

## 3. Detalle de ejecución

| ID | Caso de prueba | Resultado | Observaciones |
|---|---|---|---|
| TC-OPEN-001 | Apertura Savings desde 14898 | PASS | Cuenta creada: 29217. |
| TC-OPEN-002 | Apertura Checking desde 14898 | PASS | Cuenta creada: 29328. |
| TC-OPEN-003 | Savings desde 18561 | PASS | Cuenta creada: 29550. |
| TC-OPEN-004 | Checking desde 29217 | PASS | Cuenta creada: 29661. |
| TC-OPEN-005 | Verificación del tipo predeterminado | PASS | El valor inicial es CHECKING. |
| TC-OPEN-006 | Apertura con tipo predeterminado | PASS | Cuenta creada: 29772. |

## 4. Defectos encontrados

No se identificaron defectos durante la ejecución de los seis casos de prueba.

## 5. Conclusión

El módulo Open New Account presentó un comportamiento satisfactorio en todos los escenarios ejecutados.

Se verificó la apertura de cuentas Checking y Savings, el uso de distintas cuentas de origen, la utilización de cuentas creadas previamente y el valor predeterminado del formulario.

**Resultado final: 6 casos PASS, 0 FAIL.**
