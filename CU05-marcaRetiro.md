# Marcar Retiro
## Identificación

| Campo| Información|
| -----| ---- |
| Actor | Administrador |
| Nombre | Marcar Retiro|
| Descripción | Cuando el usuario se acerque a retirar un articulo, el administrador marcará como hecho el retiro por parte del usuario. La manera como marcará el articulo como retirado desde el perfil del administrador tendrá la opción de buscar por el número de identificación del usuario los artículos que tenga por retirar, hará la selección y deberá presionar en el botón "Retiro", a lo cual el sistema generará una fecha máxima de entrega. Adicional a esto se genera el registro con los datos del usuario y del administrador que marco el retiro, fecha y hora del retiro.|
| Datos entrada| Identificación usuario |
| Datos salida| Información del artuculo que se marca como retirado, junto con los datos del usuario y el id del administrador que realiza la entrega|
| Requerimiento  base  |[RQ09](Acta_de_requerimientos)| 
| Precondiciones  | [RQ02](Acta_de_requerimientos) |
| Postcondiciones | [RQ05](Acta_de_requerimientos) |
| Mockup|![Mockup cu05](https://user-images.githubusercontent.com/110855760/196518759-16733a7b-0b2b-4f36-986c-44a0d7ac33db.jpg)|
| Autor | Santiago Cruz Santisteban - 22/09/2022 |

## Flujo
| Actor | Sistema|
| -----| ---- |
| 1. Acceder a el perfil de Administrador| |
| 2. Dar click en "Marcar Retiro" |3. Verificar que libros y revistas tiene el usuario para retirar|
||4. Imprimir la información de los artículos que el usuario retira, con la información del articulo, usuario y administrador|

## Excepciones

| Paso | Solución|
| -----| ---- |
|3. El usuario no tiene artículos por retirar | Mostrar en pantalla en mensaje "Este usuario no cuenta con artículos disponibles para retiro"|
| Servidor de aplicaciones no disponible | Verificar puerto y acceso.|