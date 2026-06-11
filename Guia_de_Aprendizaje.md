# 12. Guía de Aprendizaje — Implementación de un SGSI basado en ISO/IEC 27001

**Propósito:** Proporcionar una ruta de estudio estructurada para comprender los fundamentos de ISO/IEC 27001 y aplicar las 12 plantillas documentales de este repositorio en un proyecto real de implementación.

**Audiencia:** Profesionales de seguridad, TI, cumplimiento normativo y estudiantes que inician en la gestión de seguridad de la información.

---

## Estructura de la guía

La ruta de aprendizaje se divide en 6 módulos que siguen el ciclo PDCA (Planificar-Hacer-Verificar-Actuar). Cada módulo incluye objetivos, lecturas obligatorias, ejercicios prácticos y preguntas de autoevaluación.

---

## Módulo 1: Fundamentos del SGSI

### Objetivos
- Comprender qué es un SGSI y por qué es necesario.
- Conocer la tríada CIA (Confidencialidad, Integridad, Disponibilidad).
- Entender el ciclo PDCA como base del modelo de mejora continua.
- Familiarizarse con la estructura de ISO/IEC 27001 y su Anexo A.

### Lecturas
1. **Documento 00** — Guía Resumen ISO 27001 (leer completo).
2. ISO/IEC 27001:2022 — Cláusulas 0 a 3 (Introducción y Alcance). Se consigue en iso.org o sitios autorizados.

### Ejercicios
1. Haz un mapa conceptual que relacione: SGSI, CIA, PDCA, Cláusulas 4-10 y Anexo A.
2. Explica con tus palabras por qué el ciclo PDCA es útil para la seguridad de la información.
3. Identifica 3 organizaciones de tu entorno y describe brevemente qué activos de información manejan.

### Autoevaluación
- ?Que es la tríada CIA y por qué es importante?
- ?Cuales son las 4 etapas del ciclo PDCA?
- ?Cuantos controles tiene el Anexo A de ISO 27001:2022 y en cuantos dominios se organizan?
- ?Cual es la diferencia entre una cláusula obligatoria y un control del Anexo A?

---

## Módulo 2: Contexto, Liderazgo y Planificación (Cláusulas 4, 5 y 6)

### Objetivos
- Definir el alcance del SGSI.
- Redactar una política de seguridad alineada al negocio.
- Establecer una metodología de evaluación de riesgos.
- Crear un plan de tratamiento de riesgos con ejemplos concretos.
- Elaborar la Declaración de Aplicabilidad (SoA).

### Lecturas
1. **Documento 01** — Alcance del SGSI.
2. **Documento 02** — Política de Seguridad de la Información.
3. **Documento 03** — Metodología de Evaluación de Riesgos.
4. **Documento 04** — Plan de Tratamiento de Riesgos.
5. **Documento 05** — Declaración de Aplicabilidad (SoA).

### Ejercicios
1. Define el alcance del SGSI para una empresa ficticia (ej. "TechSolutions S.A., 50 empleados, oficina en Madrid, servicio de venta online").
2. Redacta una política de seguridad de 1 párrafo para esa empresa.
3. Identifica 3 activos, asigna una amenaza y vulnerabilidad a cada uno, calcula el riesgo usando la fórmula del Documento 03.
4. Crea un plan de tratamiento con 2 riesgos en la tabla del Documento 04.
5. Revisa los 4 dominios del SoA (Documento 05) y decide si los controles listados aplican a tu empresa ficticia.

### Autoevaluación
- ?Que información debe contener el documento de alcance?
- ?Cual es la formula para calcular el nivel de riesgo?
- ?Cuales son las 4 opciones de tratamiento de riesgos?
- ?Que proposito tiene la Declaración de Aplicabilidad?
- ?Por qué el SoA se considera un documento crítico en una auditoría?

---

## Módulo 3: Soporte y Operación (Cláusulas 7 y 8)

### Objetivos
- Definir objetivos de seguridad medibles (KPIs).
- Establecer un procedimiento de gestión de incidentes.
- Implementar controles de acceso y clasificación de la información.

### Lecturas
1. **Documento 06** — Objetivos de Seguridad de la Información.
2. **Documento 07** — Procedimiento de Gestión de Incidentes.
3. **Documento 08** — Política de Control de Accesos.
4. **Documento 09** — Política de Clasificación y Manejo de la Información.

### Ejercicios
1. Define 3 objetivos de seguridad para tu empresa ficticia con métricas y metas.
2. Dibuja un diagrama de flujo del proceso de gestión de incidentes (4 fases).
3. Clasifica 5 documentos o datos reales de tu organización (o la ficticia) en los 4 niveles del Documento 09.
4. Redacta un procedimiento de "alta y baja de usuarios" basado en el Documento 08.
5. Simula un incidente de phishing: escribe los pasos que seguiría el CSIRT en cada fase.

### Autoevaluación
- ?Que caracteristicas debe tener un objetivo de seguridad segun ISO 27001?
- ?Cual es la diferencia entre un evento y un incidente de seguridad?
- ?Cuales son las 4 fases de la respuesta a incidentes?
- ?En que se diferencia el nivel "Confidencial" del "Estrictamente Confidencial"?
- ?Que es el principio de minimo privilegio?

---

## Módulo 4: Continuidad del Negocio

### Objetivos
- Comprender los conceptos de RTO y RPO.
- Diseñar estrategias de recuperación ante desastres.
- Planificar pruebas de continuidad.

### Lecturas
1. **Documento 10** — Plan de Continuidad del Negocio (BCP) y Recuperación ante Desastres (DRP).

### Ejercicios
1. Para 3 sistemas de tu empresa ficticia (ej. web, ERP, correo), define RTO y RPO.
2. Investiga y documenta qué significa la regla 3-2-1 de backups.
3. Redacta un escenario de prueba de escritorio (tabletop exercise) para un ataque de ransomware.
4. Identifica qué roles serían necesarios en un equipo de recuperación para tu organización.

### Autoevaluación
- ?Cual es la diferencia entre RTO y RPO?
- ?En que consiste la regla 3-2-1 para backups?
- ?Bajo que criterios se activa un BCP/DRP?
- ?Con que frecuencia se recomienda realizar pruebas de continuidad?

---

## Módulo 5: Evaluación del Desempeño y Mejora (Cláusulas 9 y 10)

### Objetivos
- Comprender el proceso de auditoría interna.
- Identificar tipos de hallazgos y acciones correctivas.
- Relacionar la auditoría con la mejora continua del SGSI.

### Lecturas
1. **Documento 11** — Procedimiento de Auditoría Interna del SGSI.
2. ISO/IEC 27001:2022 — Cláusula 9 (Evaluación del desempeño) y Cláusula 10 (Mejora).

### Ejercicios
1. Diseña un plan de auditoría interna de 1 día para tu empresa ficticia: define qué áreas visitar, qué controles revisar y a quién entrevistar.
2. Redacta 2 hallazgos simulados: una no conformidad menor y una oportunidad de mejora.
3. Para la no conformidad del punto anterior, escribe un análisis de causa raíz y un plan de acción correctiva.
4. Prepara una lista de verificación (checklist) de 10 preguntas para auditar el control de accesos (Documento 08).

### Autoevaluación
- ?Con que frecuencia minima debe realizarse una auditoría interna?
- ?Que requisito de independencia debe cumplir el equipo auditor?
- ?Cuales son los 3 tipos de hallazgo en una auditoría?
- ?Que pasos debe seguir una acción correctiva?
- ?Por qué la auditoría interna es importante antes de una auditoría de certificación?

---

## Módulo 6: Proyecto Integrador

### Objetivos
- Aplicar todos los conocimientos en un proyecto simulado completo.
- Integrar los 12 documentos en un SGSI coherente.
- Prepararse para una auditoría de certificación.

### Ejercicio final

Implementa un SGSI completo para una organización ficticia llamada "[Nombre de la Organización]" siguiendo estos pasos:

1. **Define el contexto** (Documento 01): Describe la organización, sus ubicaciones, departamentos y partes interesadas.
2. **Redacta la política** (Documento 02): Compromiso de dirección y principios.
3. **Evalúa riesgos** (Documento 03 y 04): Identifica al menos 5 riesgos, calcula su nivel y propón tratamiento.
4. **Elabora la SoA** (Documento 05): Revisa los 93 controles del Anexo A y determina aplicabilidad (mínimo 15 filas completas).
5. **Define objetivos** (Documento 06): Establece 3-5 KPIs con metas medibles.
6. **Documenta procesos** (Documentos 07, 08, 09, 10): Incidentes, accesos, clasificación y continuidad.
7. **Prepara la auditoría** (Documento 11): Diseña el plan y los criterios de auditoría interna.

Al finalizar, tendrás un SGSI documentado listo para una revisión por la dirección.

---

## Recursos complementarios

- ISO/IEC 27001:2022 — Texto oficial de la norma (iso.org).
- ISO/IEC 27002:2022 — Guía de implementación de los controles del Anexo A.
- NIST SP 800-53 — Catálogo de controles de seguridad (referencia complementaria).
- NIST SP 800-30 — Guía para evaluaciones de riesgo (complementa el Documento 03).

---

## Glosario rápido de conceptos clave

| Concepto | Definición breve |
|----------|------------------|
| Activo | Cualquier cosa que tenga valor para la organización (dato, persona, equipo, instalación). |
| Amenaza | Causa potencial de un incidente no deseado (ej. hacker, fuego, error humano). |
| Vulnerabilidad | Debilidad que puede ser explotada por una amenaza (ej. software sin parche, puerta sin cerradura). |
| Riesgo | Efecto de la incertidumbre sobre los objetivos, combinación de probabilidad e impacto. |
| Riesgo residual | Riesgo que permanece después de aplicar controles de tratamiento. |
| Control | Medida que modifica o mantiene el riesgo (política, procedimiento, mecanismo técnico). |
| SoA | Documento que lista los controles del Anexo A y justifica su aplicabilidad. |
| RTO | Tiempo máximo aceptable de interrupción de un servicio. |
| RPO | Cantidad máxima de datos que se puede perder (antigüedad máxima del backup). |

---

*Documento 12 — Guía de Aprendizaje. Parte del kit de plantillas ISO/IEC 27001.*
