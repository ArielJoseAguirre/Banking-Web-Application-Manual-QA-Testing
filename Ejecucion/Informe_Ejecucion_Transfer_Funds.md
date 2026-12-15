# Informe de Ejecución – Módulo Transfer Funds

**Proyecto:** Banking Web Application – Manual QA Testing  
**Aplicación:** ParaBank  
**Módulo:** Transfer Funds  
**Tipo de pruebas:** QA Manual – Pruebas funcionales y de validación

---

## 1. Objetivo

Documentar los resultados de las pruebas manuales realizadas sobre la funcionalidad de transferencias bancarias de ParaBank.

Se evaluaron transferencias válidas, importes cero, importes negativos y operaciones superiores al saldo disponible.

## 2. Resumen de ejecución

| Métrica | Resultado |
|---|---:|
| Casos planificados | 4 |
| Casos ejecutados | 4 |
| PASS | 1 |
| FAIL | 3 |
| Porcentaje de aprobación | 25% |
| Bugs identificados | 2 |

## 3. Detalle de resultados

| ID | Caso de prueba | Resultado |
|---|---|---|
| TC-TRANS-001 | Transferencia válida entre cuentas | PASS |
| TC-TRANS-002 | Transferencia con importe cero | FAIL |
| TC-TRANS-003 | Transferencia con importe negativo | FAIL |
| TC-TRANS-004 | Transferencia superior al saldo disponible | FAIL |

## 4. Defectos identificados

### BUG-001 – Transferencias con importes cero y negativos

El sistema aceptó transferencias con importes de $0 y -$100.

Ambas operaciones fueron informadas como exitosas y quedaron registradas en el historial.

### BUG-002 – Transferencias sin fondos suficientes

El sistema permitió transferir $500 desde una cuenta cuyo saldo disponible era de $365.50.

La operación produjo los siguientes saldos:

| Cuenta | Saldo posterior |
|---|---:|
| 14898 | -$134.50 |
| 18561 | $650.00 |

La cuenta de origen quedó con saldo negativo.

## 5. Comportamientos correctos verificados

Se comprobó que una transferencia válida de $50 entre las cuentas 14898 y 18561 se ejecutó correctamente.

Los saldos se actualizaron de la siguiente manera:

- Cuenta 14898: de $415.50 a $365.50.
- Cuenta 18561: de $100 a $150.

## 6. Observaciones

Durante las pruebas exploratorias también se verificó que:

- Las operaciones con importes cero y negativos aparecen en el historial.
- La transferencia válida actualiza correctamente los saldos.
- La transferencia superior al saldo disponible genera un saldo negativo en la cuenta de origen.
- El total combinado de las cuentas se mantuvo en $515.50 durante las operaciones observadas.

## 7. Conclusión

El módulo Transfer Funds presentó defectos importantes relacionados con la validación de importes y la disponibilidad de fondos.

De los cuatro casos ejecutados, uno finalizó correctamente y tres evidenciaron comportamientos contrarios a los resultados esperados.

Se recomienda revisar las validaciones de importes y los controles de saldo disponible antes de considerar confiable esta funcionalidad.

---

**Estado final:** REQUIERE CORRECCIONES  
**Resultado:** 1 PASS / 3 FAIL  
**Defectos reportados:** 2
