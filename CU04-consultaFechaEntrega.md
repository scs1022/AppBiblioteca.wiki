# Consultar fecha de Entrega
## Identificación

| Campo| Información|
| -----| ---- |
| Actor | Usuario |
| Nombre | Consultar fecha de Entrega|
| Descripción | Consultar la fecha limite de entrega, el usuario lo podrá visualizar en el perfil, al darle click en el botón "Mis Prestamos", una vez presionado se visualizará la lista de artículos que tiene en préstamo, mostrando fecha de retiro, información de los artículos, fecha de entrega|
| Datos entrada| Identificación |
| Datos salida| Lista de libros y revistas en préstamo, con la fecha máxima de entrega e información del articulo|
| Requerimiento  base  |[RQ04](Acta_de_requerimientos)| 
| Precondiciones  | [RQ02](Acta_de_requerimientos) |
| Postcondiciones | N/A |
| Mockup|![Mockup cu04](https://user-images.githubusercontent.com/110855760/196515488-1ce2df01-bc1b-4869-b874-7360975fba18.jpg)|
| Autor | Santiago Cruz Santisteban - 22/09/2022 |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Acceder a el perfil de usuario| |
| 2. Dar click en "Mis Prestamos" |3. Verificar que libros y revistas tiene en préstamo el usuario|
||4. Imprimir la información de los artículos que el usuario tiene en préstamo|

## Excepciones

| Paso | Solución|
| -----| ---- |
|1. El usuario no esta registrado | Direccionar a la pagina de registro e ingreso|
|3. El usuario no tiene artículos en préstamo | mostrar el mensaje "No tienes artículos en préstamo"|
| Servidor de aplicaciones no disponible | Verificar puerto y acceso.|