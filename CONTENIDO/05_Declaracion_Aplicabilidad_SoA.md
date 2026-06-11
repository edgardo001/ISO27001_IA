# 05. Declaración de Aplicabilidad (SoA - Statement of Applicability)

**Propósito:** Listar los controles de seguridad del Anexo A de la norma ISO/IEC 27001 (versión 2022 o 2013, según corresponda), indicando si aplican o no a la organización y la justificación.

*Este es uno de los documentos fundamentales en cualquier auditoría ISO 27001.*

## 1. Estructura de la Declaración de Aplicabilidad
Este documento actúa como un puente entre la evaluación de riesgos y la implementación técnica, justificando por qué ciertos controles son necesarios y otros no.

A continuación, se muestra un formato de ejemplo de cómo debe cumplimentarse el SoA basado en los controles del **Anexo A de ISO/IEC 27001:2022** (93 controles).

### DOMINIO 5: Controles Organizacionales (Ejemplo Parcial)

| Control (Anexo A 2022) | Descripción Corta | ¿Aplica? (Sí/No) | Justificación de Inclusión o Exclusión | Estado de Implementación |
|---|---|---|---|---|
| **5.1 Políticas para seguridad de la información** | Las políticas deben definirse, aprobarse y comunicarse. | Sí | Obligatorio por norma y necesario para guiar a los empleados. | **Implementado** (Documento 02 creado). |
| **5.2 Roles y responsabilidades de SSI** | Asignación de responsabilidades de seguridad. | Sí | Necesario para evitar vacíos en la gestión de seguridad. | **Implementado**. |
| **5.7 Inteligencia de amenazas** | Recopilar información sobre amenazas a la seguridad. | Sí | Mitiga el riesgo de ciberataques modernos y de día cero. | En proceso (Contratando servicio CTI - Cyber Threat Intelligence). |
| **5.14 Transferencia de Información** | Políticas de transferencia dentro y fuera de la empresa. | Sí | Necesario para asegurar el envío de datos de clientes y secretos comerciales. | **Implementado**. |

### DOMINIO 6: Controles de Personas (Ejemplo Parcial)

| Control (Anexo A 2022) | Descripción Corta | ¿Aplica? (Sí/No) | Justificación de Inclusión o Exclusión | Estado de Implementación |
|---|---|---|---|---|
| **6.1 Investigación de antecedentes** | Background checks para empleados y contratistas. | Sí | Mitiga el riesgo de amenazas internas (insiders) y fraude. | **Implementado** (Proceso de RRHH). |
| **6.3 Concienciación y formación en SSI** | Formación en seguridad requerida para todos. | Sí | Esencial para evitar phishing e incidentes por error humano. | En proceso (Campaña anual iniciada). |
| **6.6 Acuerdos de confidencialidad (NDA)** | Empleados y proveedores deben firmar NDA (Non-Disclosure Agreement). | Sí | Requerimiento legal para proteger propiedad intelectual y datos. | **Implementado**. |

### DOMINIO 7: Controles Físicos (Ejemplo Parcial)

| Control (Anexo A 2022) | Descripción Corta | ¿Aplica? (Sí/No) | Justificación de Inclusión o Exclusión | Estado de Implementación |
|---|---|---|---|---|
| **7.1 Perímetros de seguridad física** | Uso de barreras como paredes y puertas de control. | Sí | Necesario para proteger las instalaciones de accesos no autorizados. | **Implementado**. |
| **7.9 Seguridad de los activos fuera de las instalaciones** | Proteger equipos llevados fuera de la oficina (laptops). | Sí | Fundamental, dado que la empresa tiene política de Teletrabajo / Home Office. | **Implementado**. |
| **7.11 Instalaciones de procesamiento de apoyo (Energía, clima)** | UPS y control de temperatura. | No | La empresa es 100% Cloud (AWS - Amazon Web Services) y no tiene servidores físicos locales. AWS provee esto. | **No Aplica**. |

### DOMINIO 8: Controles Tecnológicos (Ejemplo Parcial)

| Control (Anexo A 2022) | Descripción Corta | ¿Aplica? (Sí/No) | Justificación de Inclusión o Exclusión | Estado de Implementación |
|---|---|---|---|---|
| **8.1 Dispositivos de usuario final (BYOD - Bring Your Own Device / Laptops)** | Proteger dispositivos que manejan información. | Sí | Reduce el riesgo de pérdida de datos por robo de laptops. | **Implementado** (MDM - Mobile Device Management configurado). |
| **8.7 Protección contra malware** | Antivirus / EDR (Endpoint Detection and Response). | Sí | Requerido para prevenir ransomware y virus. | **Implementado**. |
| **8.11 Enmascaramiento de datos** | Anonimizar datos en entornos de prueba o desarrollo. | Sí | Obligatorio por regulaciones de privacidad de datos personales. | Planeado (Scripts en desarrollo). |
| **8.13 Copias de seguridad de la información** | Backups regulares. | Sí | Crítico para la disponibilidad y recuperación de desastres (Ransomware). | **Implementado** (Backups diarios). |


## 2. Aprobación y Mantenimiento
El CISO debe mantener actualizado el SoA a medida que la organización evoluciona, adopta nuevas tecnologías o altera sus procesos.

- **Elaborado por:** [Responsable de Seguridad]
- **Aprobado por:** [Alta Dirección]
- **Fecha de Aprobación:** [Fecha]
- **Versión:** 1.0
