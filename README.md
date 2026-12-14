# Proyecto de QA Manual – Aplicación Bancaria Web

## 1. Descripción del proyecto

Este proyecto tiene como objetivo realizar pruebas manuales funcionales sobre una aplicación bancaria web de demostración llamada ParaBank.

Se busca simular el trabajo de un QA Tester Junior dentro de un equipo de desarrollo de software, aplicando técnicas de diseño de casos de prueba, ejecución de pruebas, identificación de defectos y documentación de resultados.

## 2. Objetivos del proyecto

- Evaluar el funcionamiento de las principales funcionalidades de la aplicación.
- Diseñar y ejecutar casos de prueba funcionales.
- Validar formularios y campos obligatorios.
- Identificar comportamientos inesperados.
- Documentar errores y evidencias.
- Elaborar informes de ejecución y resultados.

## 3. Aplicación bajo prueba

- **Aplicación:** ParaBank.
- **Tipo:** Aplicación bancaria web de demostración.
- **Enfoque de pruebas:** QA Manual.
- **Tipo de pruebas:** Pruebas funcionales.
- **Entorno:** Navegador web.

## 4. Herramientas utilizadas

- **Microsoft Excel:** documentación y ejecución de casos de prueba.
- **GitHub:** almacenamiento y presentación del proyecto.
- **Jira:** gestión y seguimiento de defectos.
- **Herramientas de desarrollador del navegador:** inspección y análisis de comportamientos.

## 5. Alcance de las pruebas

Se evaluarán las siguientes funcionalidades:

- Inicio de sesión.
- Registro de usuarios.
- Consulta de cuentas.
- Transferencias bancarias.
- Historial de transacciones.
- Validaciones de formularios.

## 6. Casos de prueba ejecutados

### Módulo: Inicio de sesión

| ID | Descripción | Resultado |
|---|---|---|
| TC-001 | Ingresar con usuario y contraseña vacíos | PASS |
| TC-002 | Ingresar credenciales incorrectas | PASS |
| TC-003 | Ingresar usuario y dejar contraseña vacía | PASS |
| TC-004 | Dejar usuario vacío e ingresar contraseña | PASS |

**Resumen de ejecución:**
- Casos diseñados: 4.
- Casos ejecutados: 4.
- Casos aprobados: 4.
- Casos fallidos: 0.
- Porcentaje de aprobación: 100%.

## 7. Observaciones

Durante la exploración inicial se observó contenido XML en algunas páginas. Al repetir la navegación, la interfaz gráfica se visualizó correctamente.

No se confirmó ningún defecto reproducible relacionado con esta observación.

## 8. Estructura del proyecto

```text
Banking-Web-Application-Manual-QA
