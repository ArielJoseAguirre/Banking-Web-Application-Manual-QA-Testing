# Informe de Ejecución de Pruebas – Login

## 1. Información general

- **Proyecto:** Banking Web Application – Manual QA Testing.
- **Aplicación bajo prueba:** ParaBank.
- **Módulo:** Inicio de sesión (Login).
- **Tipo de pruebas:** Pruebas funcionales manuales.
- **Entorno:** Aplicación web.
- **Estado de ejecución:** Finalizada.

## 2. Objetivo

Documentar los resultados obtenidos durante la ejecución de los casos de prueba funcionales del módulo de inicio de sesión de ParaBank, verificando el comportamiento del sistema ante diferentes combinaciones de credenciales vacías e incorrectas.

## 3. Resumen de ejecución

| Indicador | Resultado |
|---|---:|
| Casos ejecutados | 4 |
| PASS | 4 |
| FAIL | 0 |
| Bloqueados | 0 |
| Porcentaje de aprobación | 100% |

## 4. Resultados por caso de prueba

| ID | Descripción | Resultado |
|---|---|---|
| TC-001 | Usuario y contraseña vacíos | PASS |
| TC-002 | Credenciales incorrectas | PASS |
| TC-003 | Usuario incorrecto y contraseña vacía | PASS |
| TC-004 | Usuario vacío y contraseña ingresada | PASS |

## 5. Evidencias

Las evidencias correspondientes a cada ejecución se encuentran en `Evidencias/Login/`.

- TC-001_Login_Campos_Vacios.png
- TC-002_Login_Credenciales_Invalidas.png
- TC-003_Login_Usuario_Incorrecto_Password_Vacio.png
- TC-004_Login_Usuario_Vacio_Password_Ingresado.png

## 6. Defectos detectados

Durante la ejecución documentada no se registraron defectos funcionales.

**Defectos reportados:** 0.

## 7. Conclusión

Los cuatro casos de prueba ejecutados finalizaron con resultado PASS.

El comportamiento observado fue consistente con los resultados esperados definidos para las validaciones negativas del formulario de inicio de sesión.

No se detectaron defectos funcionales durante esta ejecución.

El resultado obtenido representa una aprobación del 100% de los casos ejecutados dentro del alcance definido.

## 8. Observaciones

Este informe corresponde exclusivamente a las pruebas funcionales negativas del módulo Login.

No representa una validación completa de todas las funcionalidades de la aplicación ParaBank.

---

**Proyecto:** Banking Web Application – Manual QA Testing  
**Rol:** QA Tester Manual
