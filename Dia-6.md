A la primera hora hemos estado reflexionando sobre la arquitectura dentro del código ya que un código mal organizado puede producir problemas no deseables y por ejemplo una mala arquitectura en un banco resultaría que a la hora de hacer un bizum a alguien le quite el dinero a otra persona y como el código esta desordenado no se podrá ver el problema hasta que te lo informan y encima averiguar donde esta.
Y esto esta relacionado en las tablas de trabajo ya que la arquitectura en base en Github seria que a la hora de hacer los Projects y los issus ya que una buena arquitectura donde cada equipo hace su parte del trabajo y lo va comunicando en el proyects finalmente todo se pone en común en las reuniones para tomar decisiones o discutir de los cambios.

***

## atributos de una buena arquitectura:

***

actores/roll= cliente , administrador , trabajador.
accion: lo que ha de hacer el programa para el actor.
Diagrama de secuencia (los diagramas de secuencia es una manera visual de las consecuencia de si haces x cosa): el usuario de la a comprar al producto --> el sistema la pregunta por pago, ubicacion, nombre y confirmacion de pago --> llega al sistema de envio --> el envio entra en proceso --> llega al usuario

***



Actores(en flask): registrado,  no registrado,        autentificador       ,     tablon
Acciones(en flask):  postear ,      leer     ,comprobar si esta registrado , reunir todos los posts
Diagrama de secuencia(en flask):el usuario se registra --> el sistema lo registra -->al registrar observa la base de datos --> si hay un usuario igual no lo acepta y  si sí puede registrarse --> puede hacer post --> hace post -->al hacer post entra a la sql -->devulve todos los post --> muestra el tablon con todos los post
