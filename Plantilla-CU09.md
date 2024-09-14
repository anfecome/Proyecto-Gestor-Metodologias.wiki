## Asignar tiempos

| Campo| Información|
| -----| ---- |
| Autor | Andrés Correcha - 13/09/2024 |
| Nombre | < < Asignar tiempos > > |
| Descripción | < < El administrador del proyecto tendrá la opción de establecer el cronograma del proyecto y de cada una de las tareas que lo conformen > > |
| Datos salida| < < Se ha establecido el cronograma del proyecto/tarea > >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ09 > >|
| Precondiciones  | < < Que el usuario esté autenticado como administrador en la aplicación y que tanto el proyecto como las tareas existan con anterioridad> > |
| Postcondiciones | < < N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. El usuario ingresa al menú de operaciones y en la lista de proyectos elige el proyecto a trabajar > > |  |
| | < < 2. Ofrece al usuario la opción de establecer el cronograma del proyecto o de sus tareas> >  |
| < < 3. El usuario elige la opción que requiera, procede a establecer su respectivo cronograma y presiona en "Asignar tiempo" cuando finalice. > > | |


## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 3. El usuario le asigna a alguna tarea una fecha posterior al plazo del proyecto > > |< < 3. El usuario debe asegurarse que todas las tareas concluyan antes que ocurra la finalización del proyecto > > |
