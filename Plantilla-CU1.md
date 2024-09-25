## Crear cuenta de usuario

| Campo| Información|
| -----| ---- |
| Desarrollador | Andrés Correcha - 12/09/2024 / Juan Cangrejo - 24/09/2024|
| Nombre | < < Crear cuenta de usuario > > |
| Descripción | < < Los usuarios crean su propia cuenta de usuario mediante el diligenciamiento de un formulario en el que deberán digitar un nombre de usuario y una contraseña > > |
| Datos salida| < < Cuenta creada / Cuenta no creada > >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ01 > >|
| Precondiciones  | < < N/A > > |
| Postcondiciones | < < Creación de la cuenta de usuario y posterior acceso > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. Ingresar a la aplicación y presionar el botón "Crear cuenta de usuario"> > |  |
| | < < 2. Solicitar el diligenciamiento del formulario de registro> >  |
| < < 3. Diligenciar el formulario con todos los datos solicitados (nombre de usuario y contraseña) y presionar el botón "Crear cuenta" > >  |
| | < < 4. Validar la información digitada por el usuario en los campos y si todo está bien realizar el registro de la cuenta> >  |

## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 3. El nombre de usuario ya está en uso > > |< < 3. Cambiar el nombre de usuario y volverlo a intentar. > > |
