# Reservar libros y revistas
## Identificación

| Campo| Información|
| -----| ---- |
| Actor | Usuario |
| Nombre | Reservar libros y revistas |
| Descripción | El usuario podrá Reservar libros y revistas, para ello dentro de la lista podrá seleccionar los artículos que desea reservar, luego de hacer la elección se tendrá un botón "RESERVAR" el cuál realizará la acción de reserva, a la cual pasarán varios escenarios, el usuario no tiene iniciada sesión o no tiene cuenta, para ello aparece la ventana para realizar el inicio de sesión o la creación de usuario. Para la creación de usuario se necesitará correo electrónico, contraseña, nombre completo, número de identificación y profesión, posterior al registro se verifica los artículos a reservar, con otro botón. En el caso que ya tenga iniciada, se genera la reserva, mostrando una ventana con los artículos, los datos del usuario, tales como nombre, identificación y correo electrónico, adicional la información de la fecha en la que se debe recoger los artículos. Al correo electrónico le llegará la información de la reserva (datos del usuario y fecha para recoger) |
| Datos entrada| Correo electrónico, nombre completo, hora y fecha, identificación |
| Datos salida| Lista de libros y revistas disponibles |
| Requerimiento  base  |[RQ02](Acta_de_requerimientos)| 
| Precondiciones  | [RQ01](Acta_de_requerimientos) |
| Postcondiciones | N/A |
| Mockup|![Mockup cu02](https://user-images.githubusercontent.com/110855760/196512261-4872cc55-d0ef-408d-8d07-31c638c6c333.jpg)|
| Autor | Santiago Cruz Santisteban - 22/09/2022 |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Hacer click sobre el botón "RESERVAR" | |
| 2. Verificar si se tienen seleccionados al por lo menos un articulo |3.Realizar la reserva de el/los articulo/s|
||4.Verificar si se realizó la reserva correctamente|

## Excepciones

| Paso | Solución|
| -----| ---- |
| Servidor de aplicaciones no disponible | Verificar puerto y acceso.|