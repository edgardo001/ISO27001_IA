# 10. Plan de Continuidad del Negocio (BCP - Business Continuity Plan) y Recuperación ante Desastres (DRP - Disaster Recovery Plan)

**Propósito:** Garantizar que la organización pueda continuar operando sus procesos críticos o recuperarlos en un tiempo aceptable durante o después de una interrupción grave (desastre natural, ciberataque, fallo sistémico).

## 1. Alcance
Este plan cubre los sistemas de información críticos de [Nombre de la Empresa], las infraestructuras que los soportan y las ubicaciones clave.

## 2. Análisis de Impacto al Negocio (BIA - Business Impact Analysis)
El BIA permite identificar qué procesos son vitales. Para cada proceso crítico informático, se debe definir:
- **RTO (Recovery Time Objective - Objetivo de Tiempo de Recuperación):** El tiempo máximo que el sistema puede estar caído antes de causar un daño inaceptable al negocio (Ej. Servidor Web: 4 horas / ERP - Enterprise Resource Planning Interno: 24 horas).
- **RPO (Recovery Point Objective - Objetivo de Punto de Recuperación):** La cantidad máxima de datos que la empresa está dispuesta a perder (Ej. Base de Datos: 1 hora de pérdida / Archivos locales: 24 horas).

## 3. Estrategias de Recuperación
De acuerdo con el RTO y RPO, se implementan las siguientes estrategias:
- **Alta Disponibilidad (HA - High Availability):** Los servidores críticos están replicados en tiempo real en la nube para un RTO cercano a 0 (ej. Auto-Scaling Groups, Bases de datos Multi-AZ - Availability Zone).
- **Copias de Seguridad (Backups):** Regla del 3-2-1 (3 copias de datos, 2 medios diferentes, 1 copia off-site/nube inmutable contra ransomware).
- **Sitio de Contingencia:** En caso de que la oficina principal no sea accesible, los empleados clave poseen laptops con VPN (Virtual Private Network) y trabajarán de manera remota (Home Office).

## 4. Activación del Plan (Criterio de Invocación)
El BCP/DRP no se activa por un fallo menor. Solo lo invocará el [Director Ejecutivo o CISO] si:
1. El tiempo de resolución estimado supera el RTO de un sistema crítico o la capacidad de respuesta normal de TI.
2. Hay un evento que imposibilita de forma permanente o extensa el edificio físico.
3. Se produce un compromiso mayor como un Ransomware generalizado en la red.

## 5. Equipos de Recuperación y Roles de Emergencia
- **Líder de Incidente:** Responsable de invocar el plan, comunicarse con la Junta Directiva y liderar la crisis.
- **Equipo de Recuperación de TI:** Responsable de restaurar desde copias de seguridad, aislar fallos, proveer conectividad y levantar infraestructuras limpias.
- **Portavoz / Relaciones Públicas:** Encargado de hablar con prensa, reguladores y notificar a los clientes qué ocurre de forma controlada y legal.

## 6. Pruebas y Simulacros
Todo plan de continuidad es solo teórico hasta que se prueba.
Se realizará:
- **Revisión de Escritorio (Tabletop Exercise):** Anualmente, los líderes discutirán escenarios hipotéticos sobre un tablero.
- **Prueba Técnica de Recuperación (Fail-over test):** Semestralmente TI restaurará backups en vivo (entorno aislado) para validar RTOs y RPOs.
- Las lecciones aprendidas se documentarán para mejorar este BCP.
