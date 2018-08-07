# Diseño del Proyecto

1. [Diagrama de Arquitectura](#diagrama-de-arquitectura)
1. [Vista 3+1](#vistas)
1. [Patrones de Diseño](#patrones-de-diseño)
1. Heurísticas de Nielsen(#heuristica-de-nielsen)  

## Diagrama de Arquitectura

Para garantizar que el sistema satisfaga las necesidades de los usuarios, se generó un diagrama de arquitectura, que busca representar la operación e interacción entre diferentes tecnologías que serán utilizadas en el desarrollo, aclarando los flujos de los datos, que puede darse en el sistema.

![Diagrama Preliminar de Arquitectura](img/arquitectura.png)


### Our Stack

* Front-end
  * React
* Back-end
  * Spring
* BD
  * MySQL

* Soporte de la Arquitectura
  * Docker



## Vistas

### Vista Logica

![Diagrama Vista Logica](img/logica.png)

### Vista Despliegue




![Diagrama Vista Despliegue](img/despliegue.png)


### Vista de Datos

![Diagrama MER](img/mer.png)

### Diccionario

Para un mejor entendimiento del diagrama, se agrega una pequeña descripcion de las tablas creadas.

**Exercise:** Entidad que almacena toda la información acerca de un ejercicio.

* **body:** El cuerpo del ejercicio, es decir, el enunciado.
* **days:** Número que representa la cantidad de días que estará disponible el enunciado
* **difficulty:** Número que indica el grado de dificultad del ejercicio (1 = facil, 2 = intermedio, 3 = dificil)
* **initial date:** Fecha inicial desde el cual estará disponible el ejercicio.
* **finish date:** Representa a la última fecha que estará disponible el enunciado.
* **input:** Almacena los inputs a probar.
* **output:** Almacena los resultados de los inputs colocados.
* **language:** Entero que representa el lenguaje de programación a utilizar (1 = python, 2 = java, 3 = c).
* **published:** Booleano que indica si el ejercicio se encuentra publicado o no.
* **total_score:** Número que representa el puntaje total del ejercicio.
* **title:** Título del ejercicio
* **topic:** Almacena el tópico al cual pertenece tal enunciado.



**User:** Entidad que representa al usuario del sistema, ya sea coordinador, profesor o alumno. 

* **career:** Corresponde a la carrera la cual estudia o ejerce tal usuario.
* **coordination:** Corresponde a la coordinación a la cual pertenece el usuario.
* **email:** Age of the professional.
* **username:** Nombre completo del usuario.
* **user type:** Entero que representa el tipo de usuario (1 = alumno, 2 = profesor, 3 = coordinador).

**User_Excercise:** Entidad intermedia que representa los ejercicios desarrollados por alumnos.
* **code:** Almacena el código escrito por el usuario alumno.
* **comment_analysis:** Booleano que indica si hay suficientes comentarios o no.
* **invalid_variables:** Almacena las variables que no son consideradas válidas según las buenas prácticas de programación.
* **main_body_analysis:** Booleano que indica si el código contiene las porciones principales de un código según las buenas prácticas de programación
* **date_resolution:** Fecha en que el alumno envió el desarrollo del ejercicio.
* **user_output:** El output o salida generada por el código enviado por el usuario alumno.
* **score:** Número que representa el puntaje calculado a partir del output del usuario.
* **solving_time:** Tiempo que se demora el usuario en resolver el enunciado.
* **indentation_analysis:** Booleano que indica si el código se encuentra debidamente indentado.
* **user_id:** Llave foránea que corresponde al usuario que resolvió el enunciado.
* **exercise_id:** Llave foránea que corresponde el ejercicio resuelto. 


## Patrones de Diseño
* Strategy
* Factory

## Heuristica de Nielsen 

* Visibilidad del estado del sistema.
* Utilizar el lenguaje de los usuarios.
* Control y libertad para el usuario.
* Prevención de errores.
* Minimizar la carga de la memoria del usuario.
* Diálogos estéticos y diseño minimalista.
* Ayudar a los usuarios a reconocer, diagnosticar y recuperarse de los errores
 

