## Listar tareas

| Campo| Información|
| -----| ---- |
| Autor | Andrés Correcha - fecha en formato 13/09/2024 |
| Nombre | < < Listar tareas > > |
| Descripción | < < Se mostrará un listado con las tareas del proyecto seleccionado, que incluirá la descripción de la tarea, el responsable designado y el plazo para la misma > > |
| Datos salida| < < Listado de tareas> >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ08 > >|
| Precondiciones  | < < Que el usuario esté autenticado en la aplicación y que el proyecto elegido tenga tareas creadas > > |
| Postcondiciones | < < N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. El usuario ingresa al menú de operaciones, elige un proyecto de la lista y selecciona la opción "Listar tareas" sobre éste. > > |  |
| | < < 2. Le muestra al usuario un listado con las tareas del proyecto escogido> >  |


## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 1. El usuario intentó generar un listado de un proyecto que no tenía tareas > > |< < 1. Previamente debe crear tareas en el proyecto para poder listarlas > > |

