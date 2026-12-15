# Evidencias – Módulo Transfer Funds

**Proyecto:** Banking Web Application – Manual QA Testing  
**Aplicación:** ParaBank  
**Módulo:** Transfer Funds

## Objetivo

Documentar las evidencias visuales obtenidas durante la ejecución de pruebas funcionales sobre las transferencias bancarias.

## Evidencias

| ID | Prueba | Archivo sugerido | Resultado |
|---|---|---|---|
| TC-TRANS-001 | Transferencia válida de $50 | TC-TRANS-001_Transferencia_Valida.png | PASS |
| TC-TRANS-002 | Transferencia de $0 | TC-TRANS-002_Importe_Cero.png | FAIL – BUG-001 |
| TC-TRANS-003 | Transferencia de -$100 | TC-TRANS-003_Importe_Negativo.png | FAIL – BUG-001 |
| TC-TRANS-004 | Transferencia de $500 sin fondos suficientes | TC-TRANS-004_Fondos_Insuficientes.png | FAIL – BUG-002 |

## Evidencias complementarias

Para TC-TRANS-004 también se recomienda conservar una captura de Accounts Overview donde se visualicen los saldos posteriores:

- Cuenta 14898: -$134.50.
- Cuenta 18561: $650.00.

## Conclusión

Las evidencias respaldan los resultados obtenidos durante las pruebas manuales del módulo Transfer Funds y permiten reproducir los defectos identificados.
