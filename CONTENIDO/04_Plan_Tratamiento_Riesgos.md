# 04. Plan de Tratamiento de Riesgos (RTP - Risk Treatment Plan)

**Propósito:** Detallar las acciones específicas que se llevarán a cabo para tratar y mitigar los riesgos de seguridad inaceptables identificados durante la evaluación de riesgos.

## 1. Introducción
Este Plan de Tratamiento de Riesgos establece las contramedidas y los controles del Anexo A que se implementarán para reducir el riesgo residual a un nivel aceptable para la organización.

## 2. Registro de Tratamiento de Riesgos (Ejemplo Estructurado)

| ID Riesgo | Activo / Proceso Afectado | Descripción del Riesgo | Nivel de Riesgo Inicial | Opción de Tratamiento | Controles Seleccionados (Anexo A) | Acciones Específicas | Responsable | Fecha Límite | Estado |
|---|---|---|---|---|---|---|---|---|---|
| R-001 | Servidor Base de Datos | Acceso no autorizado de ex-empleados porque las cuentas no se desactivan a tiempo. | Alto (15) | Mitigar | A.5.15 Control de acceso, A.5.18 Derechos de acceso | Implementar script automatizado que deshabilita accesos al dar de baja en HR (Human Resources). | Dpto. TI | [Fecha] | En proceso |
| R-002 | Oficinas Corporativas | Pérdida de equipamiento por robo debido a falta de seguridad física. | Medio (12) | Mitigar | A.7.1 Perímetros de seguridad física, A.7.3 Aseguramiento de oficinas | Instalar sistema de CCTV (Closed-Circuit Television) y control por tarjeta RFID (Radio Frequency Identification) en accesos. | Facilities | [Fecha] | Planeado |
| R-003 | Datos de Clientes | Pérdida de datos por fallo catastrófico del Data Center principal. | Alto (20) | Transferir / Mitigar | A.8.13 Respaldos de información | Contratar servicio de Disaster Recovery en la nube (AWS - Amazon Web Services / Azure) con backups diarios. | Dpto. TI / CISO | [Fecha] | Completado |
| R-004 | Estaciones de Trabajo | Infección por Ransomware a través de correos de phishing. | Alto (16) | Mitigar | A.6.3 Concienciación sobre seguridad, A.8.7 Protección contra malware | Implementar EDR (Endpoint Detection and Response) en todos los equipos y realizar campaña anual de formación contra phishing. | CISO / RRHH | [Fecha] | En proceso |

## 3. Aceptación de Riesgos Residuales
Después de implementar los controles correspondientes, el nivel de riesgo disminuirá a lo que llamamos "Riesgo Residual".

*Los responsables (propietarios de los riesgos) reconocen y aprueban formalmente el riesgo residual restante después del tratamiento.*

- **Aprobado por (Director / Dueño del Riesgo):** ___________________
- **Fecha:** ___________________
