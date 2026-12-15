# BUG-001 – El sistema permite transferencias con importes cero y negativos

**Proyecto:** Banking Web Application – Manual QA Testing  
**Aplicación:** ParaBank  
**Módulo:** Transfer Funds  
**Tipo:** Validación funcional  
**Prioridad:** Alta  
**Severidad:** Major  
**Estado:** Reportado

## 1. Descripción

El sistema permite realizar transferencias bancarias ingresando importes iguales a cero y valores negativos.

Al presionar el botón Transfer, la aplicación muestra un mensaje de operación exitosa y registra los movimientos en el historial de la cuenta.

## 2. Precondiciones

- Tener una cuenta bancaria activa.
- Iniciar sesión en ParaBank.
- Acceder a Transfer Funds.
- Disponer de la cuenta 14898.

## 3. Datos de prueba

| Campo | Valor |
|---|---|
| Cuenta de origen | 14898 |
| Cuenta de destino | 14898 |
| Importe 1 | 0 |
| Importe 2 | -100 |

## 4. Pasos para reproducir

1. Iniciar sesión en ParaBank.
2. Acceder a Transfer Funds.
3. Seleccionar la cuenta 14898 como origen.
4. Seleccionar la cuenta 14898 como destino.
5. Ingresar `0` en Amount.
6. Presionar Transfer.
7. Verificar el mensaje de confirmación y el historial.
8. Repetir el procedimiento ingresando `-100` en Amount.
9. Verificar nuevamente el mensaje y el historial.

## 5. Resultado esperado

El sistema debería rechazar los importes iguales a cero y negativos, mostrando un mensaje de validación e impidiendo registrar la operación.

## 6. Resultado obtenido

La aplicación aceptó ambos importes y mostró los siguientes mensajes:

**Prueba con importe cero:**

`$0.00 has been transferred from account #14898 to account #14898.`

**Prueba con importe negativo:**

`-$100.00 has been transferred from account #14898 to account #14898.`

Ambas operaciones aparecieron registradas en el historial de la cuenta.

El saldo consultado permaneció en $515.50.

## 7. Impacto

La ausencia de validaciones permite registrar operaciones con importes que no corresponden a una transferencia bancaria convencional.

Esto puede afectar la integridad de los registros y la confiabilidad de las operaciones bancarias.

## 8. Evidencia

Las capturas de pantalla correspondientes deberán incorporarse en:

`Evidencias/Transfer-Funds/`

## 9. Resultado

**Estado:** Reportado – Pendiente de revisión.

**Conclusión:** Se identificó un posible defecto funcional relacionado con la validación de importes en las transferencias bancarias.
