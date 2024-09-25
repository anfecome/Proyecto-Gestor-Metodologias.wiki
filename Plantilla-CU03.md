## Restablecer contraseña

| Campo| Información|
| -----| ---- |
| Autor | Andrés Correcha - 12/09/2024 / Juan Cangrejo - 24/09/2024|
| Nombre | < < Restablecer contraseña > > |
| Descripción | < < Permite a los usuarios restablecer su contraseña de acceso al sistema. En caso que algún usuario intente autenticarse con una contraseña errónea, la aplicación le sugiere realizar el proceso de recuperación de contraseña > > |
| Datos salida| < < Contraseña actualizada > >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ02 > >|
| Precondiciones  | < < Que el usuario previamente tenga una cuenta en la aplicación > > |
| Postcondiciones | < < N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. Intentar autenticarse en la aplicación una contraseña errónea en tres ocasiones > > |  |
| | < < 2. Mostrar el mensaje "¿Olvidó su contraseña?" para ofrecerle al usuario un formulario de restablecimiento de la contraseña> >  |
| < < 3. Realizar el proceso de restablecimiento de contraseña e intentar ingresar a la aplicación> > |  |
| | < < 4. Validar los datos de acceso y en caso de ser correctos conceder acceso> >  |

## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 3. Que la contraseña digitada no coincida > > |< < 4. Verificar la contraseña y volver a intentar > > |
