# Consultar fecha de Retiro
## Identificación

| Campo| Información|
| -----| ---- |
| Actor | Usuario |
| Nombre | Consultar fecha de Retiro |
| Descripción | En el perfil de usuario, este podrá Consultar la fecha de retiro de los libros o revistas que tiene en reserva, a través de un botón "Mis Reservas", al darle clic, mostrar la información de los artículos que tiene reservados y pendientes por retirar, visualizando el plazo que tiene para realizar el retiro y la información de los artículos: título, autor/es, fecha de publicación y categoría|
| Datos entrada| identificación |
| Datos salida| Lista de libros y revistas en reserva, pendientes por retiro, visualizando la fecha máxima de retiro|
| Requerimiento  base  |[RQ04](Acta_de_requerimientos)| 
| Precondiciones  | [RQ02](Acta_de_requerimientos) |
| Postcondiciones | N/A |
| Mockup|![Mockup cu03](https://user-images.githubusercontent.com/110855760/196515389-29601f5d-dcb4-4a31-bfb4-c892b836ef14.jpg)|
| Autor | Santiago Cruz Santisteban - 22/09/2022 |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Acceder a el perfil de usuario| |
| 2. Dar click en "Mis Reservas" |3. Verificar que libros y revistas tiene reservados el usuario|
||4. Imprimir las reservas que tiene el usuario|

## Excepciones

| Paso | Solución|
| -----| ---- |
|1. El usuario no esta registrado | Direccionar a la pagina de registro e ingreso|
|3. El usuario no tiene artículos reservados |mostrar el mensaje "No tienes artículos en reserva"|
| Servidor de aplicaciones no disponible | Verificar puerto y acceso.|