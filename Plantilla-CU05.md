## Listar proyectos

| Campo| Información|
| -----| ---- |
| Autor | Andrés Correcha - 13/09/2024 |
| Nombre | < < Listar proyectos > > |
| Descripción | < < Se le muestra al usuario administrador un listado que permita evidenciar todos los proyectos creados, mostrando si éstos están en curso o finalizados > > |
| Datos salida| < < Listado de proyectos> >  |
| Actor | < < Usuario funcional > >|
| Requerimiento  base  | < < RQ05 > >|
| Precondiciones  | < < Que el usuario esté autenticado en el sistema > > |
| Postcondiciones | < < N/A > >  |
| Mockup| < < Imagen de referencia > > |

## Flujo

| Actor | Sistema|
| -----| ---- |
| < < 1. El usuario ingresa al menú de operaciones y debe elegir la opción "Listar proyectos" > > |  |
| | < < 2. Se le solicita al usuario mediante un menú que especifique si desea ver los proyectos en curso, finalizados o de ambos tipos> >  |
| < < 3. El usuario despliega el menú y elige la opción que desee. > > | |
| | < < 4. Se le muestra al usuario el listado de acuerdo al criterio de búsqueda seleccionado > > | 

## Excepciones

| Paso | Solución|
| -----| ---- |
| < < 3. El usuario elige una opción que no produce ningún resultado> > |< < 3. Debe elegir otra opción que ofrezca mayores resultados o ampliar el criterio de búsqueda > > |
