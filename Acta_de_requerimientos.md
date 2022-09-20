# Listado de Requerimientos

|Código|Requerimiento|SI/NO|
|------|--------------|-------|
|RQ01|**Listar** libros y revistas disponibles para reserva, mostrando las categorías de acuerdo a los generos literarios disponibles en la biblioteca, Permitiendo filtrar por categorías, autores y fechas de publicación||
|RQ02|El usuario podrá **Reservar** libros y revistas, dentro de la lista podra seleccionar los artículos que desea reservar, luego se hacer la elección se tendrá un botón "RESERVAR" el cuál realizará la accion de reserva, a la cual pasarán varios escenarios, el usuario no tiene iniciada seción o no tiene cuenta, para ellos aparece la ventana para realizar el inicio de sesión o la creación de usuario. Para la creación de usuario se necesitará correo electrónico, contraseña, nombre completo, número de identificación y profesión, posterior al registro se verifica los artículos a reservar, con otro botón. En el caso que ya tenga iniciada, se genera la reserva se muestra una ventana con los artículos, los datos del usuario, tales como nombre, identificación y correo electrónico, adicional la información de la fecha en la que se debe recoger los artículos. Al correo electrónico le llegará la información de la reserva (datos del usuario y fecha para recoger)||
|RQ03|**Generar** una fecha limite para recoger el libro o la revista Sistema Dependiendo de la fecha en la que se realice la reserva el sistema generará una fecha máxima para que el usuario realice el retiro, si se pasa de esta fecha perderá la reserva y se le notificará por correo electrónico, adicional a esto cuando se realice la reserva se marcara que este libro o revista se encuentra prestado al respectivo usuario||
|RQ04|**Consultar** la fecha de retiro de los libros o revistas Usuario El usuario en su perfil podrá consultar que artículos tiene reservados y pendientes por retirar, visualizando el plazo que tiene para realizar el retiro||
|RQ05|Cuando se realice el retiro de los libros y revistas, **generar** una fecha limite de entrega Sistema Una vez generada el retiro del articulo por parte del usuario, se marcara el retiro, y a su vez se generará la fecha que tiene que entregar el articulo||
|RQ06|**Consultar** la fecha limite de entrega Usuario El usuario podrá visualizar en su perfil los artículos que tiene prestados y la fecha que tiene que entrega el articulo||
|RQ07|**Enviar** un correo electrónico si el usuario se pasa de la fecha de entrega y **generar** una multa por el retraso Sistema||
|RQ08|**Gestionar** la lista de libros y articulos Administrador||
|RQ09|Si se realiza la reserva, saber quien lo reserva, para ello **crear** un perfil de usuario Usuario||
|RQ010|Si el usuario ya esta creado, permitirle **Iniciar sesión** para visualizar su perfil Sistema||
