== Acerca de == 

El programa requiere de la creación de una base de datos en formato csv de usuarios y contraseñas en el archivo login.csv, mismo que solo debe ser accesible para el administrador del programa, y no para los usuarios.

Main da la bienvenida al programa y carga la clase login, el metodo inicio(), donde se solicita al usuario su id de usuario, y su contraseña. Si la id de usuario no existe, el programa termina y se le solicita al usuario que contacte a soporte técnico para agregarlo a la base de datos. Si la contraseña es incorrecta, se le da la opción al usuario de volverlo a intentar o salir del programa. No se le da la opción al usuario de crear un userid y constraseña, pues esto estaba fuera del alcance del proyecto, y no estaba incluido en las instrucciones.

Una vez que el usuario y la contraseña son validados, se carga la clase menuPrincipal, con el metodo opciones(), es un switch donde el usuario decide si quiere agregar un doctor, agregar un paciente, crear una cita, regresar a login, o salir del programa.

Si el usuario quisiera agregar un doctor, se carga el metodo agregar() de la clase doctores. Se carga o se crea una base de datos csv de doctores, basado en un ArrayList, donde se almacena un UDID, nombre de doctor, y especialidad. Se le pide al usuario que ingrese el nombre del nuevo doctor, y su especialidad, y luego se agregan al ArrayList, para posteriormente guardarse en una sobreescritura del archivo csv.

Similarmente, si el usuario quisiera agregar un paciente, se carga el metodo agregar() de la clase pacientes. Se carga o se crea una base de datos csv de pacientes, basado en un HashMap, donde se almacena un UDID, y el nombre del paciente,. Se le pide al usuario que ingrese el nombre del nuevo paciente, y luego se agregan al HashMap, para posteriormente guardarse en una sobreescritura del archivo csv.

Finalmente, si el usuario quisiera agregar una cita, se invoca el metodo agregar() de la clase citas. Se carga a HashMap la base de datos de pacientes, y el UDID y nombre de los doctores, ignorando su especialidad. Además, se carga o se crea una base de datos csv con las citas. Se pide al usuario ingresar el nombre del paciente. Si el paciente no existe, se le dirige a pacientes.agregar(). Luego, se le pide al usuario ingresar el nombre del doctor, si el doctor no existe, se le dirge a doctores.agregar(). Finalmente, se le solicita al usuario la fecha, hora, y motivo de la cita. Todos estos datos son agregardos a un ArrayList de String[] (Arreglo de arreglos), mismos que se exportan a la base de datos csv.

Al finalizar cada una de las actividades, se regresa al menu prinicipal, donde el usuario tiene la opción de cerrar sesión, o salir del programa.

== Proyecto ==

Diagrama de Flujo.

![](https://github.com/gsanchez1982/Evidencia/blob/master/evidencia_flujo.jpg?raw=true)

La explicación del programa se detalla en la sección "Acerca de".