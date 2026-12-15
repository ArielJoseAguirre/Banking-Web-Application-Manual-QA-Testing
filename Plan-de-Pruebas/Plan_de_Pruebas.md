# PLAN DE PRUEBAS

## Proyecto: Banking Web Application — ParaBank

| Campo | Detalle |
|---|---|
| Versión | 2.0 |
| Responsable de QA | Ariel José Aguirre |
| Tipo de proyecto | QA Manual |
| Estado | Ejecución funcional completada |
| Aplicación | ParaBank |

## 1. Objetivo

Definir el alcance, los objetivos, la estrategia y los criterios de ejecución de las pruebas funcionales manuales sobre ParaBank, una aplicación bancaria web de demostración.

El propósito es verificar el comportamiento de las funcionalidades bancarias, identificar posibles defectos y documentar los resultados mediante casos de prueba, evidencias e informes de ejecución.

## 2. Aplicación bajo prueba

- **Nombre:** ParaBank.
- **URL:** https://parabank.parasoft.com/parabank/index.htm
- **Tipo:** Aplicación bancaria web de demostración.
- **Entorno:** Navegador web.
- **Modalidad:** Pruebas manuales.
- **Enfoque:** Caja negra.

## 3. Alcance de las pruebas

### 3.1 Funcionalidades incluidas

Se ejecutaron pruebas sobre los siguientes módulos:

1. Login: autenticación y validación de credenciales.
2. Register: registro de usuarios y validaciones.
3. Transfer Funds: transferencias entre cuentas.
4. Bill Pay: pago de servicios.
5. Find Transactions: búsqueda y filtrado de transacciones.
6. Open New Account: apertura de cuentas.
7. Accounts Overview: consulta de cuentas, balances e historial de movimientos.

### 3.2 Fuera del alcance

- Pruebas automatizadas.
- Pruebas de rendimiento y carga.
- Pruebas de penetración.
- Auditorías de seguridad especializadas.
- Pruebas de accesibilidad.
- Pruebas de compatibilidad exhaustiva entre navegadores.

## 4. Estrategia de pruebas

Se realizaron pruebas funcionales manuales mediante la interacción directa con la interfaz gráfica de ParaBank.

Se aplicaron las siguientes técnicas:

- Pruebas de caja negra.
- Escenarios positivos y negativos.
- Validación de campos obligatorios.
- Validación de importes.
- Verificación de mensajes del sistema.
- Verificación de operaciones bancarias.
- Comparación entre resultados esperados y obtenidos.
- Exploración de funcionalidades relacionadas.

Los resultados se registraron individualmente y se documentaron los comportamientos inesperados observados.

## 5. Tipos de pruebas

| Tipo | Objetivo |
|---|---|
| Funcionales | Verificar el comportamiento de las funcionalidades. |
| Positivas | Validar operaciones con datos válidos. |
| Negativas | Comprobar el comportamiento ante datos inválidos. |
| Exploratorias | Investigar comportamientos no previstos. |
| Validación de datos | Comprobar importes, campos y resultados. |

No se declara una ejecución formal de pruebas de regresión, rendimiento o automatización.

## 6. Herramientas utilizadas

- **GitHub:** almacenamiento y versionado del proyecto.
- **Markdown:** documentación de casos de prueba, informes y defectos.
- **Navegador web:** ejecución manual de las pruebas sobre ParaBank.

## 7. Criterios de entrada

- Aplicación disponible.
- Funcionalidad accesible.
- Escenarios de prueba definidos.
- Datos de prueba preparados.
- Entorno de ejecución operativo.

## 8. Criterios de salida

- Casos de prueba ejecutados y resultados documentados.
- Defectos identificados registrados.
- Evidencias organizadas.
- Informes de ejecución elaborados.
- Observaciones relevantes documentadas.

## 9. Entregables

- Plan de Pruebas.
- Casos de Prueba de los siete módulos.
- Informes de ejecución.
- Reportes de defectos.
- Evidencias de ejecución.
- README principal del proyecto.

## 10. Riesgos

- Indisponibilidad de la aplicación.
- Cambios en el comportamiento del entorno de demostración.
- Datos de prueba insuficientes.
- Inconsistencias en los datos generados por operaciones anteriores.
- Resultados dependientes del estado de las cuentas de prueba.

## 11. Estado y resultados del proyecto

Se completó la ejecución funcional de siete módulos, con un total de 52 casos de prueba.

| Resultado | Cantidad |
|---|---:|
| PASS | 45 |
| FAIL | 7 |
| Total | 52 |

**Porcentaje de aprobación: 86,54 %.**

Se documentaron cuatro defectos funcionales:

- BUG-001: aceptación de importes cero y negativos en transferencias.
- BUG-002: transferencias superiores al saldo disponible.
- BUG-003: aceptación de importes cero y negativos en pagos.
- BUG-004: resultados inconsistentes en el filtro por fecha exacta.

Además, se registró una observación pendiente relacionada con la diferencia de fechas entre el historial y el detalle de una transacción en Accounts Overview.

## 12. Conclusión

El proyecto permitió evaluar funcionalidades habituales de una aplicación bancaria mediante pruebas manuales funcionales.

Se aplicaron técnicas de diseño y ejecución de casos de prueba, validación de datos, identificación de defectos y documentación de resultados.

El trabajo constituye una práctica de QA Manual orientada al dominio bancario y financiero, con entregables organizados para su presentación como portfolio profesional.
