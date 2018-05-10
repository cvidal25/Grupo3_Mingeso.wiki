# Diseño del Proyecto

1. [Diagrama ](#technology-architecture-diagram)
1. [Vista 3+1](#vista-3+1)
1. [Modelo Entidad Relación](#modelo-entidad-relación)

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


![Diagrama Vista Despliegue](img/despliegue.png)


### Vista de Datos

In our application we need to persist important data related to the solution that support all the requirements, for this we use a Relational Database to store it.

Imagen


# Modelo Entidad Relación

![Diagrama MER](img/mingeso.png)

### Diccionario

For a better understanding of the diagram, here can be found the description of the most important tables and their attributes.

**patients:** Entity representing the users that access the services of a professional.

* **rut:** Number that represents the unique rol of a person, in this case, the patient.
* **name:** Name of the patient.
* **last_name:** Last name of the patient.
* **age:** Age of the patient.

**professionals:** Entity representing the users who are health professionals, who deliver services.

* **rut:** Number that represents the unique rol of a person, in this case, the professional.
* **name:** Name of the professional.
* **last_name:** Last name of the professional.
* **age:** Age of the professional.
* **nationality:** Nationality of the professional.
* **job_title:** Professional title.
* **grant_date:** Date when the professional was granted his title.
* **granting_entity:** Entity that granted the professional the title.
* **speciality:** Speciality of the professional.
* **registration_number:** Number of the registration of the professional.
* **registration_date:** Date of the registration of the professional.
* **freelance:** This field indicates if the professional works as a freelance or not.
* **email:** E-mail of the professional.
* **phone:** Phone of the professional.
