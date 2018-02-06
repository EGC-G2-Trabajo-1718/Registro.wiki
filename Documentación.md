# Resumen
El subsistema de Registro debe encargarse del registro de asistentes al International Systems and Software Product Line Conference (SPLC) 2018.
Todas las personas interesadas en acudir al evento deben introducir sus datos en el formulario de registro para tener constancia de cuántas personas acudirán y del pago de cada una de ellas.
Nos hemos encargado de realizar un formulario con distintos campos que se comentarán en el apartado Descripción del sistema, y otro pequeño formulario de pago.
De las posibles soluciones al problema planteado, esta era la más factible y menos difícil de realizar, ya que todos los componentes del grupo tenemos conocimientos de creación de formularios.

# Introducción y contexto
Por lo mencionado en el apartado Resumen, y debido a la infraestructura ya montada y gestionada ahora por el Subsistema de Integración, hemos tenido que realizar el Registro usando Wordpress, por lo que hemos trabajado sobre todo con PHP.

# Descripción del sistema
Para el registro de personas, se optó por hacer un formulario usando HTML5 y CSS.
Dicho formulario recibirá los siguientes parámetros sobre una persona:
- Nombre
- Apellidos
- Email
- Teléfono (Opcional)
- País

Se realizan comprobaciones en cliente usando las comprobaciones de HTML5 y también con javascript. Tras comprobar todos los campos, se envían los datos y se realizan comprobaciones en servidos con PHP. Si todo es correcto, el formulario redirecciona a un segundo formulario de pago, en el que aparece en primer lugar un campo de Código promocional.
Este campo puede ser rellenado con un código de descuento para ponentes y alumnos. Dicho código sigue un patrón. Se comprueba en cliente si el código es correcto o no.
- Si no es correcto o no hay código, el usuario debe rellenar los campos de tarjeta de crédito, siendo estos el número de tarjeta, el cvv y la fecha de expiración.
- Si es correcto, se aplica un descuento del 100% y desaparecen los campos de la tarjeta de crédito.

Una vez el usuario rellena este segundo formulario, se comprueban los datos con HTML5 y javascript, y si todo es correcto, se envían y se realizan comprobaciones PHP en el servidor. Si todo es correcto, se insertan los datos en la base de datos.

# Planificación del proyecto
El reparto de tareas y planificación del proyecto ha sido llevado a cabo por el coordinador del grupo. Además, en el caso de que llegara una incidencia externa de otro subsistema, el gestor de tareas la valoraría y asignaría a un miembro, pero consultándolo antes con el coordinador. Las tareas/issues han sido repartidas lo más equitatívamente posible, y siendo asignadas a los miembros que mejor podrían resolver dicha tarea. Las tareas que se han ido creando han sido sobre todo de código, pero también ha habido tareas de documentación y de búsqueda e investigación. Para más detalles, mirar el diario de grupo.

# Entorno de desarrollo
Para el desarrollo del proyecto se ha utilizado Aptana como entorno de desarrollo, y XAMPP como servidor en local. También se ha usado git mediante consola (git bash) y por otro lado, una máquina virtual creada por el equipo de integración, la cual contiene Wordpress.

# Gestión del cambio, incidencias y depuración
## Gestión de incidencias
En primer lugar, hay dos formas de crear una incidencia:
- El coordinador del subsistema crea tareas para los miembros del equipo
- Cualquier miembro del equipo o de otro subsistema encuentra un error, o alguna mejora, bug...

Se creó un grupo de Telegram en el que fue añadido el Bot de Github. Dicho bot notifica cuando se crea una incidencia/issue y cuando alguien comenta en ella.

Una vez creada la incidencia, llega un mensaje al grupo de Telegram, y el Gestor de incidencias lee la incidencia, y seguidamente se dirige a Github y comenta en la incidencia la prioridad, la/s persona/s asignada/s para ella, el estado de la misma, y añade etiquetas/labels.

El Gestor de incidencias también es responsable de tener un seguimiento sobre las tareas y, si procede, modificar el formato de las mismas, entendiendo como formato las etiquetas, el estado, etc.

Por otro lado, cualquier miembro del equipo puede y debe cerrar una incidencia cuando esté resuelta. La forma de cerrar una incidencia es escribir "Closes #num", (donde num es el número de la incidencia) en el commit que resuelve esa incidencia. Otra forma es cerrarla en Github, en la misma issue pulsando el botón Close.

Un ejemplo puede verse en el siguiente [enlace](https://github.com/EGC-G2-Trabajo-1718/Registro/issues/19)
Esta issue fue creada al encontrar unos pequeños errores y fue cerrada con un commit de corección de dichos errores.

Por otro lado, en nuestro caso, no hemos recibido ninguna incidencia exterior. Aún así, el procedimiento sería el mismo. Llegaría un mensaje al grupo de Telegram, el gestor de incidencias valoraría la incidencia y la asignaría, y se resolvería y cerraría con un commit.
Además, no hemos realizado incidencias a otros subsistemas.

## Depuración
Mediante el framework PHPUnit, y travis, cada vez que se realiza un commit en una rama, travis genera un build y corre las pruebas definidas en una carpeta llamada "test".

# Gestión del código fuente
## Cómo y cuándo hacer commit
Para hacer un commit, se seguirá el formato propuesto por el equipo de integración. Dicho formato esta explicado [aquí](https://1984.lsi.us.es/wiki-egc/index.php/Equipo_de_integraci%C3%B3n_general_-_17_18_-_G2#Formato_general_de_commits).

Por otro lado, un commit se realizará cuando una incidencia se cierre, es decir, cuando se ha desarrollado código o documentación
que satisfaga a dicha incidencia.

## Gestión de ramas
En el repositorio existen distinas ramas:
- La rama Master. Es la rama más estable y en la que solo puede y habrá código funcional. Cuando todo el trabajo esté desarrollado, Master lo contendrá.
- La rama Development, en la que se irá añadiendo el código funcional de las distintas ramas.
- Cinco ramas más, una por cada miembro del grupo. Cuando un miembro termina una issue, hace commit en su rama.

Cuando una funcionalidad o tarea ha sido resuelta, y una
rama de un miembro es estable (esto es, cuando se haya hecho commit), el Gestor de código (el coordinador
del equipo) hará merge de la rama Development con la rama estable, y si es necesario, solicitará a los otros miembros que hagan merge de sus ramas con la rama Development.

## Integración con Telegram
Se creó un grupo de Telegram en el que fue añadido el Bot de Github. Dicho bot notifica cuando se ha hecho un push a una rama, por lo que cada vez que alguien hace push a su rama, o a cualquier otra rama, el gestor de código es notificado y puede hacer los merge antes mencionados.

# Gestión de la construcción e integración continua
## Integración continua
Para la integración continua se usa Travis CI, que está configurado en el fichero .travis.yml

# Gestión de liberaciones, despliegue y entregas
# Mapa de herramientas
Como se ha mencionado en otras secciones, las herramientas usadas son las siguientes:
- Aptana
- XAMPP
- Telegram
- Oracle VirtualBox
- Docker
- Wordpress

En la siguiente [imagen](https://drive.google.com/file/d/1nzwDay5VV084wnQwVCxztv5lmAG0umXk/view) se puede ver la interacción entre todas las herramientas.

- Github y Telegram están conectados mediante el bot de github, que notifica issues y commits.
- Aptana está conectado con el repositorio de Github. Con XAMPP probamos el código en local.
- Con la máquina virtual probamos que funcione el plugin en Wordpress. Wordpress está instalado en un contenedor de Docker

# Ejercicio de propuesta de cambio
Una propuesta de cambio sería la siguiente: Se desea añadir un nuevo campo al formulario de registro, el campo Edad, para tener un estudio estadístico de las edades de las personas asistentes al congreso. Dicho campo debe contener entre 1 y 3 dígitos y debe ser obligatorio. Para realizar dicho cambio, el coordinador creará una tarea/issue y el gestor de incidencias recibirá un mensaje notificándole dicha issue. Tras ello, la valorará y asignará a uno de los miembros. Dicho miembro realizará la issue implementando código en Aptana y probándolo en el navegador usando XAMPP. Una vez terminada, cerrará la issue con un commit y el coordinador recibirá un mensaje y asignará nuevas tareas derivadas de ésta a otros miembros. Cuando todo el código esté acabado, el coordinador hará merge de Development con las otras ramas en las que se desarrolló código funcional. Después se usará la máquina virtual para subir el código a Wordpress mediante el plugin creado.

# Conclusiones y trabajo futuro
## Conclusiones
Lo que más nos ha llevado tiempo y esfuerzo es la creación del plugin de Wordpress, ya que ninguno de los miembros habíamos trabajado antes con Wordpress. Debido a esto, tuvimos que reducir el número de ideas y funcionalidades que teníamos pensadas para implementar, ya que el objetivo nuestro pasó a ser que funcione el código en Wordpress. Aún así, el equipo de Integración tendría que modificar cosas en Wordpress para que funcione la base de datos con nuestro código (todo el código está implementado, solo faltaría conectarlo con la base de datos de Wordpress)
Por lo demás, nos hemos sentido cómodos desarrollando todo con HTML, PHP, Javascript y CSS y nos ha ayudado a recordar el uso de dichos lenguajes.

## Trabajo futuro
Hay varias cosas que se pueden implementar en un futuro. Las detallamos a continuación:
- La creación de cuentas de usuario para que una persona pueda cancelar su asistencia y se le reembolse el importe que pagó.
- Añadir más campos al formulario para, entre otras cosas, satisfacer lo anterior mencionado. Estos campos serían la contraseña por ejemplo
- Intentar implementar paypal o mejorar la simulación de pago con tarjeta
- Añadir funcionalidad para que un usuario al registrarse reciba un email indicándoselo
- Implementar un creador de Códigos promocionales
- Si se decide crear cuentas de usuario, encriptar las contraseñas de dichas cuentas