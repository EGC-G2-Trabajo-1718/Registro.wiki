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