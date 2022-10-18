### Terminación de reserva
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ronal Reina 22/09/2022 |
| Nombre | Terminación de reserva |
| Descripción | Envió de notificaciones por correo para informar al usuario la terminación de la reserva de los libros, El programador deberá validar el tiempo de las reservas en las cuales el sistema detecte la terminación de la reserva y automáticamente con el correo que se encuentre en el nombre de usuario  |
| Datos entrada| fecha final de la reserva |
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
