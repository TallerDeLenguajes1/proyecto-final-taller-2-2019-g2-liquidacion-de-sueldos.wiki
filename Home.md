# Grupo G2 Liquidacion de Sueldos - wiki
Documentación del sistema de liquidación de sueldos.
## Requisitos del Proyecto
Se quiere llevar el registro de los recibos de sueldos de los empleados que trabajan en una municipalidad. Para ello el sistema debe tener almacenar información sobre la persona a la que pertenece el recibo de sueldo y el cargo de dicha persona. Además por cada recibo de sueldo es necesario tener un detalle con todos los conceptos.
## Diagrama Entidad - Relación
Para la realización de este proyecto se utilizó una base de datos existente.
![](https://github.com/TallerDeLenguajes1/proyecto-final-taller-2-2019-g2-liquidacion-de-sueldos/blob/development/img/entidad-relacion.png)
## Diagrama de clases UML
En base al diagrama entidad – relación se identificaron las entidades y relaciones que require el sistema.
![](https://github.com/TallerDeLenguajes1/proyecto-final-taller-2-2019-g2-liquidacion-de-sueldos/blob/development/img/UML-nuevo.png)
### Clases: 
* **Persona:** En esta clase se guarda información relevante de las personas cargadas en el sistema.
* **TipoCargo:** Posee información sobre el cargo, como nombre de cargo y sueldo base.
* **Cargo:** Posee informacón sobre los cargos que una persona ocupó u ocupa y la fecha en que ésta fue contratada.
* **ReciboSueldo:** En esta clase se guarda la información de las persona a la que pertenece dicho recibo, sueldo bruto, sueldo neto, mes y año en el que fué emitido.
* **TipoConcepto:** Se guarda información básica sobre el concepto del recibo
* **Conepto:** Guarda la relación entre un determinado reciboSueldo y los conceptos que éste tiene.
## Uso de la Aplicación
### Sistema de Liquidación de Sueldos - menú principal
![](https://github.com/TallerDeLenguajes1/proyecto-final-taller-2-2019-g2-liquidacion-de-sueldos/blob/development/img/inicio.png)
#### El menú principal cuenta con 4 botones:
* **Personas:** Abre una nueva ventana en la cuál se puede realizar: Alta, Baja y Modificación de las personas en el sistema.
![](https://github.com/TallerDeLenguajes1/proyecto-final-taller-2-2019-g2-liquidacion-de-sueldos/blob/development/img/persona1.png)
![](https://github.com/TallerDeLenguajes1/proyecto-final-taller-2-2019-g2-liquidacion-de-sueldos/blob/development/img/persona2.png)
* *  Una vez dentro de esta ventana se puede contratar y/o despedir personal.
![](https://github.com/TallerDeLenguajes1/proyecto-final-taller-2-2019-g2-liquidacion-de-sueldos/blob/development/img/persona5.png)
* **Cargos:** Abre una nueva ventana en la cuál se puede realizar: Alta, Baja y Modificación de los cargos en el sistema.
![](https://github.com/TallerDeLenguajes1/proyecto-final-taller-2-2019-g2-liquidacion-de-sueldos/blob/development/img/cargo1.png)
![](https://github.com/TallerDeLenguajes1/proyecto-final-taller-2-2019-g2-liquidacion-de-sueldos/blob/development/img/cargo2.png)
* **Recibos de Sueldo:** Abre una nueva ventana en la cuál se puede realizar: Alta, Baja y Modificación de las de los recibos de sueldos en el sistema.
* **Conceptos:** Abre usna nueva ventana en la cuál se puede realizar: Alta, Baja y Modificación de los conceptos en el sistema.
![](https://github.com/TallerDeLenguajes1/proyecto-final-taller-2-2019-g2-liquidacion-de-sueldos/blob/development/img/concepto1.png)
![](https://github.com/TallerDeLenguajes1/proyecto-final-taller-2-2019-g2-liquidacion-de-sueldos/blob/development/img/concepto2.png)



## Software Utilizado:
* Visual Studio Community 2019
* Microsoft .NET framework 4.8
* MySqlConnector 0.61
* NLog 4.6.8