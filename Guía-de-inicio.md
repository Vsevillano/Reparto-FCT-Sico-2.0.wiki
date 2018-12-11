# Guía de inicio

En esta guía, vamos a crear todo lo necesario para poner nuestra aplicación en producción. Para ello, vamos a ir de lo menos específico, a lo más específico, siguiendo un orden muy riguroso para que no tengamos ningún tipo de problema.

# Índice de contenido
- [Índice de contenido](#%C3%ADndice-de-contenido)
    - [Administrador](#administrador)
        - [Primer loggeo](#primer-loggeo)
        - [Cambio de contraseña del usuario admin](#cambio-de-contraseña-del-usuario-admin)
        - [Vista del usuario administrador](#vista-del-usuario-administrador)
        - [Menú del administrador](#menú-del-administrador)
        - [Configuración](#configuración)
        - [Gestión de cursos académicos](#gestión-de-cursos-académicos)
        - [Profesores](#profesores)
        - [Ciclos](#ciclos)
        - [Grupos](#grupos)
        - [Módulos](#módulos)
        - [Módulos-profesor](#módulos-profesor)
    - [Profesor](#profesor)
        - [Reparto](#reparto)
        - [Configuración](#configuración)
        - [Alumnos](#alumnos)
        - [FCT](#FCT)
        - [PI](#PI)



## Administrador
### Primer loggeo

Una vez hemos instalado la aplicación, y podemos acceder al index de nuestra web, se nos mostrará una vista de login de usuario, donde tendremos que loggearnos con el usuario administrador "**admin**", con la contraseña "**admin**" por defecto.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso1.png)

### Cambio de contraseña del usuario admin

Una vez nos hayamos loggeado con el usuario administrador "Admin", al ser la primera vez que iniciamos sesión, la aplicación nos pedirá que cambiemos la contraseña.
Para ello, introducimos la contraseña actual, introducimos la nueva contraseña, y repetimos la nueva contraseña y pulsamos en "**Cambiar contraseña**". En caso de no ser iguales las nuevas contraseñas, nos saltará un aviso de error. 
Si clicamos en "**Volver**", la contraseña no será cambiada, pero tendremos la opción (en el perfil de usuario) para ello.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso2.png)

### Vista del usuario administrador

Una vez hayamos completado el cambio de contraseña del administrador, esta será la vista donde nos encontraremos y donde tendremos que realizar una serie de acciones para el correcto funcionamiento de esta aplicación.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso3.png)

### Menú del administrador

Como podemos ver en la siguiente captura, una vez loggeados con el usuario administrador, podemos realizar varias acciones:

* **Profesores**
* **Ciclos**
* **Grupos**
* **Módulos**
* **Módulos-profesor**
* **Cursos académicos**
* **Configuración**

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso5.png)

Para cerrar la sesión, bastará con pulsar el botón rojo y se nos redirigirá a la pantalla principal de login.

### Configuración

En la pestaña del menú "**Configuración**", podremos personalizar la aplicación con el nombre del centro donde se vaya a usar. En nuestro caso, nuestro centro se llama "I.E.S Grán Capitán", añadimos el nombre, clicamos en "**Aplicar**" y listo, veremos una vista como la siguiente.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso4.png)

### Gestión de cursos académicos

En la pestaña "Gestión de cursos académicos", debemos añadir el curso actual para el cual se hará el reparto de proyectos integrados (**PI**) y formación en centros de trabajo (**FCT**).

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso6.png)

Como podemos ver en la siguiente imagen, hemos añadido el curso escolar 2018/2019, con el formato que nos pide la el formulario de inserción de datos yy/yy. Añadimos el año, 18/19 en nuestro caso, y pulsamos en "**Aceptar**". En caso de añadir otro formato que no sea el anteriormente nombrado, la aplicación mostrará un error avisándonos.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso7.png)

Una vez insertado el curso académico, la aplicación nos redirigirá a la siguiente vista, donde tendremos las opciones de **modificar / borrar** en caso de confusión.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso8.png)

### Profesores

En la pestaña del menú del administrador, "**Profesores**", podremos realizar varias opciones:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso9.png)

Una vez situados en la siguiente vista, si pulsamos en el botón "**Crear profesor**", accederemos al formulario de inserción de profesores: 

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso10.png)

Para crear un nuevo profesor, tendremos que rellenar el siguiente formulario, donde se nos pedirá:

* **Usuario**: Usuario con el que el propio usuario hara el login.
* **Nombre**: Nombre del profesor en cuestión.
* **Apellidos**: Apellidos del profesor.
* **Email**: Email del profesor, el cual será usado para enviarle la contraseña y url para hacer login, además de poder recuperar la contraseña en caso de necesitarlo.
* **Contraseña**: Una contraseña para el usuario. Esta tendrá que ser cambiada en el primer loggeo del usuario profesor.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso11.png)

Si hacemos clic en "**Aceptar**", seremos redirigidos hacia la siguiente vista donde ya se nos mostrarán los datos de los profesores, pudiendo realizar opciones como las de "**Borrar profesor**", "**Modificar profesor**" y "**Enviar contraseña al profesor**".

Además, es en este panel precisamente donde el administrador debe asignar si el profesor entra en el reparto o no, siendo tan fácil como poner el botón "**Para repartir**" de cada profesor en "**Si**"o "**No**".

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso12.png)

### Ciclos

Para crear un nuevo ciclo, debemos hacer clic en el botón "**Crear ciclo**", lo cual nos llevará a la vista del formulario para este fin.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso13.png)

La siguiente imagen muestra la vista de "**Ciclos**", para crear un nuevo ciclo, hacemos clic en "**Crear ciclo**":

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso14.png)

Una vez en la vista del formulario, se nos pedirán varios requisitos:

* **Nombre**: Nombre completo del ciclo formativo.
* **Iniciales**: Iniciales por las cuales reconocemos al ciclo. Por ejemplo: "DAW" o "ASIR"
* **1º Horas titulares / semana**: Horas del primer curso titulares, es decir, las horas totales del curso a la semana sin incluir las horas de desdoble.
* **1º Horas desdoble / semana**: Horas asignadas a los desdobles de profesores de primer curso, es decir, son el total de horas que se destinan a las asignaturas donde hay más de un profesor.
* **1º Horas titulares / semana**: Horas totales titulares para el curso de segundo.
* **1º Horas desdoble / semana**: Horas totales de desdoble para el curso de segundo.
 
![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso15.png)

Una vez completado el formulario para la creación de ciclos, y pulsado en "**Aceptar**", se nos redirigirá a la siguiente vista donde se nos mostrará el ciclo creado:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso16.png)

Donde podremos ver toda la información anterior y en caso de error, poder **modificar / borrar** el ciclo formativo.

### Grupos

Estos son los grupos de un ciclo formativo, los cuales pueden ser A, B, C...

En la pestaña "**Grupos**" del menú del administrador, podremos realizar varias acciones:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso17.png)

Una vez nos encontremos en la siguiente vista, para crear un nuevo grupo pulsando en el botón "**Crear grupos**":

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso18.png)

Una vez en el formulario de inserción de grupos, será tan sencillo como escoger entre el/los ciclos previamente ya creados y escoger el grupo. Una vez rellenado el formulario, pulsamos en "**Aceptar**" para crearlo.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso19.png)

Una vez creado el grupo, se nos redirigirá a la siguiente vista donde podremos ver el grupo creado asignado al ciclo escogido:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso20.png)

### Módulos

En la pestaña "**Módulos**" del menú del administrador, tendremos la opción de crear los módulos pertenecientes a cada ciclo formativo:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso21.png)

Una vez en la vista de "**Módulos**", se nos mostrará la siguiente vista:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso22.png)

Para crear un nuevo módulo, será tan fácil como "**Crear módulo**", donde accederemos al siguiente formulario para la inserción de módulos donde se nos pedirá los siguientes datos:

* **Nombre**: Nombre completo del módulo, por ejemplo: "Programación".
* **Iniciales**: Iniciales del módulo, por ejemplo: PGN.
* **Horas**: Horas titulares (sin contar desdoble) semanales del módulo.
* **Horas desdoble**: Horas de desdoble (sin contar titulares) semanales del módulo.
* **Curso**: Curso al que pertenecen, por ejemplo: 1DAW.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso23.png)

Una vez añadamos los datos, y pulsemos en "**Aceptar**", seremos llevados a la siguiente vista:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso24.png)

### Módulos-profesor

Si pulsamos en la pestaña "**Módulos-profesor**" del menú del administrador:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso25.png)

En esta vista, se van a definir las relaciones que tiene un profesor, con su módulo y en qué año, pues es posible que los módulos sean impartidos por profesores diferentes cada curso escolar.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso26.png)

Una vez en la siguiente vista, si pulsamos en "**Crear asignación**", accederemos a la siguiente vista donde se nos pedirá la siguiente información:

* **Módulo**: Módulo que se desea relacionar.
* **Profesor**: Profesor que impartirá ese módulo.
* **Grupo**: Grupo al que se asigna ese módulo.
* **Desdoble**: Si lo dejamos vacío, significará que ese profesor no es de desdoble, si lo pulsamos, significara que ese profesor es de desdoble.
* **Curso**: Curso escolar para el que se asignará el módulo al profesor escogidos.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso27.png)

Una vez pulsemos en "**Aceptar**", veremos una vista como la siguiente con la información sobre la asignación insertada, donde podremos ver con un marcador de colores si las horas titulares y de desdoble están completas, faltan o hay de más.

En la siguiente imagen se nos muestra en color rojo, una falta de horas tanto titulares, como de desdoble.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso28.png)

En la siguiente imagen, podemos ver, en color verde, que el numero de asignaciones es el óptimo, ni de más, ni de menos.

Si por el contrario, la asignación de horas estuviera por encima del numero máximo de horas totales o de desdoble, esta información se nos mostraría con el mismo marcador en color azul.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso29.png)

## Profesor

Una vez loggeados con el usuario profesor, y haber hecho el mismo proceso de cambiar la contraseña que hicimos con el usuario administrador, podremos acceder a la pantalla principal de la aplicación para el rol de profesor.

### Reparto

Si hacemos clic en la pestaña "**Reparto**" del menú del profesor, podremos acceder a la siguiente vista, donde en un principio estará vacía, pues aun no se ha escogido convocatoria.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso30.png)

### Configuración

La primera acción que se debe realizar como profesor, es asignar a la vista, una convocatoria (Septiembre o Marzo), por lo tanto, si hacemos clic en la pestaña "**Configuración**", donde por defecto no se encuentra asignada ninguna convocatoria, y tenemos un peso de reparto de PI y FCT por igual, ambos campos con el valor "**1**".

En la siguiente vista, se muestra como se escoge la convocatoria 18/19 - Septiembre:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso31.png)

Y podremos asignar un valor para el peso de los PI o las FCT. Por defecto los valores se encuentran por igual en "1".

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso32.png)

### Alumnos

Si accedemos a la pestaña "**Alumnos**" en el menú del profesor, tendremos varias opciones:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso33.png)

Una vez estemos en la vista para la "**Gestión de alumnos**", tendremos las opciones de "**Crear alumnos**" o bien "**Importar alumnos**". Vamos a ver esto mas detalladamente:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso34.png)

Primeramente, en la pestaña "**Alumnos**", nos encontraremos con el listado de todos los alumnos, y un botón, "**Crear alumnos**", el cual nos llevará al formulario para la inserción de alumnos, y se nos pedirán los siguientes datos:

* **Nombre**: Nombre del alumno
* **Apellidos**: Apellidos del alumno
* **Grupo**: Grupo en el que se encuentra el alumno.
* **Convocatoria**: Convocatoria a la que se va a asignar ese alumno.
* **PI Exento**: Si lo dejamos vacío, significará que NO está exento de proyecto integrado, sino, significará lo contrario.
* **FCT Exento**: Si lo dejamos vacío, significará que NO está exento de FCT, sino, significará lo contrario.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso35.png)

Por otro lado, si disponemos de todos los alumnos, podremos importarlos desde un fichero de Excel en formato **.xlsx**. Para ello se dispone de una hoja de Excel de ejemplo en el enlace proporcionado en la vista "**Importar**" de la pestaña "**Importar alumnos**".

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso36.png)

Si hacemos clic en el boton azul llamado "**Importar**", accederemos a la siguiente vista, donde tendremos que escoger el grupo, y añadir nuestro documento Excel siguiendo estrictamente las directrices marcadas por el documento de ejemplo que se proporciona el el enlace a "documentación" de esta misma vista.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso37.png)

Una vez importados desde el Excel, tendremos una vista parecida a la siguiente, donde tendremos varias opciones:

* **Guardar como alumno**: Si seleccionamos los alumnos previamente importados, y seleccionamos la opción "Guardar como alumno", todos los alumnos que hayan sido seleccionados serán guardados finalmente en la aplicación como alumno.
Estos alumnos tendrán todos la convocatoria actual, y no habrá ningún exento de PI ni tampoco FCT. Habrá que modificarlos desde la pestaña "Alumnos".

* **Borrar**: Por otro lado, si los alumnos ya están en el sistema, o simplemente no deseamos añadirlo, podremos borrar los alumnos seleccionados.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso38.png)

Finalmente, tras haber guardado, borrado o importado los alumnos, llegaremos a la vista de la pestaña "**Alumnos**", la cual nos debería haber quedado parecida a la siguiente imagen:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso39.png)

### FCT

Si hacemos clic en la pestaña "**FCT**" del menú del profesor, tendremos varias opciones:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso40.png)

Una vez lleguemos a la siguiente vista, podremos **crear / importar** las empresas que deseemos y asignar dichas empresas a un alumno y a su correspondiente tutor de FCT.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso41.png)

Para crear una empresa, basta con clicar en el botón "**Nueva empresa**" que aparece en esta vista, lo cual nos llevará al formulario para insertar empresas. En este se nos pedirán los siguientes datos:

* **Nombre**: Nombre completo de la empresa
* **CIF**: CIF de empresa. El formato tiene que ser obligatoriamente el de CIF, NIF o NIE. Por ejemplo: 12345678Z
* **Teléfono**: El teléfono de contacto con la empresa. El formato debe ser el de 9 dígitos. Por ejemplo: 654321789
* **Email**: Email de contacto con la empresa. El formato debe ser el correspondiente a un email. Por ejemplo: nombre@dominio.com

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso42.png)

Por otro lado, si no queremos crear las empresas una a una, tenemos la opción de importarlas desde un fichero .xlsx. 
Para ello, desde la pestaña "**Solicitudes de empresas**", seguiremos un proceso parecido al de importar alumnos.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso43.png)

Para ello, clicamos en "**Importar**", lo cual nos llevará a la siguiente vista:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso44.png)

Es imprescindible seguir el formato del documento de ejemplo proporcionado en el enlace "**documentación**" de esta vista.
Una vez hayamos importado correctamente todas nuestras empresas, tendremos las opciones de "**Guardar como empresa**" o "**Borrar**". Para ello, seleccionamos las solicitudes y pulsamos en la accion a realizar.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso45.png)

Finalmente, seremos llevados a la siguiente vista donde ya podremos ver la información final de las empresas importadas / creadas.

Ahora, tenemos las opciones de modificar los datos de éstas, por si alguno no fuera correcto, o borrarlas en caso de no quererlas. También tenemos un botón de "**Más información**", donde podremos ver la información detallada de las empresas.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso46.png)

Una vez creadas / importadas las empresas, hay que relacionar a cada alumno con la empresa donde realizará las FCT y asignarle un tutor de FCT.
Para ello nos diriginos hacia la pestaña "**Asignaciones**", donde nos encontraremos las asignaciones ya creadas, y podremos crear nuevas asignaciones. Para crear una nueva asignación, basta con pulsar el botón azul llamado "**Nueva asignación**".

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso47.png)

Una vez en el formulario de "**Nueva asignación**", tendremos que asignar los siguientes datos:

* **Tutor**: Tutor de las FCT del alumno en cuestión.
* **Empresa**: Empresa donde realizará las FCT dicho alumno.
* **Alumno**: Alumno que realizará las FCT.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso48.png)

Una vez creada la asignación, seremos redirigidos a la siguiente pantalla donde podremos ver los datos detallados y donde podremos **borrar / modificar** dicha asignación.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso49.png)

### PI

Aquí es donde añadiremos los proyectos que realizarán los alumnos, y crearemos las relaciones de proyecto-alumno-tutor que usaremos para el reparto.

Si pulsamos la pestaña "**PI**" del menú del profesor, tendremos varias opciones:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso50.png)

Primeramente, hemos de crear un proyecto, para ello, pulsamos en "**Nuevo proyecto**":

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso51.png)

Una vez en el formulario para crear un nuevo proyecto, se nos pedirán varios datos a cerca del proyecto.

* **Nombre**: Nombre del proyecto.
* **Descripción**: Breve descripción del proyecto, algo que ayude a entender en qué consiste.
* **Numero de alumnos**: Número de alumnos que se necesitarán para realizar dicho proyecto.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso52.png)

Una vez rellenemos los datos y pulsemos en "**Aceptar**", deberíamos tener una vista parecida a la siguiente:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso53.png)

Ahora es hora de crear las asignaciones de proyecto-alumno-tutor. Para allo, hacemos clic en la pestaña "**Asignaciones**" y dentro de esta en "**Nueva asignación**":

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso54.png)

Una vez en el formulario de "**Nueva asignación**", se nos pedirá que relacionemos los siguientes datos:

* **Tutor**: Tutor, el cual supervisa el proyecto del alumno.
* **Proyecto**: Proyecto que debe realizar el alumno.
* **Alumno**: Alumno que va a realizar el proyecto.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso55.png)

Una vez creada esta relación, deberíamos tener una vista parecida a la siguiente, donde podremos ver la información detallada, y ademas **modificar / borrar** dichas relaciones.

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso56.png)

Cuando tengamos realizado estos pasos e introducido toda la información podremos ver, en la pantalla de Reparto, el calculo de equilibrio entre los profesores. Aquí se muestra un ejemplo:

![alt](https://github.com/iesgrancapitan-proyectos/201819daw-diciembre-reparto-2-0-reparto2-0/blob/master/documentacion/Gu%C3%ADa%20inicio/paso57.png)

Lo ideal seria que mientras se asignan los PI y FCT vayamos mirando como esta quedando el reparto, para poder saber a quién le hace falta más asignaciones.
Una vez finalizado, lo óptimo sería que todos los profesores estén en verde o lo menos en rojo posible.