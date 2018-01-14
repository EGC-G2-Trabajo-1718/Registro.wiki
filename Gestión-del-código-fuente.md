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