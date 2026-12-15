# Casos de Prueba — Register

## 1. Información general

| Campo | Detalle |
|---|---|
| Aplicación | ParaBank |
| Módulo | Register |
| Tipo de prueba | Pruebas funcionales manuales |
| Fecha de ejecución | 15/12/2026 |
| Entorno | Aplicación web de demostración |

## 2. Casos de prueba

### TC-REG-001 — Registro con formulario vacío

- **Objetivo:** Verificar las validaciones de los campos obligatorios.
- **Precondiciones:** Acceder a la sección Register.
- **Pasos:**
  1. Ingresar a Register.
  2. Dejar todos los campos vacíos.
  3. Presionar Register.
- **Resultado esperado:** El sistema muestra mensajes indicando los campos obligatorios.
- **Resultado obtenido:** Se mostraron los errores correspondientes a los campos vacíos.
- **Estado:** PASS.

### TC-REG-002 — Registro con contraseñas diferentes

- **Objetivo:** Verificar que el sistema valide la coincidencia de las contraseñas.
- **Precondiciones:** Acceder al formulario Register.
- **Pasos:**
  1. Completar los campos del formulario.
  2. Ingresar valores diferentes en Password y Confirm.
  3. Presionar Register.
- **Resultado esperado:** El sistema informa que las contraseñas no coinciden.
- **Resultado obtenido:** Se mostró un mensaje indicando que las contraseñas no coincidían.
- **Estado:** PASS.

### TC-REG-003 — Validación de campos obligatorios con contraseñas coincidentes

- **Objetivo:** Verificar las validaciones de campos obligatorios cuando las contraseñas coinciden.
- **Pasos:**
  1. Completar los datos del formulario.
  2. Dejar al menos un campo obligatorio sin completar.
  3. Ingresar la misma contraseña en Password y Confirm.
  4. Presionar Register.
- **Resultado esperado:** Desaparece el mensaje de contraseñas diferentes y permanecen las validaciones de campos obligatorios.
- **Resultado obtenido:** Desapareció el mensaje de contraseñas diferentes y continuaron los errores de campos vacíos.
- **Estado:** PASS.

### TC-REG-004 — Registro sin Username

- **Objetivo:** Verificar que Username sea obligatorio.
- **Pasos:**
  1. Completar todos los campos del formulario excepto Username.
  2. Ingresar contraseñas coincidentes.
  3. Presionar Register.
- **Resultado esperado:** El sistema informa que Username es obligatorio.
- **Resultado obtenido:** Se mostró un mensaje indicando que Username es requerido.
- **Estado:** PASS.

### TC-REG-005 — Registro con datos válidos

- **Objetivo:** Verificar que un usuario pueda registrarse correctamente.
- **Pasos:**
  1. Completar todos los campos obligatorios con datos válidos.
  2. Ingresar contraseñas coincidentes.
  3. Presionar Register.
  4. Verificar el resultado del registro.
  5. Iniciar sesión con las credenciales creadas.
- **Resultado esperado:** El sistema registra al usuario y permite iniciar sesión.
- **Resultado obtenido:** El registro se completó correctamente y fue posible iniciar sesión.
- **Datos de prueba:** Usuario `qa_carlos_2026`. Cuenta creada: 14898.
- **Estado:** PASS.

## 3. Resumen de ejecución

| Resultado | Cantidad |
|---|---:|
| PASS | 5 |
| FAIL | 0 |
| Total | 5 |

## 4. Conclusión

Los cinco casos de prueba del módulo Register finalizaron satisfactoriamente.

Se verificaron las validaciones de campos obligatorios, la coincidencia de contraseñas y el registro exitoso de un nuevo usuario, incluyendo el inicio de sesión posterior.
