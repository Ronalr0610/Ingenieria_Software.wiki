### Confirmación reserva
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ronal Reina 22/09/2022 |
| Nombre | Confirmación reserva |
| Descripción | Envió de notificaciones por correo para informar al usuario la confirmación de la reserva de los libros que acabo de realizar, El programador deberá tener en cuenta el correo que ingreso el usuario en la reserva para enviarle la notificación  |
| Datos entrada| reserva completa |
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
