# *Diagrama de flujo, clases incluidas, su propósito, métodos y variables.*
## Diagrama de flujo
****https://drive.google.com/file/d/1fs9xFe6e2YxApBHPYFhTtQQPVLvgUGvC/view?usp=sharing****
## * **Clase Main(Principal)**
### Descripción y propósito
Clase principal en donde inicia el programa y en donde se llaman los métodos los cuales contienen lo necesario para que el código funcione, en esta ocasión trabaja directamente con el menú de usuario, la creación de archivos Json y la validación de usuario.
Su propósito es el que la aplicación lleve un orden especifico, además de que se pueda trabajar desde un "menú" principal, esta "clase" es con la primera que "interactúa" el usuario.
### Descripción de sus métodos y variables
Esta clase principal cuenta con su desarrollo principal en el cual se trabaja principalmente con las variables que permiten la creación de los archivos Json, así como con las variables de usuario y contraseña las cuales funcionan como credenciales y que permiten al programa comparar lo que ingrese el usuario, con lo que ya existe en el archivo Json para validar que el usuario cuente con las credenciales adecuadas.
Además cuenta con el método de "menu", el cual trabaja con las variables de los archivo Json, así como dos variables de opciones "opciones" y "opcion2" las cuales corresponden a un menú y submenú respectivamente, en donde a través de distintos if, ciclos y try, catch, se obtiene un menú que el usuario puede utilizar la cantidad de veces que desee.
* user: Variable tipo String en donde se almacena el usuario ingresado por el usuario.
* Contrasena: Variable tipo String en donde se almacena la contraseña ingresada por el usuario.
* opciones: variable tipo String en donde se almacena la opción ingresada por el usuario en el menú principal.
* opcion2: variable tipo String en donde se almacena la opción ingresada por el usuario en el menú secundario.
* String ARCHIVO : variable en donde se almacena el nombre del archivo para pacientes Json.
* String ARCHIVOM : variable en donde se almacena el nombre del archivo para médicos Json.
* String ARCHIVOC : variable en donde se almacena el nombre del archivo para citas Json.
* String ARCHIVOU : variable en donde se almacena el nombre del archivo para usuarios Json.

**Métodos**
* Principal(): en esta parte, se da la bienvenida al sistema, además de iniciar con los archivos Json, así como la solicitud y validación de las credenciales del usuario.
* Método menu(): método en donde se desarrolla un menú para que el usuario pueda interactuar.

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
* *Además de los métodos get y set que nos permiten trabajar con las variables.

## * **Clase Medico**
### Descripción y propósito
En esta clase es donde se trabajan con los datos de los médicos, en donde hereda algunas caracteristicas de la clase persona, de la cual hablare más adelante, en esta se solicitan los datos al usuario, se convierten en objetos y se cargan al Json.
### Descripción de sus métodos y variables
**Iniciaremos con sus variables:**
* id: Variable entera, heredada de persona, la cual consiste en un número de identificación para el doctor.
* nombre: Variable string la cual es heredada de persona, consiste en el almacenamiento del nombre del doctor.
* apellido: Variable string la cual es heredada de persona, consiste en el almacenamiento del nombre del doctor.
* edad: Variable entera, heredada de persona, la cual consiste en la edad del doctor.
* especialidad : Variable String propia de médico la cual almacena la especialidad del mismo.
* Lista medico : Lista que almacena los datos antes de pasarlos al archivo Json.


**Ahora sobre los métodos de esta clase:**
* altaDoctor(): Método que solicita al usuario los datos necesarios sobre el doctor, con la Finalidad de crear el objeto y con el apoyo de guardaMedico, crear el Json o en su caso actualizarlo.
* guardaMedico():Permite tomar los datos almacenados con anterioridad para convertirlos en Json y actualizar el archivo Json del médico.
* cargaMedico(): Método que le permite al usuario "Ver" los datos del doctor en la consola del sistema.
* *Además de los métodos get y set que nos permiten trabajar con las variables.
## * **Clase Paciente**
### Descripción y propósito
Clase que permite el desarrollo del paciente, en donde se solicitan distintos datos que la clínica puede necesitar y en base a eso, actualiza el archivo Json, por lo que a través de esta clase, se permite almacenar a los pacientes en el archivo Json.
### Descripción de sus métodos y variables
**Iniciamos con sus variables:**
** id: Variable entera, heredada de persona, la cual consiste en un número de identificación para el paciente.
* nombre: Variable string la cual es heredada de persona, consiste en el almacenamiento del nombre del paciente.
* apellido: Variable string la cual es heredada de persona, consiste en el almacenamiento del nombre del paciente.
* edad: Variable entera, heredada de persona, la cual consiste en la edad del paciente.
* email: Variable String, heredada de persona, la cual consiste en un Email de contacto del usuario.
* genero: Variable string heredada de persona, la cual consiste en el genero del paciente.

**Ahora sobre los métodos de esta clase:**
* altaPaciente(): Método que solicita al usuario los datos necesarios para la creación de un registro de paciente, con la Finalidad de crear el objeto y con el apoyo de guardaPaciente, crear el Json o en su caso actualizarlo y tener un registro de los datos del usuario
* guardaPaciente():Permite tomar los datos almacenados con anterioridad para convertirlos en Json y actualizar el archivo Json del paciente.
* cargaPaciente(): Método que le permite al usuario "Ver" los datos del paciente en la consola del sistema.
* *Además de los métodos get y set que nos permiten trabajar con las variables.

## * **Clase Persona**
### Descripción y propósito
Esta clase funciona como clase con los atributos que coinciden en una persona, en el caso que sea médico o paciente, en esta se establecen los atributos básicos que son necesarios para los registros de ambos.
**Iniciamos con sus variables:**
** id: Variable entera, la cual permite registrar un número de identificación.
* nombre: Variable string la permite almacenar un nombre de una persona.
* apellido: Variable string la cual permite almacenar el apellido de una persona.
* edad: Variable entera, la cual permite almacenar la edad de una persona.
* email: Variable String, la cual almacena el correo de una persona.
* genero: Variable string, la cual almacena el genero de una persona.


**Ahora sobre sus métodos.**
**En este caso solo cuenta con los métodos get y set de las variables, los cuales permiten trabajar con las variables asignadas, desde otras clases, principalmente desde donde se heredo**


### Descripción de sus métodos y variables
## * **Clase Usuario**
### Descripción y propósito
Finalmente tenemos la clase usuario en la cual se desarrolla la parte de usuarios y contraseñas del programa, por lo que su finalidad es tener un archivo que almacene los usuarios y contraseñas para que puedan ser validadas en el menú principal.
### Descripción de sus métodos y variables
En este caso contamos con dos variables:
* user: Variable tipo string que almacena el nombre de usuario quien intenta ingresar para ser validado más adelante, en conjunto a la contraseña
* Contrasena: Variable tipo string que almacena la contraseña del usuario, la cual es validada en conjunto al usuario ingresado.
* Lista Usuario: Permite almacenar los datos de manera temporal para después almacenarlos en el archivo Json.

**Ahora sobre sus métodos.**
altaUsuario(): Método que solicita los datos de un nuevo usuario y en conjunto con el método guardaUsuario(), almacena los datos en el archivo Json creado anteriormente.
guardaUsuario():Método que convierte el objeto con los datos en Json y actualiza el documento creado con anterioridad.
CargaUsuario():En este caso este método solo esta de manera preventiva, en caso de que se solicite, pero permite ver los usuarios y contraseñas en caso de que el cliente lo requiera.
* *Además de los métodos get y set que nos permiten trabajar con las variables.