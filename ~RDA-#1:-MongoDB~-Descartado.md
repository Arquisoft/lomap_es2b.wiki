# Título

## Estado
~Aceptado~ Descartado
## Contexto
~Vamos a necesitar utilizar una base de datos para guardar los datos compartidos por todos los usuarios y creemos que nos beneficiará más una base NOSQL.~
Se ha descartado el uso de una base de datos ya que no nos fue necesaria para los requisitos que teníamos.
## Decisión
~Utilizar [MongoDB](https://en.wikipedia.org/wiki/MongoDB)~
Toda la información se guardará en PODs de Solid excepto las imágenes que se guardan en la propia RestAPI.
## Consecuencias
~Las base son más rápidas y eficientes que las bases SQL.~
Al no necesitar otro sitio extra en el que guardar información, la arquitectura de nuestra aplicación será mas sencilla.