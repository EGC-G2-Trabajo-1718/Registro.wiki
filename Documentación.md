# Resumen
El subsistema de Registro debe encargarse del registro de asistentes al International Systems and Software Product Line Conference (SPLC) 2018.
Todas las personas interesadas en acudir al evento deben introducir sus datos en el formulario de registro para tener constancia de cuántas personas acudirán y del pago de cada una de ellas.
Nos hemos encargado de realizar un formulario con distintos campos que se comentarán en el apartado [Descripción del sistema](https://github.com/EGC-G2-Trabajo-1718/Registro/wiki/Descripci%C3%B3n-del-sistema), y otro pequeño formulario de pago.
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
# Entorno de desarrollo
# Gestión del cambio, incidencias y depuración
# Gestión del código fuente
# Gestión de la construcción e integración continua
# Gestión de liberaciones, despliegue y entregas
# Mapa de herramientas
# Ejercicio de propuesta de cambio
# Conclusiones y trabajo futuro