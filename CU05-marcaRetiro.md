# Marcar Retiro
## Identificación

| Campo| Información|
| -----| ---- |
| Actor | Usuario |
| Nombre | Marcar Retiro|
| Descripción | Cuando el usuario se acerque a retirar un articulo, el administrador marcará como hecho el retiro por parte del usuario. La manera como marcará el articulo como retirado desde el perfil del administrador tendrá la opción de buscar por el número de identificación del usuario los artículos que tenga por retirar, hará la selección y deberá presionar en el botón "Retiro", a lo cual el sistema generará una fecha máxima de entrega. Adicional a esto se genera el registro con los datos del usuario y del administrador que marco el retiro, fecha y hora del retiro.|
| Datos entrada| Identificación usuario |
| Datos salida| Lista de libros y revistas en préstamo, con la fecha máxima de entrega e información del articulo|
| Requerimiento  base  |RQ04| 
| Precondiciones  | RQ10 |
| Postcondiciones | N/A |
| Mockup||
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