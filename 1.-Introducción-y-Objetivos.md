# 1. Introducción

El presente documento describe el diseño, análisis y especificación del Sistema de Gestión de Citas Médicas, una solución destinada a optimizar la administración de citas entre pacientes y médicos dentro de una clínica.
El sistema centraliza los procesos de registro, agendamiento, modificación, cancelación, notificaciones, y gestión de disponibilidad, permitiendo una experiencia eficiente y confiable para todos los actores involucrados.

El propósito de este documento es proporcionar una visión clara y formal de los requisitos, funcionalidades y componentes del sistema, permitiendo su adecuada implementación, validación y mantenimiento.

# 2. Objetivos del Proyecto
## 2.1 Objetivo General

Desarrollar un sistema web que permita gestionar de manera eficiente las citas médicas de una clínica, garantizando una experiencia intuitiva, segura y confiable para pacientes, médicos y administradores.

## 2.2 Objetivos Específicos

Facilitar el agendamiento de citas mediante visualización de disponibilidad médica en tiempo real.

Permitir a los pacientes modificar o cancelar sus citas según reglas predefinidas.

Proporcionar a los médicos herramientas para gestionar sus horarios de disponibilidad y bloqueos especiales.

Notificar automáticamente a pacientes y médicos sobre la creación, modificación o cancelación de citas.

Centralizar la información mediante historiales, reportes y paneles administrativos.

Garantizar el cumplimiento de requisitos funcionales y no funcionales, incluyendo seguridad, rendimiento, usabilidad y escalabilidad.

Mantener una arquitectura modular que permita futuras ampliaciones y mantenibilidad del sistema.

# 3. Alcance del Sistema

El sistema abarca los siguientes procesos:

Gestión de usuarios: pacientes, médicos y administradores.

Administración de especialidades médicas.

Gestión completa de citas: creación, modificación, cancelación y consulta.

Administración de disponibilidad médica y bloqueos excepcionales.

Generación de notificaciones automáticas.

Consulta de historiales y reportes operativos.

Registro de auditorías para eventos relevantes.

El sistema no contempla:

Gestión de historias clínicas o diagnósticos.

Facturación médica.

Integración con sistemas externos (salvo correo electrónico).

Pagos en línea.

# 4. Actores del Sistema

<html>
<body>
<!--StartFragment-->
Actor | Descripción
-- | --
Paciente | Usuario que agenda, modifica y cancela citas. Consulta su historial.
Médico | Usuario que define horarios, atiende citas y administra su agenda.
Administrador | Supervisa la operación del sistema, administra usuarios y parametriza reglas.
Sistema Externo de Correo | Servicio que envía notificaciones automáticas.

<!--EndFragment-->
</body>
</html>

