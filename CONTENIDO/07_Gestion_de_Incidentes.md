# 07. Procedimiento de Gestión de Incidentes de Seguridad

**Propósito:** Garantizar un enfoque consistente y efectivo aplicable al manejo de incidentes de seguridad, incluyendo comunicación, mitigación y recuperación oportuna.

## 1. Definiciones
- **Evento de Seguridad:** La presencia de una anomalía en un sistema, servicio o red que indica un posible fallo o incumplimiento de la política. (Ej. Varios intentos de inicio de sesión fallidos).
- **Incidente de Seguridad:** Un evento (o serie de eventos) a los que se les atribuye una probabilidad alta de comprometer las operaciones o la información de la empresa. (Ej. Cuenta bloqueada e intento de transferencia no autorizada, ransomware detectado).

## 2. Roles y Responsabilidades
- **Empleados / Usuarios:** Reportar inmediatamente cualquier sospecha de incidente (Ej. correo extraño, dispositivo perdido).
- **Equipo de Respuesta a Incidentes (CSIRT - Computer Security Incident Response Team / CISO - Chief Information Security Officer):** Identificar, clasificar, contener, erradicar y recuperar los sistemas afectados.

## 3. Fases de Respuesta a Incidentes
### Fase 1: Preparación
- Asegurarse de tener backups, logs centralizados (SIEM - Security Information and Event Management), canales de comunicación out-of-band y herramientas de análisis forense listas.

### Fase 2: Detección y Análisis (Clasificación)
- Un usuario reporta o el sistema de alertas detecta el evento.
- TI o el CSIRT analiza el alcance. ¿Es un falso positivo? Si es real, clasificar la **Severidad** (Baja, Media, Alta, Crítica).

### Fase 3: Contención, Erradicación y Recuperación
- **Contención:** Detener la propagación (ej. desconectar de la red la PC infectada, bloquear cuentas comprometidas).
- **Erradicación:** Eliminar la causa raíz (ej. borrar el malware, cerrar la vulnerabilidad, resetear la contraseña).
- **Recuperación:** Validar los sistemas y devolverlos a operación normal de manera progresiva.

### Fase 4: Revisión Post-Incidente (Lecciones Aprendidas)
- Analizar qué ocurrió, por qué ocurrió, y cómo se puede mejorar el proceso o la seguridad para que no vuelva a pasar (Actualizar Evaluación de Riesgos y Plan de Tratamiento si aplica).

## 4. Flujo de Comunicación y Reportes Regulatorios
En caso de fuga de datos personales, el CSIRT notificará a la Dirección Legal/Cumplimiento para, si aplica, informar a la autoridad de protección de datos (Ej. GDPR - General Data Protection Regulation / RGPD en 72h) y a los clientes afectados.

## 5. Contactos de Emergencia
- **Mesa de Ayuda (HelpDesk):** soporte@... / Extensión 1234
- **CISO:** ciso@... / Teléfono Móvil
