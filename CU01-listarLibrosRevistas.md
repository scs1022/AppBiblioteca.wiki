# Listar Libros y Revistas
## Identificación

| Campo| Información|
| -----| ---- |
| Actor | Usuario |
| Nombre | Listar Libros y Revistas |
| Descripción | Listar libros y revistas disponibles para reserva, mostrando las categorías de acuerdo a los géneros literarios disponibles en la biblioteca, permitiendo filtrar por categorías, autores y fechas de publicación |
| Datos entrada| N/A |
| Datos salida| Lista de libros y revistas disponibles |
| Requerimiento  base  |RQ01| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)%7C)
| Autor | Santiago Cruz Santisteban - 22/09/2022 |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Hacer click sobre el botón "Listar" | 2. Listar los libros y revistas disponibles |
| | 3. Validar las categorías seleccionadas que los datos no estén vacíos  |
| | 4. Validar que la fecha de nacimiento menor a hoy|
| | 5. Validar la fecha de cita sea mayor a hoy|
| | 6. Validar el tipo de fecha según la edad

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|