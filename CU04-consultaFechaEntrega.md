# Consultar fecha de Entrega
## Identificación

| Campo| Información|
| -----| ---- |
| Actor | Usuario |
| Nombre | Consultar fecha de Entrega|
| Descripción | Consultar la fecha limite de entrega Usuario El usuario podrá visualizar en su perfil los artículos que tiene prestados y la fecha que tiene que entrega el articulo|
| Datos entrada| Identificación |
| Datos salida| Lista de libros y revistas en préstamo, con la fecha máxima de entrega|
| Requerimiento  base  |RQ04| 
| Precondiciones  | RQ02 |
| Postcondiciones | N/A |
| Mockup||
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