### Notificación de la confirmación de la reserva
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ronal Reina 22/09/2022 |
| Nombre |  Envió de notificación por correo para informar al usuario la reserva de los libros, con las fecha inicial y la fecha final |
| Datos entrada| N/A |
| Datos salida| N/A |
| Actor | sistema|
| Requerimiento  base  |
| Precondiciones  | El usuario debe realizar la reserva de un libro|
| Postcondiciones | N/A |
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. dar Clic en botón "reservar" | 2. validar la información de la reserva  |
| | 3. Enviar la notificación de la reserva |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. La información del archivo no es correcta| 2.1.no cargo la lista de libros |
|  | 2.2. Mensaje en pantalla "los campos del archivo no son correctos"|
