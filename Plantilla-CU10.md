## Asignar responsables

| Campo| Información|
| -----| ---- |
| Autor | Andrés Correcha - fecha en formato 13/09/2024 |
| Nombre | < < Asignar responsables > > |
| Descripción | < < El usuario administrador del proyecto podrá asignar a los usuarios responsables de cada tarea del proyecto> > |
| Datos salida| < < Se ha asignado a: " " como responsable de la tarea: " ". > >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ10 > >|
| Precondiciones  | < < Que el usuario esté autenticado como administrador y que la tarea exista con anterioridad > > |
| Postcondiciones | < < N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. El usuario ingresa al menú de operaciones, busca el proyecto a trabajar, y elige una tarea > > |  |
| | < < 2. Le ofrece al usuario las acciones disponibles con la tarea elegida, entre las que se encuentra "Asignar responsables" y "Cambiar plazo" entre otras> >  |
| < < 3. El usuario elige la opción "Asignar responsables", elige de la lista de usuarios disponibles el que se encargará de esa tarea y debe presionar en "Asignar como responsable" > > | |

## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 3. El usuario intenta asignar como responsable a un usuario que no hace parte del proyecto > > |< < 3. El usuario administrador debe invitar a unirse al proyecto al otro usuario antes de poderlo asignar como responsable de una tarea del mismo > > |
