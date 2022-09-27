### Listar nombre de Libros Disponibles
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ronal Reina 22/09/2022 |
| Nombre | Listar nombre de Libros disponibles |
| Descripción | El programador realizara un campo de filtro por nombre de libro en la acción de reservar libros para facilitar la búsqueda de libros al usuario, el sistema desplegara un listado de los libros que coincidan con las características que digito el usuario |
| Datos entrada| Letra Inicial del Nombre del libro que desea buscar |
| Datos salida| Lista de los nombre que coinciden con ese carácter |
| Actor | usuario |
| Requerimiento  base  |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png%29%7C)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Ingresar la letra inicial |  |
| | 2.Comparar con el listado de los libros disponibles  |
| | 3. listar los nombres de los libros similares|

## Excepciones

| Paso | Solución|
| -----| ---- |
| 2. Los datos no coinciden| 2.1. No muestra datos  |
|  | 2.2. Mensaje en pantalla "el nombre de ingresado no coincide"|
