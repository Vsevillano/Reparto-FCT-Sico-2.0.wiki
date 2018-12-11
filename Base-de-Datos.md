La base de datos está compuesta de las siguientes entidades:

* **Usuarios**: son aquellos que se van a loguear en la web y disponen de los siguiente atributos:

  * _usuario_: alias para el usuario y por el cual se va a loguear
  * _rol_: determina los permisos en la web
    * admin(Administrador)
    * user(Profesor)
  * _nombre_: Nombre del usuario pero solo a nivel informativo.
  * _correo_: correo que se usará para la recuperación de contraseña.
  * _apellidos_: apellidos del usuario pero solo a nivel informativo.
  * _contraseña_: la cual va usarse para loguearse en la web.
  * _para_repartir_: es un atributo booleano que nos dirá si el profesor está habilitado para el reparto.
* **Empresas**: son aquellas que más tarde se van a asignar a un alumno para realizar la FCT y disponen de los siguiente atributos:

   * _nombre_
   * _cif_: el identificador de la empresa. Debe ser único
   * _teléfono_: usado luego por los profesores para ponerse en contacto con la misma.
   * _sede_a_trabajar_: sede donde trabajará el alumno.
   * _sede_principal_: sede principal de la empresa.
   * _persona_de_contacto_: persona de contacto de la empresa.
   * _email_: de la empresa
   * _representante_empresa_: jefe de la empresa.
   * _nif_representante_: identificador fiscal del representante.
   * _tutor_empresa_: nombre del tutor de la empresa.
   * _alumnos_de_asir_: número de alumnos que se solicita de asir.
   * _alumnos_de_daw_: número de alumnos que se solicita de daw.
   * _jornada_: tipo de jornada(media o completa)
   * _desempeño_alumno_: a lo que se dedicará el alumno en la empresa.
   * _observación_: otros datos que desee aportar.
   * _curso_académico_: el curso donde se han realizado las solicitudes.
* **Alumnos**: son aquellos que están matriculados y que son útiles para el reparto de empresas(FCT) y para el reparto de proyectos(PI). Disponen de los siguiente atributos:

  * _nombre_
  * _apellidos_
  * _FCTexento_: es usado para saber si está exento del reparto de la empresas.
  * _PIexento_: es usado para saber si está exento del reparto de proyectos integrados.
* **Solicitudes_Alumnos**: son aquellos que se importan desde el fichero .xlsx y que luego se guardarán en la tabla Alumnos.
   * _nombre_
   * _apellidos_
   * _grupo_: es usado para seleccionar el ciclo y grupo en el que se quiere insertar los alumnos.
* **Reparto_de_empresa**: es usada como su nombre indica para reparto de la FCT, por lo que en ésta tabla intervienen Alumnos y Empresas. Disponen de los siguientes atributos:

  * _Tutor(Usuario)_: Es el tutor de FCT. Nos permitirá en un futuro realizar una ponderación para saber cómo de cargado/solicitado está dicho profesor.
  * _Estudiante(Alumno)_: Es el alumno asignado para ir a la FCT.
  * _Empresa_: La empresa a asignar en la FCT.
  * _Valoración del alumno_: Valoración del (1-10), valoran la experiencia en dicha empresa.
  * _Valoración del tutor_: Valoración del profesor también del (1-10), donde se valora el trato de la empresa hacia al mismo.
  * _Observación del alumno_: Describe la experiencia en la empresa.
  * _Observación del profesor_: Describe la experiencia con la empresa.
* **Proyectos_integrados**: son como su nombre indica son proyectos para asignarlos al alumnos para su implementación o continuación del mismo. Disponen de los siguientes atributos:

  * _nombre_
  * _descripcón_
* **Reparto_de_proyectos**: se usa para asignar proyectos integrados a los alumnos. Dispone de los siguientes atributos:

  * _Tutor(Usuario)_: El tutor que se encargará de las revisiones del mismo.
  * _Estudiante_: Alumno que ha sido asignado para su implementación. Puede tener más de un estudiante asignado.
  * _Proyecto_: sobre el cual se va a trabajar.
* **Curso_académico**: son los años del curso por ejemplo: 17/18. Y disponen de los siguientes atributos:

  * _curso_
* **Solicitud_empresa**: es la encargada de almacenar las solicitudes realizadas por otras empresas que requieren que alumnos realicen su FCT en su empresa. Disponen de los atributos:

  * _nombre_empresa_: es el nombre a nivel informativo.
  * _cif_: identificador de la empresa en ésta tabla no es único ya que puede haber más solicitudes de la misma empresa.
  * _sede_a_trabajar_: sede donde trabajará el alumno.
  * _sede_principal_: sede principal de la empresa.
  * _persona_de_contacto_: persona de contacto de la empresa.
  * _email_: de la empresa
  * _teléfono_: de la empresa.
  * _representante_empresa_: jefe de la empresa.
  * _nif_representante_: identificador fiscal del representante.
  * _tutor_empresa_: nombre del tutor de la empresa.
  * _alumnos_de_asir_: número de alumnos que se solicita de asir.
  * _alumnos_de_daw_: número de alumnos que se solicita de daw.
  * _jornada_: tipo de jornada(media o completa)
  * _desempeño_alumno_: a lo que se dedicará el alumno en la empresa.
  * _observación_: otros datos que desee aportar.
  * _curso_académico_: el curso donde se han realizado las solicitudes.
* **Convocatoria**: Es la convocatoria que puede tener cada curso académico(SEPTIEMBRE, MARZO). Dispone de los siguientes atributos.

  * _convocatoria_: atributo único
* **Curso-ciclo**: Tabla donde se crea un ciclo + curso. Por ejemplo(1ºDAW):

  * _curso_: primero(1º) o segundo(2º).
  * _ciclo_: el ciclo al que pertenece (DAW, ASIR...).
* **Ciclos**: Ciclos que se imparten en el departamento. Son las agrupaciones de los módulos. Y dispone de los siguientes atributos:

  * _Nombre completo_: según BOJA. “Desarrollo de Aplicaciones Web”
  * _Siglas_: el nombre abreviado del ciclo por ejemplo: DAW.
  * _titular horas de 2º_: número de horas titulares del 2º curso.
  * _desdoble horas de 2º_: número de horas de desdoble del 2º curso.
  * _titular horas de 1º_: número de horas titulares del 1º curso.
  * _desdoble horas de 1º_: número de horas de desdoble del 1º curso
* **Grupos**: es el grupo de un ciclo. Por ejemplo: DAW-A, ASIR-B. Dispone de los siguientes atributos:

  * _grupo_: si es A/B/C…
  * _curso_ciclo_: al que pertenece como por ejemplo (1ºDAW)
* **Módulos**: son las asignaturas por las que dispone el instituto. Dispone de los siguientes atributos:

  * _nombre_: nombre completo de la asignatura.
  * _iniciales_: iniciales de la asignatura. Éste campo es único.
  * _horas_: el número de horas que dispone la asignatura.
  * _horas desdoble_: el número de horas de desdoble que dispone la asignatura.
  * _curso_ciclo_: al que pertenece como por ejemplo (1ºDAW).
* **Reparto_de_módulos_a_profesores**: es usada para el reparto de los módulo a un profesor. Dispone de los siguientes atributos:

  * _módulo_: módulo que se desea asignar.
  * _profesor_: al que se le asignará el módulo.
  * _desdoble_: si la asignación es de desdoble.
  * _curso_académico_: curso en el que se realiza el reparto.