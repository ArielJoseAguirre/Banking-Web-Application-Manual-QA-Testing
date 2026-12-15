# BUG-002 – El sistema permite transferencias sin fondos suficientes

**Proyecto:** Banking Web Application – Manual QA Testing  
**Aplicación:** ParaBank  
**Módulo:** Transfer Funds  
**Tipo:** Validación funcional / Integridad financiera  
**Severidad:** Critical  
**Prioridad:** Alta  
**Estado:** Reportado

## 1. Descripción

El sistema permite realizar una transferencia por un importe superior al saldo disponible en la cuenta de origen.

La operación se completa exitosamente y provoca que la cuenta de origen presente un saldo negativo.

## 2. Precondiciones

- Tener dos cuentas bancarias activas.
- Iniciar sesión en ParaBank.
- Acceder a Transfer Funds.
- Contar con una cuenta de origen con saldo inferior al importe que se desea transferir.

## 3. Datos de prueba

| Campo | Valor |
|---|---:|
| Cuenta de origen | 14898 |
| Saldo disponible inicial | $365.50 |
| Cuenta de destino | 18561 |
| Importe solicitado | $500.00 |

## 4. Pasos para reproducir

1. Iniciar sesión en ParaBank.
2. Acceder a Transfer Funds.
3. Seleccionar la cuenta 14898 como origen.
4. Seleccionar la cuenta 18561 como destino.
5. Ingresar `500` en Amount.
6. Presionar Transfer.
7. Consultar Accounts Overview.
8. Verificar los saldos de ambas cuentas.

## 5. Resultado esperado

El sistema debe rechazar la operación porque el saldo disponible de la cuenta de origen ($365.50) es inferior al importe solicitado ($500.00).

Debe mostrar un mensaje indicando que no existen fondos suficientes y mantener los saldos sin modificaciones.

## 6. Resultado obtenido

El sistema mostró el mensaje:

`$500.00 has been transferred from account #14898 to account #18561.`

La transferencia fue aceptada.

Los saldos resultantes fueron:

| Cuenta | Saldo resultante |
|---|---:|
| 14898 | -$134.50 |
| 18561 | $650.00 |

La cuenta de origen quedó con saldo negativo.

## 7. Impacto

El defecto permite realizar operaciones por encima del saldo disponible, comprometiendo la integridad de las cuentas y los controles de fondos de la aplicación.

## 8. Evidencia

Capturas pendientes de incorporar en:

`Evidencias/Transfer-Funds/`

## 9. Conclusión

Se confirma un defecto funcional crítico en la validación de fondos disponibles.

**Estado:** Reportado – Pendiente de revisión.
