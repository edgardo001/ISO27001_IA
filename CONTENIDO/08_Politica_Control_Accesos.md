# 08. Política de Control de Accesos

**Propósito:** Restringir el acceso a la información y a los servicios para prevenir el uso no autorizado. Aplica para control de accesos lógicos y gestión de privilegios.

## 1. Principios de Acceso
- **Mínimo Privilegio:** Los usuarios solo recibirán los derechos de acceso estrictamente necesarios para su trabajo.
- **Necesidad de Saber:** El derecho a leer o utilizar ciertos datos solo debe concederse a los individuos cuya función lo exija explícitamente.

## 2. Gestión de Ciclo de Vida del Usuario (Altas, Bajas y Modificaciones)
### 2.1. Concesión de Acceso (Registro de usuarios)
- Todo acceso a sistemas internos DEBE estar vinculado a una identidad única. No se permiten cuentas de usuario genéricas o compartidas sin justificación documentada (y en ese caso, requieren trazabilidad especial).
- Una solicitud formal de recursos/puestos debe ser aprobada por el gerente directo o dueño del activo (data owner).

### 2.2. Modificación de Acceso
- Los privilegios cambiarán al instante en que el usuario cambie de rol en la empresa. El departamento de TI ejecutará la actualización tras la notificación de Recursos Humanos.

### 2.3 Eliminación y Revocación de Acceso (Bajas)
- Cuando el contrato expira o un empleado se va, HR notificará a TI antes de su salida. TI deshabilitará **todas sus cuentas (red, correo, VPN - Virtual Private Network, llaves físicas)** el último día de labor o inmediatamente si el riesgo lo requiere (ej. despido forzoso).

## 3. Revisión Periódica de Derechos de Acceso
- Los administradores de sistemas y los dueños de los activos revisarán semestralmente los accesos concedidos.
- Las cuentas de los Administradores de Sistemas (Superusuarios o "Root") se revisarán y auditarán con mayor rigor, trimestralmente, detectando posibles usos indebidos.

## 4. Autenticación y Contraseñas
- **Gestión Segura de Contraseñas:** 
  - Longitud mínima de 12 caracteres.
  - Complejidad y expiración basadas en los estándares actuales de la industria (Ej. NIST - National Institute of Standards and Technology 800-63).
- **Uso de MFA (Multi-Factor Authentication):** Todo el acceso remoto (VPN - Virtual Private Network), correos web y acceso a sistemas de misión crítica requerirán un segundo factor de autenticación obligatorio.

## 5. Accesos Remotos y VPN
- Los teletrabajadores se conectarán a aplicaciones internas exclusivamente a través del software VPN aprobado y el equipo (computadora/laptop) suministrado por la empresa, aplicando políticas EDR (Endpoint Detection and Response) y Firewalls activados.
