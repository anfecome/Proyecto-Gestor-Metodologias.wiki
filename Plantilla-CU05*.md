## Unirse a proyectos

| Campo| Información|
| -----| ---- |
| Autor | Andrés Correcha - 13/09/2024 |
| Nombre | < < Unirse a proyectos > > |
| Descripción | < < Los usuarios de la aplicación, previamente autenticados, podrán unirse a los proyectos que hayan sido invitados por el administrador del proyecto a través de un enlace > > |
| Datos salida| < < Ahora es parte del proyecto. > >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ04 > >|
| Precondiciones  | < < Que el usuario esté autenticado en la aplicación> > |
| Postcondiciones | < < N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. El usuario ingresa a la sección de Notificaciones, donde podrá ver si tiene invitaciones pendientes por aceptar para integrarse a algún proyecto> > |  |
| | < < 2. Se le muestra al usuario una lista con las invitaciones pendientes, en la cual podrá ver quién lo ha invitado y cuándo> >  |
| < 3. El usuario ingresa a la invitación y para aceptarla debe presionar el botón "Unirme al proyecto"> > | 
| | < 4. Una vez el usuario haya aceptado la solicitud se le redirige al proyecto en cuestión > > | |

## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 3. El usuario en lugar de aceptar la solicitud, la rechaza > > |< < 3. El usuario debe pedir que le sea enviada nuevamente la invitación > > |
