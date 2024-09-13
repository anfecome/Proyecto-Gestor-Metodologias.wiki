##  _**Requerimientos del Proyecto gestor de metodologías y tareas**_

| Código      |    Descripción                  | Rol           | Usuario Funcional|
| ---------------- | -------------------------------------------------- | ------------- |------------------|       
| RQ01    | Autenticar a los usuarios del sistema mediante el uso de cuentas de usuario (con nombre de usuario y contraseña) (la aplicación podrá mantener la sesión iniciada si el usuario así lo desea)| Usuario | Profesor |
| RQ02    | Restablecer la contraseña de acceso si el usuario lo requiere (recomendar si después de 3 intentos ingresa con contraseña incorrecta) (añadir la opción de cambiar contraseña en la sección "perfil") | Usuario | Profesor
| RQ03    | Permitir a los usuarios autenticados crear nuevos proyectos a través del menú de operaciones, el usuario deberá añadir una descripción del proyecto, un tiempo de vencimiento y podrá voluntariamente añadir tareas, como también compartir el enlace del proyecto para un administrador o un editor  | Usuario | Profesor |
| RQ04    | Permitir a los usuarios autenticados unirse a proyectos existentes a través de un link generado por el creador del proyecto, la opción deberá estar en el menú de operaciones | Usuario | Profesor
| RQ05   | Realizar un listado de los proyectos creados en el sistema de tal forma que se puedan ver cuántos proyectos hay en total (cerrados y pendientes), deberá estar en el menú de operaciones| Usuario | Profesor|                 
| RQ06    | Modificar los proyectos creados en el sistema, se podrá modificar la descripción, el tiempo de vencimiento, eliminar o agregar usuarios (administradores), marcar tareas como cerradas, cambiar descripción y plazo de vencimiento de tareas. También se podrán establecer preferencias de notificaciones (personalmente)| Usuario | Profesor | 
| RQ07    | Crear las tareas necesarias para el correcto desarrollo del proyecto, y en algunos casos se deberá modificar el proyecto para crear más tareas en caso de ser necesario | Usuario | Profesor |
| RQ08    | Listar las tareas del proyecto, deberá mostrarse en cada proyecto, deberá incluir la descripción de la tarea, los usuarios asignados y el tiempo de vencimiento  | Usuario | Profesor |
| RQ09    | Asignar los tiempos para la ejecución del proyecto (total) y de cada una de sus tareas (parciales), en las cuales el project manager (PM) es el encargado de analizar las etapas del proyecto y posteriormente determina las tareas necesarias para el desarrollo del proyecto| Usuario | Profesor |
| RQ10    | Asignar el/los responsable(s) de cada una de las tareas creadas en el proyecto. Cada tarea deberá tener como mínimo a una persona encargada, y en caso de requerirse podrán asignarse más personas para una tarea. | Usuario | Profesor |
| RQ11    | Modificar las tareas del proyecto en término de plazos y usuarios responsables, casos en los cuales se debe contemplar el cronograma del proyecto y las repercusiones que pueda traer sobre el mismo | Usuario | Profesor |
| RQ12    | Eliminar algunas tareas del proyecto, siempre y cuando éstas no hagan parte de la ruta crítica del proyecto.| Usuario | Profesor |
| RQ13    | Realizar un listado con las tareas que estén pendientes y a partir de esto se debe generar un reporte con el fin de alertar a las personas encargadas de las tareas | Usuario | Profesor |
| RQ14    | Crear un perfil de usuario para cada persona involucrada en el proyecto, de manera que permita consultar su historial (en cuántos proyectos ha trabajado, habilidades, etc) | Usuario | Profesor |
| RQ15    | Buscar las tareas del proyecto a partir de su título o responsable asignado. De igual manera, al buscar a una persona debe mostrar las tareas que tenga asignadas.  | Usuario | Profesor |

