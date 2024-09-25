## Filtrar tareas pendientes

| Campo| Información|
| -----| ---- |
| Autor | Andrés Correcha - 13/09/2024 |
| Nombre | < < Filtrar tareas pendientes > > |
| Descripción | < < El usuario podrá generar un listado con aquellas tareas que estén pendientes de acuerdo con la proximidad en su plazo máximo de ejecución. > > |
| Datos salida| < < Listado de tareas pendientes > >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ13 > >|
| Precondiciones  | < < Que el usuario esté autenticado en el sistema y que existan tareas pendientes por realizar > > |
| Postcondiciones | < < Listado o N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. El usuario ingresa al menú de operaciones, elige el proyecto a trabajar y selecciona la opción "Filtrar tareas pendientes"> > |  |
| | < < 2. Le pide al usuario que seleccione el rango de fechas en el cual desea que se realice la búsqueda> >  |
| < < 3. El usuario ingresa el rango de fechas a través de un calendario y presiona en "Filtrar" > > |


## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 3. El usuario seleccionó un rango de fechas que no arrojó ninguna tarea pendiente por realizar > > |< < 3. El usuario debe seleccionar otro rango de fechas o incluso ampliar el mismo para aumentar los resultados > > |
