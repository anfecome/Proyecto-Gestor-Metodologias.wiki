## Eliminar tareas

| Campo| Información|
| -----| ---- |
| Autor | Andrés Correcha - 13/09/2024 |
| Nombre | < < Eliminar tareas > > |
| Descripción | < < El usuario administrador tendrá la posibilidad de eliminar algunas tareas del proyecto a su consideración mientras no afecten la ejecución del proyecto> > |
| Datos salida| < < Se ha eliminado la tarea correctamente> >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ12 > >|
| Precondiciones  | < < Que el usuario esté autenticado como administrador en la aplicación y que la tarea a eliminar exista en el proyecto > > |
| Postcondiciones | < < N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. El usuario ingresa al menú de operaciones, busca el proyecto a trabajar y elige la tarea que quiera eliminar > > |  |
| | < < 2. Le mostrará al usuario las acciones que puede realizar con esa tarea, entre las cuales está "Eliminar" y "Modificar"> >  |
| < < 3. El usuario elige la opción "Eliminar" para continuar el proceso. > > | |
| | < < 4. Le solicita al usuario que diligencie un formulario para poder eliminar la tarea. > > | 
| < < 5. El usuario digita la información solicitada en el formulario y presiona "Eliminar tarea". > > | |

## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 5. El usuario en lugar de presionar el botón de "Eliminar tarea", presiona el de "Deshacer" > > |< < 5. El usuario debe volver a diligenciar el formulario y presionar el botón "Eliminar tarea" > > |
