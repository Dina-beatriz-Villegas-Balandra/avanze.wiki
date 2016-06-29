
DESCRIPCIÓN GENERAL

Perspectiva del producto
La interfaz de usuario interactuará con clientes de automóviles el piloto, mediante un mecanismo de comunicación que deberá definirse.
Funcionalidad del producto. La interfaz de usuario tendrá acceso a la bitácora del automóvil, para consultar las fallas y el historial del automóvil.

La interfaz de usuario incluirá mecanismos que faciliten la navegación del cliente

La recepcionista procede a completar los datos  de  la  orden  que  contiene  la  fecha  y  hora  en  que  se  llena  la  misma  y  la  falla  del  automóvil.  La  orden se registra con el  estado  “Pendiente”.  Luego la  recepcionista  le  entrega la OST impresa al cliente y otra copia al técnico supervisor.  Para comenzar el proceso de reparación de equipos,  el técnico supervisor procede a  revisar  el  automóvil  para  realizar  un  diagnóstico  del  problema.  El  técnico  supervisor consulta del sistema la bitácora de problemas, el cual presenta la solución respectiva.  En caso de no estar registrada, lo registra al momento de registrar el informe técnico.  Al finalizar la reparación el técnico supervisor registra el informe
Características de los usuarios:

Tipo de usuario	Cualquiera, preferentemente un cliente
Formación	Básica
Habilidades	Manejo de la pc y del teclado y ratón
Actividades	Sin preferencias

Las interfaces de usuario deberán ser de manejo intuitivo, fácil de aprender y sencillo de manejar. El sistema deberá presentar un alto grado de usabilidad. Lo deseable sería que un usuario nuevo se familiarizase con el sistema en muy
poco tiempo, siendo de uso inmediato para la reparación del automóvil.
Restricciones

Restricciones a tener en cuenta para un correcto desarrollo del sistema:

El código del sistema será exclusivamente HTML5 y sus lenguajes complementarios.
Contenido básico de página web. 
Compatibilidad con los navegadores más comunes.
El sistema se diseñará según un modelo cliente/servidor.
El sistema basará sus comunicaciones en protocolos estándar de Internet. 

Suposiciones y dependencias
Existen varios factores que pueden afectar a los requisitos ante su modificación.

          
La probabilidad de problemas de compatibilidad y actualizaciones en Internet Explorer puede afectar a la restricción de correcto funcionamiento en los navegadores más comunes.
Si la conexión a internet del cliente no tiene unos mínimos de transmisión de datos, el sistema podría no cargar correctamente si maneja mucha información.
La interfaz de usuario Automóvil el piloto realiza sus consultas sobre la historial del automóvil perteneciente a un cliente el piloto. Por tanto, hay una dependencia de comunicación entre ambos.

Evolución previsible del sistema

Con vistas al desarrollo del proyecto y su aceptación por parte del público se tendrán en cuenta las siguientes actualizaciones y mejoras.

Posibilidad de guardar el historial del vehículo.
Crear una versión para dispositivos móviles
Ampliación de la web con el sistema automóviles.


REQUISITOS ESPECÍFICOS

Requisitos comunes de los interfaces

Descripción detallada de todas las entradas y salidas del sistema de software.

Interfaces de usuario

Número de requisito	#1
Nombre de requisito	Sistema fácil de entender
Tipo	0 Requisito

Fuente del requisito	
Prioridad del requisito	0 Alta/Esencial
	

El sistema desarrollado debe llamar la atención de los usuarios para que tengan el deseo de usarlo. Para ello, y como es la primera vez que nos encargamos de la tarea de la creación del sistema, se decide que sea simple y corto, para facilitar que la experiencia del usuario al interactuar con el sistema y se pueda conseguir el resultado deseado. Los sistemas simples suelen ser los más fáciles de entender.

Interfaces de hardware: Para poder disfrutar del sistema no se requiere especificar ningún requisito hardware porque es un sistema que apenas toma recursos para que funcione, además de que lo hace sobre los navegadores webs, una aplicación que soportan sin problemas los ordenadores de todo tipo y características.

Interfaces de software : Comunicación con otros módulos, la comunicación con los clientes el piloto se realizará mediante protocolos basados en estándares que permitan cumplir los demás requisitos del sistema.

Interfaces de comunicación
No se han definido

REQUISITOS FUNCIONALES

REQ01: Acceso al historial
La interfaz de usuario podrá acceder a toda la información de un cliente el piloto.

REQ02: Búsquedas sobre la información del automóvil
La interfaz de usuario permitirá realizar búsquedas de descripciones, para lo cual se pueden especificar total o parcialmente las descripciones a buscar.

REQ03: Refinamiento del automóvil
La interfaz de usuario, tras efectuar una búsqueda y mostrar los resultados al usuario, permitirá refinar la búsqueda, es decir, reescribirla a partir de la actual haciéndola más fácil su reparo.

REQ04: Acceso a recursos
Los resultados de la búsqueda incluirán mecanismos que permitirán al usuario solicitar la realización de una copia local del recurso referenciado por la descripción.

REQUISITOS NO FUNCIONALES

Requisitos de rendimiento: El rendimiento de las distintas partes del proyecto debe cumplir unos mínimos deseables.

La web deberá ser lo suficientemente simple como para cargaren todo caso en un tiempo razonable, menos de 1 segundo para no perder al usuario.
El login se deberá visualizar inmediatamente al pulsar el botón de inicio
Los requisitos mínimos de hardware deben especificarse en la web.

Seguridad: Cuando el usuario accede al servicio  el sistema se encargara de poner las herramientas de seguridad necesarias para que no haya ningún problema.

Fiabilidad: La carga del sistema podrá fallar en un máximo del 95%. El objetivo principal del proyecto era poder realizar un sistema funcional, no se ha tratado en profundidad la parte de la estabilidad pues al ser realizado por ingenieros novatos no tenían tanto grado de conocimiento para obtener un sistema totalmente libre de fallos. 


Disponibilidad: El servidor web, plataforma donde está colgada en Internet la página web.

Mantenibilidad: Para el correcto funcionamiento tanto de la web como del sistema será necesario adaptar sus respectivos códigos a los constantes cambios de las tecnologías en las que se apoyan. Los desarrolladores del código deberán llevar a cabo ciertas tareas de mantenimiento para evitar fallos.
Los usuarios podrían tener problemas con actualizaciones de los navegadores por lo que esto se tendrá que tener en cuenta.

Portabilidad: El juego, que está hecho en HTML5, es ejecutable bajo cualquier sistema operativo: Windows, Linux, Android. Ya que se ejecuta de nuevo gracias al navegador web, teniendo todos los archivos necesarios descargados en tu disco duro. Por eso muchos desarrolladores están convencidos de que es la tecnología del futuro, por su gran portabilidad.

Otros requisitos
No nada

