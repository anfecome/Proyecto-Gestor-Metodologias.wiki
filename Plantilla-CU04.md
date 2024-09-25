## Crear proyectos

| Campo| Información|
| -----| ---- |
| Desarrollador | Andrés Correcha - 12/09/2024 / Juan Cangrejo - 24/09/2024|
| Nombre | < < Crear proyectos > > |
| Descripción | < < Los usuarios autenticados en la aplicación pueden crear nuevos proyectos mediante el menú de operaciones. Además, el usuario deberá añadir una descripción del proyecto y definir el plazo del mismo, así como también agregar usuarios en rol de colaboradores al proyecto> > |
| Datos salida| < < Proyecto creado > >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ03 > >|
| Precondiciones  | < < Que el usuario esté autenticado en el sistema > > |
| Postcondiciones | < < N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. A través del menú de operaciones de la aplicación ingresar a la opción "Crear proyecto"> > |  |
| | < < 2. Solicitar el diligenciamiento de los campos "Nombre del proyecto", "Descripción" y "Plazo"> >  |
| < < 3. Escribir la información solicitada y una vez hecho esto, pulsar el botón "Guardar proyecto"> >  |
| | < < 4. Mostrar el proyecto creado> >  |

## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 3. Que el proyecto ya exista en el sistema (nombres iguales) > > |< < 3. Cambiar el nombre del proyecto y volverlo a intentar. > > |
