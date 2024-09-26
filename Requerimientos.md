##  _**Requerimientos del Proyecto gestor de metodologías y tareas**_

| Código      |    Descripción                  | Rol           | Usuario Funcional|
| ---------------- | -------------------------------------------------- | ------------- |------------------|       
| RQ01    | Crear una cuenta de usuario para cada persona que use el sistema, de forma que pueda disponer de las distintas funcionalidades de la aplicación. La cuenta va asociada con un nombre de usuario y una contraseña| Usuario | Profesor |
| RQ02    | Autenticar a los usuarios del sistema mediante el uso de cuentas de usuario (con nombre de usuario y contraseña) (la aplicación podrá mantener la sesión iniciada si el usuario así lo desea)| Usuario | Profesor |
| RQ03    | Restablecer la contraseña de acceso si el usuario lo requiere (recomendar si después de 3 intentos ingresa con contraseña incorrecta) (añadir la opción de cambiar contraseña en la sección "perfil") | Usuario | Profesor
| RQ04    | Crear nuevos proyectos a través del menú de operaciones, el usuario deberá añadir una descripción del proyecto, un tiempo de vencimiento y podrá voluntariamente añadir tareas, como también compartir el enlace del proyecto para un administrador o un editor | Usuario | Profesor |
| RQ05    | Compartir el proyecto a otros usuarios para que estos puedan colaborar. Esta acción sólo la puede realizar el creador del proyecto a través de una opción llamada "Compartir proyecto". | Usuario | Profesor |
| RQ06    | Los usuarios autenticados podrán unirse a proyectos existentes a través de un link generado por el creador del proyecto, la opción deberá estar en el menú de operaciones | Usuario | Profesor
| RQ07   | Listar los proyectos creados en el sistema de tal forma que se puedan ver cuántos proyectos hay en total (en curso y finalizados), deberá estar en el menú de operaciones| Usuario | Profesor|                 
| RQ08    | Modificar los proyectos creados en el sistema, en los que se podrá modificar la descripción, el tiempo de vencimiento, eliminar o agregar usuarios (administradores), marcar tareas como cerradas, cambiar descripción y plazo de vencimiento de tareas. También se podrán establecer preferencias de notificaciones (personalmente)| Usuario | Profesor | 
| RQ09    | Crear las tareas necesarias para el correcto desarrollo del proyecto, y en algunos casos se deberá modificar el proyecto para crear más tareas en caso de ser necesario | Usuario | Profesor |
| RQ10    | Listar las tareas del proyecto, deberá mostrarse en cada proyecto, deberá incluir la descripción de la tarea, los usuarios asignados y el tiempo de vencimiento  | Usuario | Profesor |
| RQ11    | Modificar las tareas del proyecto en término de plazos y usuarios responsables, casos en los cuales se debe contemplar el cronograma del proyecto y las repercusiones que pueda traer sobre el mismo | Usuario | Profesor |
| RQ12    | Eliminar tareas del proyecto, siempre y cuando éstas no hagan parte de la ruta crítica del proyecto.| Usuario | Profesor |
| RQ13    | Listar las tareas que estén pendientes y con base en el listado se debe alertar a las personas encargadas de las tareas | Usuario | Profesor |
| RQ14    | Buscar las tareas del proyecto a partir de su título o responsable asignado. De igual manera, al buscar a una persona debe mostrar las tareas que tenga asignadas.  | Usuario | Profesor |

