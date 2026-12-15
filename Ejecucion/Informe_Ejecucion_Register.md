# Informe de Ejecución – Módulo Register

**Proyecto:** Banking Web Application – Manual QA Testing  
**Aplicación:** ParaBank  
**Módulo:** Register  
**Tipo de pruebas:** QA Manual – Pruebas funcionales y de validación  
**Entorno:** https://parabank.parasoft.com/parabank/index.htm

---

## 1. Objetivo

Documentar los resultados de las pruebas manuales realizadas sobre el formulario de registro de usuarios de ParaBank.

Se verificaron las validaciones de campos obligatorios, la coincidencia de contraseñas y el registro exitoso de un nuevo usuario.

## 2. Resumen de ejecución

| Métrica | Resultado |
|---|---:|
| Casos planificados | 5 |
| Casos ejecutados | 5 |
| PASS | 5 |
| FAIL | 0 |
| Bloqueados | 0 |
| Porcentaje de aprobación | 100% |

## 3. Detalle de resultados

| ID | Caso de prueba | Resultado |
|---|---|---|
| TC-REG-001 | Envío del formulario vacío | PASS |
| TC-REG-002 | Contraseñas diferentes | PASS |
| TC-REG-003 | Contraseñas coincidentes con otros campos vacíos | PASS |
| TC-REG-004 | Validación de Username obligatorio | PASS |
| TC-REG-005 | Registro con datos válidos | PASS |

## 4. Observaciones

Durante la ejecución se observaron los siguientes comportamientos:

- El sistema muestra mensajes de validación cuando se intenta enviar el formulario vacío.
- El sistema detecta cuando las contraseñas ingresadas no coinciden.
- Cuando las contraseñas coinciden, desaparece el mensaje de discrepancia, aunque existan otros campos obligatorios vacíos.
- Cuando Username está vacío, el sistema muestra un mensaje indicando que es obligatorio.
- Al fallar la validación de Username, los campos Username, Password y Confirm se limpian, mientras que los demás datos ingresados permanecen.
- El registro con datos completos fue exitoso y la aplicación inició sesión automáticamente.

## 5. Defectos detectados

No se registraron defectos confirmados durante las pruebas ejecutadas.

Las observaciones de comportamiento fueron consistentes con los resultados esperados definidos para estos casos.

## 6. Conclusión

Las pruebas realizadas sobre el módulo Register finalizaron con un resultado de aprobación del 100%.

Se verificaron correctamente las validaciones de campos obligatorios, la coincidencia de contraseñas y la creación de un nuevo usuario.

El módulo presentó el comportamiento esperado durante los escenarios evaluados.

---

**Estado final:** APROBADO  
**Resultado:** 5 casos PASS / 0 casos FAIL
