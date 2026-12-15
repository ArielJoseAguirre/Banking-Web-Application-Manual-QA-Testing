# Casos de Prueba – Open New Account

## Información general

- **Aplicación:** ParaBank
- **Módulo:** Open New Account
- **Tipo de prueba:** Pruebas funcionales
- **Resultado:** 6 casos ejecutados, 6 PASS, 0 FAIL.

## TC-OPEN-001 – Apertura de cuenta Savings

- **Precondición:** Usuario autenticado.
- **Datos:** Account Type: SAVINGS. From Account: 14898.
- **Pasos:** Seleccionar SAVINGS, elegir la cuenta 14898 y presionar Open New Account.
- **Resultado esperado:** La cuenta se abre correctamente y el sistema genera un número de cuenta.
- **Resultado obtenido:** Mensaje Account Opened! Nueva cuenta: 29217. La cuenta aparece en Accounts Overview.
- **Estado:** PASS.

## TC-OPEN-002 – Apertura de cuenta Checking

- **Precondición:** Usuario autenticado.
- **Datos:** Account Type: CHECKING. From Account: 14898.
- **Pasos:** Seleccionar CHECKING, elegir la cuenta 14898 y presionar Open New Account.
- **Resultado esperado:** La cuenta se abre correctamente.
- **Resultado obtenido:** Mensaje Account Opened! Nueva cuenta: 29328. La cuenta aparece en Accounts Overview.
- **Estado:** PASS.

## TC-OPEN-003 – Apertura Savings desde una segunda cuenta de origen

- **Precondición:** Usuario autenticado y cuenta 18561 disponible.
- **Datos:** Account Type: SAVINGS. From Account: 18561.
- **Pasos:** Seleccionar SAVINGS, elegir la cuenta 18561 y presionar Open New Account.
- **Resultado esperado:** La cuenta se abre correctamente utilizando la segunda cuenta de origen.
- **Resultado obtenido:** Mensaje Account Opened! Nueva cuenta: 29550. La cuenta aparece en Accounts Overview.
- **Estado:** PASS.

## TC-OPEN-004 – Apertura Checking desde una cuenta recién creada

- **Precondición:** Usuario autenticado y cuenta 29217 disponible.
- **Datos:** Account Type: CHECKING. From Account: 29217.
- **Pasos:** Seleccionar CHECKING, elegir la cuenta 29217 y presionar Open New Account.
- **Resultado esperado:** La cuenta se abre correctamente utilizando una cuenta creada previamente.
- **Resultado obtenido:** Mensaje Account Opened! Nueva cuenta: 29661. La cuenta aparece en Accounts Overview.
- **Estado:** PASS.

## TC-OPEN-005 – Verificación del tipo de cuenta predeterminado

- **Precondición:** Usuario autenticado.
- **Datos:** Formulario Open New Account sin modificar.
- **Pasos:** Ingresar al formulario y observar el campo Account Type sin realizar cambios.
- **Resultado esperado:** El formulario presenta un tipo de cuenta predeterminado.
- **Resultado obtenido:** El valor seleccionado inicialmente es CHECKING.
- **Estado:** PASS.

## TC-OPEN-006 – Apertura utilizando el tipo de cuenta predeterminado

- **Precondición:** Usuario autenticado.
- **Datos:** Tipo predeterminado: CHECKING. From Account: 14898.
- **Pasos:** Mantener CHECKING seleccionado, elegir la cuenta 14898 y presionar Open New Account.
- **Resultado esperado:** La cuenta se abre correctamente sin modificar el tipo predeterminado.
- **Resultado obtenido:** Mensaje Account Opened! Nueva cuenta: 29772. La cuenta aparece en Accounts Overview.
- **Estado:** PASS.

## Resumen de ejecución

| Resultado | Cantidad |
|---|---:|
| PASS | 6 |
| FAIL | 0 |
| Total | 6 |
| Porcentaje de aprobación | 100% |

## Conclusión

Las pruebas ejecutadas sobre el módulo Open New Account finalizaron satisfactoriamente. Se verificó la apertura de cuentas Checking y Savings, el uso de diferentes cuentas de origen y la selección predeterminada del tipo de cuenta.

No se identificaron defectos durante estas pruebas.
