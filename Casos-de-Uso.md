# CU-01 – Registrar Paciente
| Campo              | Detalle                                                                 |
|--------------------|-------------------------------------------------------------------------|
| **Nombre**         | CU-01 Registrar Paciente                                                |
| **Actor**          | Paciente                                                                |
| **Descripción**    | Permite que un nuevo paciente se registre en el sistema.                |
| **Flujo Básico**   | 1. El paciente ingresa al formulario de registro. <br> 2. Completa los datos requeridos. <br> 3. El sistema valida la información. <br> 4. El sistema registra la cuenta. |
| **Flujos Alternos**| A1. Datos incompletos → el sistema muestra mensaje. <br> A2. Correo ya existe → registro rechazado. |

# CU-02 – Iniciar Sesión
| Campo              | Detalle                                                                |
|--------------------|------------------------------------------------------------------------|
| **Nombre**         | CU-02 Iniciar Sesión                                                   |
| **Actor**          | Paciente / Médico / Administrador                                      |
| **Descripción**    | Permite que el usuario acceda al sistema.                              |
| **Flujo Básico**   | 1. Usuario ingresa credenciales. <br> 2. El sistema valida la información. <br> 3. Acceso concedido. |
| **Flujos Alternos**| A1. Credenciales incorrectas → mostrar error. <br> A2. Cuenta bloqueada. |

# CU-03 – Registrar Disponibilidad del Médico
| Campo              | Detalle                                                                |
|--------------------|------------------------------------------------------------------------|
| **Nombre**         | CU-03 Registrar Disponibilidad del Médico                              |
| **Actor**          | Médico                                                                 |
| **Descripción**    | El médico define sus horarios regulares de atención.                   |
| **Flujo Básico**   | 1. El médico accede a su perfil. <br> 2. Abre módulo de disponibilidad. <br> 3. Registra días y horarios. <br> 4. El sistema guarda la información. |
| **Flujos Alternos**| A1. Horario en conflicto con bloqueos.                                 |

# CU-04 – Registrar Bloqueo de Horario
| Campo              | Detalle                                                                |
|--------------------|------------------------------------------------------------------------|
| **Nombre**         | CU-04 Registrar Bloqueo de Horario                                     |
| **Actor**          | Médico                                                                 |
| **Descripción**    | El médico bloquea horarios en los que no estará disponible.            |
| **Flujo Básico**   | 1. El médico selecciona un intervalo. <br> 2. Indica motivo. <br> 3. El sistema registra el bloqueo. |
| **Flujos Alternos**| A1. Bloqueo se superpone con citas → sistema rechaza operación.        |

# CU-05 – Agendar Cita
| Campo              | Detalle                                                                 |
|--------------------|---------------------------------------------------------------------------|
| **Nombre**         | CU-05 Agendar Cita                                                        |
| **Actor**          | Paciente                                                                  |
| **Descripción**    | Permite que el paciente agende una nueva cita con un médico.              |
| **Flujo Básico**   | 1. El paciente busca médico o especialidad. <br> 2. Selecciona disponibilidad. <br> 3. Ingresa motivo. <br> 4. El sistema valida el horario. <br> 5. La cita queda registrada. |
| **Flujos Alternos**| A1. Horario no disponible. <br> A2. Médico con bloqueo.                   |

# CU-06 – Modificar Cita
| Campo              | Detalle                                                                |
|--------------------|------------------------------------------------------------------------|
| **Nombre**         | CU-06 Modificar Cita                                                   |
| **Actor**          | Paciente                                                               |
| **Descripción**    | El paciente puede modificar la fecha u hora de una cita futura.        |
| **Flujo Básico**   | 1. Selecciona cita futura. <br> 2. Selecciona nueva fecha/hora. <br> 3. El sistema valida reglas. <br> 4. La cita se actualiza. |
| **Flujos Alternos**| A1. Tiempo límite de modificación expirado. <br> A2. Nuevo horario no disponible. |

# CU-07 – Cancelar Cita
| Campo              | Detalle                                                                 |
|--------------------|---------------------------------------------------------------------------|
| **Nombre**         | CU-07 Cancelar Cita                                                       |
| **Actor**          | Paciente                                                                  |
| **Descripción**    | Permite cancelar una cita que ya no se requiere.                          |
| **Flujo Básico**   | 1. Paciente selecciona la cita. <br> 2. Confirma cancelación. <br> 3. Sistema registra motivo. <br> 4. Médico recibe notificación. |
| **Flujos Alternos**| A1. Fuera del tiempo permitido para cancelar.                             |

# CU-08 – Consultar Agenda del Médico
| Campo              | Detalle                                                                |
|--------------------|------------------------------------------------------------------------|
| **Nombre**         | CU-08 Consultar Agenda del Médico                                      |
| **Actor**          | Médico                                                                 |
| **Descripción**    | Permite visualizar citas programadas en diferentes vistas.             |
| **Flujo Básico**   | 1. Médico accede a su agenda. <br> 2. Selecciona vista (día/semana/mes). <br> 3. El sistema muestra citas. |
| **Flujos Alternos**| No aplica.                                                             |

# CU-09 – Generar Reportes de Citas
| Campo              | Detalle                                                                  |
|--------------------|----------------------------------------------------------------------------|
| **Nombre**         | CU-09 Generar Reportes de Citas                                            |
| **Actor**          | Administrador                                                              |
| **Descripción**    | Permite generar reportes por estado, periodo, médico o especialidad.       |
| **Flujo Básico**   | 1. Administrador accede a módulo de reportes. <br> 2. Elige filtros. <br> 3. Genera reporte. <br> 4. Descarga o visualiza. |
| **Flujos Alternos**| A1. No existen datos → mostrar mensaje.                                    |

# CU-10 – Administrar Usuarios
| Campo              | Detalle                                                                  |
|--------------------|----------------------------------------------------------------------------|
| **Nombre**         | CU-10 Administrar Usuarios                                                 |
| **Actor**          | Administrador                                                              |
| **Descripción**    | Gestiona usuarios del sistema (crear, editar, desactivar).                |
| **Flujo Básico**   | 1. Administrador abre gestión de usuarios. <br> 2. Selecciona acción. <br> 3. Guarda cambios. |
| **Flujos Alternos**| A1. Datos inválidos. <br> A2. Usuario no existe.                           |
