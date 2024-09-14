## Modificar proyectos

| Campo| Información|
| -----| ---- |
| Autor | Andrés Correcha - 13/09/2024 |
| Nombre | < < Modificar proyectos > > |
| Descripción | < < Se le permitirá al usuario administrador modificar el proyecto, de manera que pueda realizar acciones como editar la descripción, cambiar el plazo del proyecto, añadir o remover usuarios colaboradores y marcar tareas como realizadas, entre otras> > |
| Datos salida| < < El proyecto ha sido actualizado correctamente > >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ06 > >|
| Precondiciones  | < < Que el usuario esté autenticado como administrador en la aplicación y además que el proyecto a modificar exista en el sistema> > |
| Postcondiciones | < < N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. El usuario ingresa al proyecto que desee modificar a través del menú de operaciones> > |  |
| | < < 2. Le muestra al usuario las acciones que puede realizar con el proyecto (editar, eliminar, etc)> >  |
| < < 3. El usuario selecciona la opción "Editar". > > | |
| | < < 4. Le pregunta al usuario mediante un formulario qué desea modificar en el proyecto > |
| < < 5. El usuario modifica la sección que desee y debe presionar el botón "Guardar cambios" > > | |

## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 5. El usuario en lugar de guardar los cambios realizados, los descarta > > |< < 5. El usuario debe volver a editar el proyecto y guardar los cambios generados > > |
