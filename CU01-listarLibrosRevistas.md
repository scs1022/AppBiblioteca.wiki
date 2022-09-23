# Listar Libros y Revistas
## Identificación

| Campo| Información|
| -----| ---- |
| Actor | Usuario |
| Nombre | Listar Libros y Revistas |
| Descripción | Listar libros y revistas disponibles para reserva, mostrando las categorías de acuerdo a los géneros literarios disponibles en la biblioteca, permitiendo filtrar por categorías, autores y fechas de publicación |
| Datos entrada| N/A |
| Datos salida| Lista de libros y revistas disponibles |
| Requerimiento  base  |RQ01| 
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![Mockup rq01](https://user-images.githubusercontent.com/110855760/191873858-3e3a56a4-d999-4907-b612-a04ad16b5fda.jpeg)|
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
| Servidor de aplicaciones no disponible | Verificar puerto y acceso.|