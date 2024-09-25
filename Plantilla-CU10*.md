## Modificar tareas

| Campo| Información|
| -----| ---- |
| Autor | Andrés Correcha - 13/09/2024 |
| Nombre | < < Modificar tareas > > |
| Descripción | < < El usuario administrador podrá modificar las tareas del proyecto en aspectos tales como plazos extra y responsables asignados> > |
| Datos salida| < < Se ha modificado la tarea> >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ11 > >|
| Precondiciones  | < < Que el usuario esté autenticado como administrador en la aplicación y que la tarea a modificar exista previamente> > |
| Postcondiciones | < < N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. El usuario ingresa al menú de operaciones, busca el proyecto a trabajar y elige la tarea a modificar> > |  |
| | < < 2. Mostrará un formulario con distintos campos para realizarle modificaciones a la tarea, tales como usuarios responsables y plazos extra> >  |
| < < 3. El usuario realizará los cambios que necesite en el formulario y presionará el botón "Modificar tarea" > > | |

## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 3. El usuario en lugar de guardar las modificaciones realizadas, las descarta > > |< < 3. El usuario debe volver a generar las modificaciones de la tarea y asegurarse de guardar los cambios. > > |
