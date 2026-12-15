# BUG-003 – El sistema permite pagos con importes cero y negativos

## 1. Información general

- **ID:** BUG-003
- **Título:** El sistema permite procesar pagos con importes cero y negativos.
- **Módulo:** Bill Pay
- **Aplicación:** ParaBank
- **Tipo:** Error funcional
- **Severidad:** Critical
- **Prioridad:** Alta
- **Estado:** Abierto

## 2. Descripción

El módulo Bill Pay permite procesar pagos con importes iguales a cero y negativos.

Al ejecutar estas operaciones, el sistema muestra una confirmación de pago exitoso y registra los movimientos en el historial de la cuenta.

## 3. Precondiciones

- Usuario registrado y autenticado.
- Acceso al módulo Bill Pay.
- Cuenta de origen disponible: 14898.
- Datos válidos del beneficiario.

## 4. Pasos para reproducir

### Escenario A – Pago con importe cero

1. Ingresar a Bill Pay.
2. Completar los datos del beneficiario.
3. Ingresar `123456` en Account #.
4. Ingresar `123456` en Verify Account #.
5. Ingresar `0` en Amount.
6. Seleccionar la cuenta 14898.
7. Presionar Send Payment.

**Resultado obtenido:**

El sistema confirma el pago exitosamente por $0.00 y registra la operación en Account Activity.

### Escenario B – Pago con importe negativo

1. Ingresar a Bill Pay.
2. Completar los datos del beneficiario.
3. Ingresar `123456` en Account #.
4. Ingresar `123456` en Verify Account #.
5. Ingresar `-100` en Amount.
6. Seleccionar la cuenta 14898.
7. Presionar Send Payment.

**Resultado obtenido:**

El sistema confirma el pago exitosamente por -$100.00 y registra la operación en Account Activity.

## 5. Resultado esperado

El sistema debería rechazar cualquier pago cuyo importe sea igual o inferior a cero, mostrando un mensaje de validación y evitando registrar la operación.

## 6. Impacto

La aceptación de importes inválidos puede provocar movimientos financieros incorrectos y comprometer la integridad de las operaciones bancarias.

## 7. Evidencia

Operaciones registradas en Account Activity:

- Pago de $0.00: transacción 29905.
- Pago de -$100.00: transacción 30016.

## 8. Clasificación

- **Severidad:** Critical
- **Prioridad:** Alta
- **Estado:** Abierto
