## Buscar tareas

| Campo| Información|
| -----| ---- |
| Autor | Andrés Correcha - 13/09/2024 |
| Nombre | < < Buscar tareas > > |
| Descripción | < < Permite realizar la búsqueda de las tareas de un proyecto mediante su nombre o responsable asignado > > |
| Datos salida| < < Se ha encontrado la tarea buscada > >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ15 > >|
| Precondiciones  | < < Que el usuario esté autenticado en la aplicación y haga parte del proyecto del cual desea buscar y encontrar sus tareas > > |
| Postcondiciones | < < N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. El usuario ingresa en el menú de operaciones, ubica el proyecto a trabajar y elige la opción de búsqueda > > |  |
| | < < 2. Le pide al usuario que elija si desea buscar a un usuario o una tarea en particular> >  |
| < < 3. El usuario elige que quiere buscar una tarea, procede a digitar en el campo indicado bien sea su nombre o su responsable asignado y presiona en "Buscar". > > | |


## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 3. La búsqueda no arroja ningún resultado > > |< < 3. El usuario debe validar sus criterios de búsqueda y volver a intentarlo > > |
