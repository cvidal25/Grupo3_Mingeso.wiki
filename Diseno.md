# Diseño del Proyecto

1. [Diagrama de Arquitectura](#diagrama-de-arquitectura)
1. [Vista 3+1](#vista-3+1)
1. [Modelo Entidad Relación](#modelo-entidad-relación)
1. [Patrones de Diseño](#patrones-de-diseño)

## Diagrama de Arquitectura

Para garantizar que el sistema satisfaga las necesidades de los usuarios, se generó un diagrama de arquitectura, que busca representar la operación e interacción entre diferentes tecnologías que serán utilizadas en el desarrollo, aclarando los flujos de los datos, que puede darse en el sistema.

IMAGEN


### Our Stack

* Front-end
  * React
* Back-end
  * Spring
* BD
  * MySQL

* Soporte de la Arquitectura
  * Docker



## Vista 3+1

### Vista Logica

Imagen

### Vista Despliegue

In our application we need to persist important data related to the solution that support all the requirements, for this we use a Relational Database to store it.

Imagen


### Vista de Datos

In our application we need to persist important data related to the solution that support all the requirements, for this we use a Relational Database to store it.

Imagen


# Modelo Entidad Relación

![Diagrama MER](img/mingeso.png)

### Diccionario

For a better understanding of the diagram, here can be found the description of the most important tables and their attributes.

**Exercise:** Entity representing the users that access .

* **title:** Number that represents the unique rol of a person, in this case, the patient.
* **body:** Name of the patient.
* **lenguage:** Last name of the patient.
* **initial date:** Age of the patient.
* **finish date:** Age of the patient.
* **total score:** Age of the patient.
* **input:** Age of the patient.
* **output:** Age of the patient.


**User:** Entity representing the users who are health professionals, who deliver services.

* **username:** Number that represents the unique rol of a person, in this case, the professional.
* **name:** Name of the professional.
* **user type:** Last name of the professional.
* **email:** Age of the professional.
* **password:** Nationality of the professional.
* **career:** Professional title.
* **coordination:** Date when the professional was granted his title.


## Patrones de Diseño
*
*