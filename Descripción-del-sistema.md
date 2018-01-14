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