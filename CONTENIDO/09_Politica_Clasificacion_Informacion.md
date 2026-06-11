# 09. Política de Clasificación y Manejo de la Información

**Propósito:** Asegurar que la información reciba un nivel apropiado de protección acorde a su valor, requisitos legales e importancia para la organización.

## 1. Niveles de Clasificación
Toda la información de la empresa (digital o en papel) debe clasificarse en alguno de los siguientes 4 niveles. Cuanto más alto sea el nivel, mayores deben ser las medidas de protección.

### Nivel 1: Pública
- **Descripción:** Información que está libremente disponible para cualquiera o aprobada para distribución pública.
- **Ejemplos:** Notas de prensa, material de marketing publicado, información del sitio web comercial.
- **Protección requerida:** No requiere controles de confidencialidad, pero sí controles de integridad para evitar modificaciones no autorizadas.

### Nivel 2: Uso Interno (o Privada)
- **Descripción:** Información operativa del día a día, cuyo acceso está restringido a los empleados de la organización y contratistas con NDA (Non-Disclosure Agreement) firmado. 
- **Ejemplos:** Directorio telefónico de la empresa, manuales de usuario estándar, políticas internas que no sean sensibles.
- **Protección requerida:** Acceso mediante red corporativa y contraseña básica. Si se difunde no causa daño grave, pero está prohibido.

### Nivel 3: Confidencial
- **Descripción:** Información sensible que, de conocerse de manera no autorizada, perjudica negativamente a la organización, sus clientes o socios de negocio.
- **Ejemplos:** Datos personales de clientes o empleados (sometidos a leyes de privacidad), código fuente de software crítico, planes estratégicos, listas de precios no lanzados.
- **Protección requerida:** Cifrado en tránsito y en reposo requerido, control de acceso limitado estrictamente a individuos que "necesitan saber" mediante MFA (Multi-Factor Authentication). Prohibido extraer el contenido a medios no autorizados (USB - Universal Serial Bus).

### Nivel 4: Estrictamente Confidencial (Punta de Lanza / Secreta)
- **Descripción:** Información altamente crítica. Una fuga significaría un desastre para la viabilidad de la compañía, problemas legales extremos o multas millonarias.
- **Ejemplos:** Claves criptográficas raíces, algoritmos de negocio propietario en desarrollo, M&A (Mergers and Acquisitions / Fusiones y Adquisiciones en curso).
- **Protección requerida:** Aislamiento extremo, acceso supervisado por la más alta gerencia, logs forenses por cada acceso, almacenamiento en repositorios ultra-seguros, cifrado irrompible.

## 2. Etiquetado (Marking)
Los documentos digitales (Metadatos/Watermarks) y los impresos deberán de contar de forma clara y visible con la clasificación correspondiente (ej. en el pie o encabezado: *"Aviso: CONFIDENCIAL"*).

## 3. Disposición y Destrucción Segura
Al finalizar la vida útil de un proceso, papel confidencial o disco duro informático:
- Los papeles se destruirán usando trituradoras de microcorte.
- Los discos duros e información digital se usarán técnicas de borrado seguro avaladas por la industria o mediante desmagnetizado o destrucción física del HDD (Hard Disk Drive) / SSD (Solid State Drive).
