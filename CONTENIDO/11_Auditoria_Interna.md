# 11. Procedimiento de Auditoría Interna del SGSI

**Propósito:** Establecer un enfoque sistemático e independiente para examinar el Sistema de Gestión de Seguridad de la Información (SGSI) interno, confirmando que cumple con los requisitos de ISO 27001 y las políticas de la propia organización.

## 1. Frecuencia y Planificación de Auditorías
- Se realizará al menos **una vez al año** una auditoría interna integral, de preferencia un par de meses antes de la auditoría externa de revisión y certificación.
- Se crearán **Planes de Auditoría** más frecuentes y específicos si surgen no conformidades detectadas recurrentes, si hay incidentes de seguridad significativos o cuando ocurran cambios importantes en la estructura o el stack tecnológico.

## 2. Equipo Auditor
- El **Auditor Líder** debe poseer conocimientos en ISO/IEC 27001 y técnicas de auditoría.
- **Independencia:** Los auditores no pueden auditar su propio trabajo. Es decir, un miembro del equipo de Redes (TI) no auditará los controles de acceso de la red, pero podría auditar los de Recursos Humanos, o viceversa, o bien se contratará a una consultora externa que evalúe y ejecute la auditoría interna.

## 3. Criterios, Alcance y Metodología de la Auditoría
### Aspectos y Controles a Auditar (El Plan)
- Políticas de Seguridad y Cumplimiento Legal (Entrevistas).
- Examen de evaluación y tratamiento de riesgos (Revisión que la fórmula se aplicó correctamente y la dirección firmó los riesgos).
- Validación de que los controles técnicos declarados en el **SoA (Documento 05)** realmente se implementan como se afirma (Ej. Solicitar pantallazo de que MFA - Multi-Factor Authentication está activo, solicitar log de alta de un empleado).

### Metodología:
1. **Reunión de Apertura:** Se aclara a los dueños de los procesos qué se va a revisar.
2. **Ejecución:** Evidencias / Observaciones / Entrevistas.
3. **Reunión de Cierre:** Presentación preliminar de hallazgos para evitar desacuerdos.
4. **Informe de Auditoría:** Documento estructurado y detallado emitido a la Alta Dirección y al CISO.

## 4. Tipos de Hallazgos
Tras evaluar una cláusula o control, el auditor podrá reportar:
- **No Conformidad Mayor:** Ausencia de un proceso clave del SGSI para implementar la ISO 27001, ignorancia evidente de sus controles en toda la organización o una gran brecha que amenaza la seguridad.
- **No Conformidad Menor:** Un proceso implementado funciona mayormente pero tiene fisuras limitadas (ej. 1 de 20 laptops revisadas no tenía disco cifrado, un registro de control de acceso lleva sin rellenarse un mes en la recepción).
- **Oportunidad de Mejora / Observación:** No se viola la norma, pero el auditor sugiere una técnica o herramienta que podría mejorar la madurez de la seguridad sin ser obligatorio (ej. automatizar algo manual).

## 5. Acciones Correctivas
Si se emite una **No Conformidad**, el propietario del área auditada debe:
1. Realizar un **Análisis Causa Raíz** (Por qué falló).
2. Proponer a Corto/Medio Plazo cómo corregirlo.
3. Firmar la acción correctiva. El CISO o el auditor internó lo supervisará en evaluaciones futuras (Seguimiento).
