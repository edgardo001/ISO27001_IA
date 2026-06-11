# 03. Metodología de Evaluación y Tratamiento de Riesgos

**Propósito:** Definir cómo la organización identifica, analiza, evalúa y trata los riesgos de seguridad de la información.

## 1. Frecuencia de Evaluación
Las evaluaciones de riesgos se realizarán:
- Anualmente.
- Cuando se introduzcan cambios significativos en el negocio, la tecnología o el entorno de amenazas.

## 2. Identificación de Activos y Riesgos
### 2.1. Inventario de Activos
Se debe identificar y clasificar la información y los activos relacionados que están dentro del alcance del SGSI (hardware, software, personas, datos, instalaciones).

### 2.2. Identificación de Amenazas y Vulnerabilidades
Para cada activo o grupo de activos, se identificarán las amenazas (ej. robo, malware, fuego) y las vulnerabilidades (ej. software desactualizado, falta de control físico).

## 3. Análisis y Evaluación de Riesgos (Cálculo del Nivel de Riesgo)
El Riesgo se calcula en función de la **Probabilidad** de que ocurra una amenaza y el **Impacto** que tendría sobre la Confidencialidad, Integridad y Disponibilidad.

**Fórmula de Riesgo:** `Riesgo = Probabilidad x Impacto`

### Tabla de Probabilidad (1 a 5)
1. Rara vez (1/5 años)
2. Improbable (1/2 años)
3. Posible (1 vez al año)
4. Probable (1 vez al mes)
5. Casi Seguro (1 vez por semana o más)

### Escala de Impacto (1 a 5)
1. Insignificante (Sin interrupción, daño mínimo)
2. Menor (Breve interrupción)
3. Moderado (Pérdida financiera manejable, impacto en reputación local)
4. Mayor (Pérdida financiera importante, impacto en clientes)
5. Crítico (Amenaza la supervivencia del negocio)

### Matriz de Aceptación del Riesgo
- **Riesgo Bajo (1 - 6):** Aceptable. Monitorizar.
- **Riesgo Medio (8 - 12):** Requiere mitigación a medio plazo.
- **Riesgo Alto (15 - 20):** Requiere medidas correctivas inmediatas.
- **Riesgo Crítico (25):** Inaceptable. Detener actividad hasta mitigarlo.

## 4. Opciones de Tratamiento de Riesgos
Para cada riesgo inaceptable, se debe seleccionar una de las siguientes opciones:
1. **Mitigar:** Aplicar controles de seguridad (basados en el Anexo A de ISO 27001) para reducir el riesgo.
2. **Evitar:** Cambiar procesos o tecnologías para eliminar el riesgo completamente.
3. **Transferir:** Compartir el riesgo con terceros (ej. comprar un seguro, externalizar a un proveedor en la nube).
4. **Aceptar:** Si el costo de mitigar es superior al impacto potencial (requiere aprobación de dirección).

## 5. Propietarios de Riesgos
Cada riesgo identificado debe ser asignado a un "Propietario del Riesgo", quien es responsable de aprobar el plan de tratamiento.
