### Notificación de la terminación de la reserva
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ronal Reina 22/09/2022 |
| Nombre |  Envió de notificación por correo para informar al usuario la terminación de la reserva de los libros, resaltando la fecha final |
| Datos entrada| N/A |
| Datos salida| N/A |
| Actor | sistema|
| Requerimiento  base  |
| Precondiciones  | cumplir la fecha final de una reserva|
| Postcondiciones | N/A |
| Mockup||

## Flujo

| Actor | Sistema|
| -----| ---- |
| | 1. validar la fecha final de la reserva  |
| | 2. Enviar la notificación de terminación de la reserva |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. La información de la reserva no es correcta| 2.1.no envía la notificación|
|  | 2.2. Mensaje en pantalla "La reserva no se completo"|
