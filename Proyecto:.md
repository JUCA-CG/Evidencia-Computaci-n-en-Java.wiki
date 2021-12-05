# *Diagrama de flujo, clases incluidas, su propósito, métodos y variables.*
## * **Clase Main(Principal)**
### Descripción y propósito
Clase principal en donde inicia el programa y en donde se llaman los métodos los cuales contienen lo necesario para que el código funcione, en esta ocasión trabaja directamente con el menú de usuario, la creación de archivos Json y la validación de usuario.
Su propósito es el que la aplicación lleve un orden especifico, además de que se pueda trabajar desde un "menú" principal, esta "clase" es con la primera que "interactúa" el usuario.
### Descripción de sus métodos y variables
Esta clase principal cuenta con su desarrollo principal en el cual se trabaja principalmente con las variables que permiten la creación de los archivos Json, así como con las variables de usuario y contraseña que permiten al programa comparar lo que ingrese el usuario, con lo que ya existe en el archivo Json, el cual es con el que interactúa el programa.
Además cuenta con el método de "menu", el cual trabaja con las variables de los archivo Json, así como dos variables de opciones "opciones" y "opcion2" las cuales corresponden a un menú y submenú respectivamente, en donde a través de distintos if, ciclos y try, catch, se obtiene un menú que el usuario puede utilizar la cantidad de veces que desee.
## * **Clase cita**
### Descripción y propósito
Esta clase es en donde se almacenan las citas que se vayan registrando en el sistema cuenta con 7 variables y 3 métodos que explicare en la siguiente sección, esta es la clase que "relaciona" de forma más visual a la clase de paciente y médico, ya que en esta se relaciona con id de ambas clases, y en base a ese id, se tiene la información necesaria, además a esto cuenta con las variables necesarias para la agenda de una cita.
### Descripción de sus métodos y variable
**Iniciamos con la explicación de las variables, contando con:**
* id: Variable entera que permite identificar el número de cita, la cuál se genera de manera automática.
*fecha: Variable string, la cual permite establecer una fecha en formato DD/MM/AA, para la cita.
* hora: Variable string, la cual permite establecer una hora en formato 24 horas HH/MM, para la cita.
* motivo: Variable String en la cual se registra el motivo de la consulta.
* idPaciente: Variable entera, la cual permite relacionar la cita, con el doctor que la atenderá.
* IdMedico: Variable entera, la cual permite relacionar la cita, con el paciente que será atendido.
* List<cita>: Variable tipo lista en donde se van almacenando los datos para después ser pasados al archivo Json.

**Ahora hablaremos de los métodos:**
* altaCita(): Método que permite dar de alta la cita a través de la toma de datos y de la creación de objeto "Cita" el cual es guardado en el archivo asignado a través del siguiente método "guardaCita()"
* guardaCita(): Método que permite guardar la cita en el documento Json a través de la creación de objeto a JSON, para luego realizar la escritura.
* cargacita(): Método que permite cargar los datos del Json, para que el usuario pueda "imprimirlos" en pantalla, en este caso con el formato de Json.

## * **Clase Medico**
### Descripción y propósito
### Descripción de sus métodos y variables
## * **Clase Paciente**
### Descripción y propósito
### Descripción de sus métodos y variables
## * **Clase Persona**
### Descripción y propósito
### Descripción de sus métodos y variables
## * **Clase Usuario**
### Descripción y propósito
### Descripción de sus métodos y variables