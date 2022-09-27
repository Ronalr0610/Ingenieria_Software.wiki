### Reserva Libro
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Ronal Reina 22/09/2022 |
| Nombre | Reserva de Libros |
| Descripción | Un usuario realizara la reserva de libros,  el programador colocara en el sistema una lista de los nombres de los libros que se encuentren disponibles por lo tanto debera tener campos para el tipo de documento,  el numero de identificación sin puntos ni comas y su respectivo correo electronico, debe permitir seleccionar el libro al usuario, debe tener un campo de fecha inicial y un campo de fecha final de la reserva. (Odontología, Medicina general y Medicina Pediátrica.) |
| Datos entrada| nombre, identificación y fecha de Nacimiento del paciente, fecha de la cita y tipo de cita |
| Datos salida| N/A |
| Actor | usuario |
| Requerimiento  base  |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Reservar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha inicial no sea menor a hoy|
| | 5. Validar la fecha final sea mayor a la fecha inicial|
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos son vacíos | 3.1. No almaceno información  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de Reserva de Libros|