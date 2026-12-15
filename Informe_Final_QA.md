# Informe Final de QA

## Proyecto: Aplicación Bancaria Web – ParaBank

**Responsable de QA:** Ariel José Aguirre  
**Tipo de testing:** QA Manual Funcional  
**Aplicación bajo prueba:** [ParaBank](https://parabank.parasoft.com/parabank/index.htm)  
**Estado:** Ejecución finalizada

---

## 1. Resumen ejecutivo

Se realizó un proceso de pruebas funcionales manuales sobre ParaBank, una aplicación bancaria web de demostración.

El objetivo fue validar los principales procesos bancarios, identificar comportamientos incorrectos y documentar los resultados mediante casos de prueba, evidencias y reportes de defectos.

Se ejecutaron **52 casos de prueba**, con los siguientes resultados:

| Resultado | Cantidad |
|---|---:|
| PASS | 45 |
| FAIL | 7 |
| Bloqueados | 0 |
| **Total** | **52** |

**Porcentaje de aprobación: 86,54 %.**

Se documentaron cuatro defectos funcionales y una observación pendiente de análisis.

## 2. Alcance de las pruebas

Se evaluaron los siguientes módulos:

| Módulo | Casos ejecutados | PASS | FAIL |
|---|---:|---:|---:|
| Login | 5 | 5 | 0 |
| Register | 5 | 5 | 0 |
| Transfer Funds | 4 | 1 | 3 |
| Bill Pay | 5 | 3 | 2 |
| Find Transactions | 6 | 4 | 2 |
| Open New Account | 6 | 6 | 0 |
| Accounts Overview | 21 | 21 | 0 |
| **Total** | **52** | **45** | **7** |

## 3. Defectos identificados

Durante la ejecución se identificaron y documentaron los siguientes defectos:

### BUG-001 – Aceptación de importes inválidos en Transfer Funds

La aplicación permite realizar transferencias con importes iguales a cero o negativos.

**Severidad:** Major  
**Prioridad:** Alta

### BUG-002 – Transferencias superiores al saldo disponible

La aplicación permite realizar transferencias por importes superiores al saldo disponible, generando un saldo negativo.

**Severidad:** Critical  
**Prioridad:** Alta

### BUG-003 – Aceptación de importes inválidos en Bill Pay

La aplicación permite procesar pagos con importes iguales a cero o negativos.

**Severidad:** Critical  
**Prioridad:** Alta

### BUG-004 – Resultados inconsistentes en el filtro por fecha

El módulo Find Transactions presenta resultados inconsistentes al utilizar el filtro de fecha exacta.

**Severidad:** Major  
**Prioridad:** Alta

## 4. Observaciones adicionales

En Accounts Overview se detectó una diferencia entre la fecha mostrada en el historial de una transacción y la fecha presentada en su detalle.

La observación quedó documentada como pendiente de análisis y no fue contabilizada como defecto confirmado.

## 5. Tipos de validaciones realizadas

- Validación de campos obligatorios.
- Validación de credenciales.
- Validación de formularios.
- Validación de importes positivos, cero y negativos.
- Validación de saldo disponible.
- Validación de transferencias y pagos.
- Validación de apertura de cuentas.
- Validación de consultas y filtros de transacciones.
- Verificación de saldos, movimientos e información de cuentas.

## 6. Documentación generada

El proyecto incluye:

- Plan de Pruebas.
- Casos de prueba para siete módulos.
- Informes de ejecución.
- Evidencias de las pruebas.
- Cuatro reportes de defectos.
- README principal con descripción y estructura del proyecto.

## 7. Conclusión

La ejecución permitió validar funcionalidades centrales de una aplicación bancaria web e identificar problemas relacionados con controles de importes, disponibilidad de fondos y búsqueda de transacciones.

Los resultados muestran que, aunque la mayoría de los casos ejecutados fueron satisfactorios, existen defectos funcionales relevantes que deberían ser corregidos y posteriormente sometidos a nuevas pruebas.

Este proyecto demuestra experiencia práctica en QA Manual, diseño y ejecución de casos de prueba, validación funcional, documentación de evidencias, identificación de defectos y elaboración de informes.

**Fin del informe.**
