# Casos de Prueba – Módulo de Inicio de Sesión

**Proyecto:** Aplicación Bancaria Web – ParaBank  
**Módulo:** Inicio de sesión  
**Responsable:** Ariel José Aguirre  
**Tipo de prueba:** Funcional  
**Versión:** 1.0

---

## TC-001 – Inicio de sesión con campos vacíos

**Objetivo:** Verificar que el sistema valide los campos obligatorios.

**Precondiciones:** Encontrarse en la página principal de ParaBank.

**Datos de prueba:**
- Usuario: Vacío.
- Contraseña: Vacía.

**Pasos:**
1. Acceder a la aplicación.
2. Dejar el campo Usuario vacío.
3. Dejar el campo Contraseña vacío.
4. Presionar el botón Login.

**Resultado esperado:** El sistema debe impedir el acceso y mostrar un mensaje de validación.

**Resultado obtenido:** Please enter a username and password.

**Estado:** PASS.

---

## TC-002 – Inicio de sesión con credenciales incorrectas

**Objetivo:** Verificar que el sistema rechace credenciales inválidas.

**Precondiciones:** Encontrarse en la página principal de ParaBank.

**Datos de prueba:**
- Usuario: usuario_incorrecto_123.
- Contraseña: clave_incorrecta_456.

**Pasos:**
1. Ingresar el usuario indicado.
2. Ingresar la contraseña indicada.
3. Presionar Login.

**Resultado esperado:** El sistema debe rechazar las credenciales y mostrar un mensaje de error.

**Resultado obtenido:** The username and password could not be verified.

**Estado:** PASS.

---

## TC-003 – Inicio de sesión con contraseña vacía

**Objetivo:** Verificar la validación cuando el campo Contraseña está vacío.

**Precondiciones:** Encontrarse en la página principal de ParaBank.

**Datos de prueba:**
- Usuario: usuario_incorrecto_123.
- Contraseña: Vacía.

**Pasos:**
1. Ingresar el usuario indicado.
2. Dejar la contraseña vacía.
3. Presionar Login.

**Resultado esperado:** El sistema debe impedir el acceso y mostrar un mensaje de validación.

**Resultado obtenido:** Please enter a username and password.

**Estado:** PASS.

**Observación:** El mensaje menciona ambos campos aunque solamente la contraseña está vacía.

---

## TC-004 – Inicio de sesión con usuario vacío

**Objetivo:** Verificar la validación cuando el campo Usuario está vacío.

**Precondiciones:** Encontrarse en la página principal de ParaBank.

**Datos de prueba:**
- Usuario: Vacío.
- Contraseña: ClavePrueba123.

**Pasos:**
1. Dejar el campo Usuario vacío.
2. Ingresar la contraseña indicada.
3. Presionar Login.

**Resultado esperado:** El sistema debe impedir el acceso y mostrar un mensaje de validación.

**Resultado obtenido:** Please enter a username and password.

**Estado:** PASS.

**Observación:** El sistema devuelve el mismo mensaje genérico que en TC-003.

---

## Resumen

| Indicador | Resultado |
|---|---:|
| Casos diseñados | 4 |
| Casos ejecutados | 4 |
| Aprobados | 4 |
| Fallidos | 0 |
| Bloqueados | 0 |

**Porcentaje de aprobación: 100%.**

