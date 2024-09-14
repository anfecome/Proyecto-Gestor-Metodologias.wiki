## Crear perfiles de usuario

| Campo| Información|
| -----| ---- |
| Autor | Andrés Correcha - 13/09/2024 |
| Nombre | < < Crear perfiles de usuario > > |
| Descripción | < < El usuario administrador tendrá a su disposición la opción para crear perfiles de usuario a los colaboradores involucrados en el proyecto> > |
| Datos salida| < < Se ha creado el perfil exitosamente > >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ14 > >|
| Precondiciones  | < < Que el usuario esté autenticado en el sistema y que el usuario al cual se le creará el perfil aparezca relacionado en el proyecto > > |
| Postcondiciones | < < N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. El usuario ingresará al menú de operaciones, donde debe ubicar el proyecto a trabajar y seleccionar la opción "Colaboradores".> > |  |
| | < < 2. Mostrará la lista de los colaboradores asociados al proyecto> >  |
| < < 3. El usuario elegirá de la lista a cuál de los colaboradores desea crearle un perfil y elegir la opción "Crear perfil de usuario" > > | |
| | < < 4. Le solicitará al usuario administrador que elija las categorías y opciones para crear el perfil. > > |
| < < 5. El usuario elige las categorías y opciones deseadas y presiona el botón "Crear perfil de usuario" > > | |

## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 3. El usuario no encuentra en la lista al colaborador que busca para crearle su perfil > > |< < 3. Debe asegurarse que el colaborador aparezca relacionado en el proyecto o en su defecto volverle a enviar una invitación para unirse al mismo > > |
