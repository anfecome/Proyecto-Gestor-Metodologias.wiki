## Compartir proyecto

| Campo| Información|
| -----| ---- |
| Autor | Andrés Correcha - 29/09/2024 |
| Nombre | < < Compartir proyecto > > |
| Descripción | < < El creador del proyecto podrá invitar a otros usuarios a colaborar en el proyecto haciendo uso de la opción "Compartir proyecto" > > |
| Datos salida| < < Invitación enviada. > >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ05 > >|
| Precondiciones  | < < Que el usuario creador del proyecto esté autenticado en la aplicación> > |
| Postcondiciones | < < N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. El usuario ingresa al proyecto que quiera compartir a través del menú de operaciones. |
| |< < 2. Le muestra al usuario las acciones que puede realizar con el proyecto (editar, eliminar, compartir, etc)> > | |
| < 3. El usuario creador elige la opción "Compartir proyecto"> > | 
| | < 4. Le muestra al usuario un campo en el que debe digitar el nombre de los usuarios a los cuales se va a compartir el proyecto > > | |
| < < 5. El creador escribe los nombres de los usuarios y finalmente presiona el botón "Enviar invitaciones". |

## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 5. El usuario escribe nombres que no pueden ser encontrados en el sistema > > |< < 3. El usuario debe validar los nombres de las personas o en su defecto utilizar otro criterio como el nombre de usuario asociado a la cuenta > > |
