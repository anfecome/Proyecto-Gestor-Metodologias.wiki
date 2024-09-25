## Autenticar usuarios

| Campo| Información|
| -----| ---- |
| Desarrollador | Andrés Correcha - 10/09/2024 / Juan Cangrejo - 24/09/2024|
| Nombre | < < Autenticar usuarios en el sistema > > |
| Descripción | < < Los usuarios ingresan a su cuenta de usuario mediante su nombre de usuario y su contraseña > > |
| Datos salida| < < Autenticación exitosa / Autenticación fallida > >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ01 > >|
| Precondiciones  | < < Que la cuenta de usuario a la que se intenta acceder exista en el sistema > > |
| Postcondiciones | < < Acceso a la interfaz de la aplicación > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. Ingresar a la aplicación y presionar el botón "Iniciar sesión"> > |  |
| | < < 2. Solicitar el diligenciamiento de los campos "Nombre de usuario" y "Contraseña"> >  |
| < < 3. Digitar el nombre de usuario y la contraseña asignados y presionar el botón "Ingresar"> >  |
| | < < 4. Validar la información digitada por el usuario y en caso de ser correcta concederle el acceso.> >  |

## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 3. El nombre de usuario y/o la contraseña no coinciden > > |< < #. Verificar los datos y volverlo a intentar. > > |
