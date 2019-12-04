# Grupo G2 Liquidacion de Sueldos - wiki
Documentación del sistema de liquidación de sueldos.
### [Usos de la Aplicación](https://github.com/TallerDeLenguajes1/proyecto-final-taller-2-2019-g2-liquidacion-de-sueldos/wiki/Usos-de-la-aplicaci%C3%B3n)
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


## Software Utilizado:
* Visual Studio Community 2019
* Microsoft .NET framework 4.8
* MySqlConnector 0.61
* NLog 4.6.8
## Links a recursos utilizados
* [Documentación de NLog](https://github.com/nlog/nlog/wiki)
* [Documentació de MySqlConnector](https://dev.mysql.com/doc/connector-odbc/en/connector-odbc-examples-programming-vb-ado.html)
* [Documentación WPF de Microsoft](https://docs.microsoft.com/en-us/dotnet/framework/wpf/getting-started/)
* [Tutorial para exportar a CSV](https://www.youtube.com/watch?v=gAngJNO6qeY)