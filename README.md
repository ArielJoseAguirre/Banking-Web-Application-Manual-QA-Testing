# Banking Web Application — Manual QA Testing

Proyecto de **QA Manual Testing** sobre una aplicación bancaria web de demostración. El objetivo es simular actividades reales de aseguramiento de calidad de software, aplicando diseño de casos de prueba, ejecución manual, identificación de defectos y documentación de resultados.

## 1. Descripción del proyecto

Este proyecto consiste en realizar pruebas funcionales manuales sobre **ParaBank**, una aplicación bancaria web de demostración.

El trabajo está orientado a representar las tareas de un QA Tester Junior dentro de un equipo de desarrollo de software, utilizando escenarios relacionados con operaciones bancarias.

Se busca evaluar el comportamiento de las funcionalidades, detectar posibles defectos y documentar los resultados de manera clara y reproducible.

## 2. Objetivos

- Diseñar casos de prueba funcionales.
- Ejecutar pruebas manuales positivas y negativas.
- Validar formularios y campos obligatorios.
- Verificar operaciones bancarias.
- Identificar y documentar defectos.
- Registrar evidencias de ejecución.
- Elaborar informes de resultados.
- Mantener la documentación organizada y versionada.

## 3. Aplicación bajo prueba

| Característica | Descripción |
|---|---|
| Aplicación | ParaBank |
| URL | https://parabank.parasoft.com/parabank/index.htm |
| Tipo | Aplicación bancaria web de demostración |
| Enfoque | QA Manual |
| Pruebas | Funcionales |
| Ejecución | Manual |
| Entorno | Navegador web |

## 4. Herramientas utilizadas

- **GitHub:** almacenamiento, organización y presentación del portfolio.
- **Markdown:** documentación de casos de prueba, informes y defectos.
- **Navegador web:** ejecución de pruebas funcionales sobre ParaBank.

## 5. Alcance de las pruebas

Se evaluaron siete módulos funcionales:

| Módulo | Funcionalidades verificadas |
|---|---|
| Login | Validación de credenciales y acceso |
| Register | Registro de usuarios y validaciones |
| Transfer Funds | Transferencias entre cuentas |
| Bill Pay | Pago de servicios y validación de importes |
| Find Transactions | Búsqueda y filtrado de transacciones |
| Open New Account | Apertura de cuentas bancarias |
| Accounts Overview | Consulta de cuentas, saldos e historial |

## 6. Resultados de ejecución

Se ejecutaron 52 casos de prueba distribuidos en siete módulos funcionales.

| Módulo | Casos ejecutados | Resultado |
|---|---:|---|
| Login | 5 | 5 PASS |
| Register | 5 | 5 PASS |
| Transfer Funds | 4 | 1 PASS / 3 FAIL |
| Bill Pay | 5 | 3 PASS / 2 FAIL |
| Find Transactions | 6 | 4 PASS / 2 FAIL |
| Open New Account | 6 | 6 PASS |
| Accounts Overview | 21 | 21 PASS |
| **Total** | **52** | **45 PASS / 7 FAIL** |

**Porcentaje de aprobación: 86,54 %.**

Los casos FAIL representan comportamientos observados y documentados durante la ejecución. No implican que los defectos hayan sido corregidos.

## 7. Defectos identificados

Durante las pruebas se documentaron cuatro defectos funcionales:

| ID | Módulo | Descripción | Severidad |
|---|---|---|---|
| BUG-001 | Transfer Funds | El sistema acepta importes cero y negativos. | Major |
| BUG-002 | Transfer Funds | Permite transferencias superiores al saldo disponible. | Critical |
| BUG-003 | Bill Pay | Acepta pagos con importes cero y negativos. | Critical |
| BUG-004 | Find Transactions | El filtro por fecha exacta devuelve resultados inconsistentes. | Major |

Los defectos se encuentran documentados individualmente en `Reportes-de-Bugs`.

## 8. Estructura del repositorio

```text
Banking-Web-Application-Manual-QA/
│
├── README.md
│
├── Plan-de-Pruebas/
│   └── Plan_de_Pruebas.md
│
├── Casos-de-Prueba/
│   ├── Casos_de_Prueba_Login.md
│   ├── Casos_de_Prueba_Register.md
│   ├── Casos_de_Prueba_Transfer_Funds.md
│   ├── Casos_de_Prueba_Bill_Pay.md
│   ├── Casos_de_Prueba_Find_Transactions.md
│   ├── Casos_de_Prueba_Open_New_Account.md
│   └── Casos_de_Prueba_Accounts_Overview.md
│
├── Ejecucion/
│   ├── README.md
│   ├── Informe_Ejecucion_Login.md
│   ├── Informe_Ejecucion_Register.md
│   ├── Informe_Ejecucion_Transfer_Funds.md
│   ├── Informe_Ejecucion_Bill_Pay.md
│   ├── Informe_Ejecucion_Find_Transactions.md
│   ├── Informe_Ejecucion_Open_New_Account.md
│   └── Informe_Ejecucion_Accounts_Overview.md
│
├── Reportes-de-Bugs/
│   ├── README.md
│   ├── Plantilla_Bug_Report.md
│   ├── BUG-001_Importes_Invalidos_Transferencias.md
│   ├── BUG-002_Transferencia_Sin_Fondos_Suficientes.md
│   ├── BUG-003_Pagos_Importes_Invalidos_Bill_Pay.md
│   └── BUG-004_Filtro_Fecha_Find_Transactions.md
│
└── Evidencias/
    ├── Login/
    ├── Register/
    ├── Transfer-Funds/
    ├── Bill-Pay/
    ├── Find-Transactions/
    ├── Open-New-Account/
    └── Accounts-Overview/
```

## 9. Observaciones

- La aplicación utilizada es un entorno de demostración y los datos corresponden a pruebas.
- Durante las pruebas de Accounts Overview se observó una diferencia entre la fecha mostrada en el historial y la fecha del detalle de una transacción. Se dejó documentada como observación pendiente de análisis.
- Los resultados corresponden al comportamiento observado durante la ejecución y no implican que los defectos hayan sido corregidos por el proveedor de la aplicación.

## 10. Conclusión

Este proyecto demuestra la aplicación de técnicas de QA Manual sobre funcionalidades habituales de una aplicación bancaria.

Incluye diseño de casos de prueba, ejecución de escenarios positivos y negativos, documentación de defectos, evidencias e informes de resultados.

El portfolio tiene como finalidad demostrar conocimientos prácticos y capacidad de documentación para una posición de **QA Tester Junior**, con orientación al dominio bancario y financiero.
## 8. Estructura del proyecto

## Informe Final de QA

[Ver Informe Final de QA](./Informe_Final_QA.md)

El informe presenta los resultados generales de las pruebas,
los defectos identificados, las observaciones y las conclusiones
del proyecto.

```text
Banking-Web-Application-Manual-QA
