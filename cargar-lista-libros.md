### Cargar lista de libros disponibles
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ronal Reina 22/09/2022 |
| Nombre | Cargar lista de libros disponibles |
| Descripción | El administrador del sistema podrá guardar la lista de libros que están disponibles, la carga de la lista de los libros se realizara por medio de un documento de Excel. El programador deberá colocar un botón de carga masiva y permitirá seleccionar el documento de Excel donde se encuéntre la lista de los libros.  |
| Datos entrada| archivo de Excel |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. seleccionar botón de "Cargar lista de libros |  |
| 2. seleccionar el archivo en Excel | 3. Validar la información del archivo |
| | 4. Listar los libros cargados|

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. La información del archivo no es correcta| 2.1.no cargo la lista de libros |
|  | 2.2. Mensaje en pantalla "los campos del archivo no son correctos"|
