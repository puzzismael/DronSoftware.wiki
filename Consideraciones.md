* Diagramas
  
  Hemos realizado los siguientes diagramas: Diagramas de casos de uso , Diagramas de diseño ,diagramas de clases...
  Tanto el diagrama de casos de uso , como el de diseño hemos considerado hacerlos para un sistema Spotify Client-Server , 
  aunque hemos decidido(e implementado) una aplicación de escritorio con bases de datos, que simula una plataforma 
  Spotify. El diagrama de clases si refleja el proyecto que hemos realizado.


* Iteraciones
  
  Hemos decidido realizar las siguientes iteraciones.
  Iteración 1. Debe dar soporte a añadir nuevas canciones y álbumes con sus precios correspondientes
  para ser compradas tanto individualmente como en el álbum en el que han sido publicadas.
  Iteración 2. Debe dar soporte para modificar los metadatos de las canciones, así como el precio.
  Iteración 3. Debe dar soporte para eliminar canciones y álbumes.
  Iteración 4. Debe dar soporte para buscar canciones por álbumes, artistas, y/o título.
  Iteración 5. Debe dar soporte a la creación de usuarios de forma automática y manual.
  Iteración 6. Debe dar soporte a la adquisición de productos (álbumes o canciones) por parte de los
  usuarios, manteniendo una lista de quién ha comprado qué, y de permitir los pagos a través de
  cadenas de pago (tipo PayP*l).
  Iteración 7. Debe dar soporte a la eliminación de usuarios.
  Iteración 8. Debe dar soporte al envío de mensajes a los usuarios.
  Iteración 9. Debe permitir gestionar la creación y login de los usuarios.
  Iteración 10. Debe dar soporte a la adquisición de canciones y/o álbumes, lo que implica gestionar también
  los pagos correspondientes.
  Iteración 11. Debe dar soporte a la reproducción de canciones y álbumes, bien en streaming, bien desde
  archivos guardados en el dispositivo cuando éste permita almacenamiento.
  Iteración 12. Debe dar soporte al borrado y modificación de las listas de canciones.


* Modulos.
  
  Hemos decidido implementar los siguientes módulos, para la iteración 1, 2 y 3 hemos usado un solo módulo, ya que 
  aunque se utilizaban interfaces diferentes se compartían las mismas clases de la capa de dominio y persistencia,
  aunque por supuesto se implementaban funcionalidades diferentes.
  Para la iteración 4 solo hemos usado un modulo, ya que esta iteración aunque compartía clases con otras iteraciones,a 
  diferencia de las iteraciones que hemos implementado en un mismo módulo,no se añadía nueva funcionalidad a clases de 
  otras iteraciones y con una importación(una dependencia) , hemos importado lo que necesitábamos de otras iteraciones, 
  manteniendo así separada la funcionalidad(además de subidas a git hub),en este módulo.
  Para la iteración 5 y 7 hemos usado un solo módulo , ya que  compartían clases de dominio y persistencia(por supuesto 
  con diferentes funcionalidades , como hemos reflejado en las subidas a gitHub).
  Para la iteración 6, 8 y 9 hemos usado un solo módulo por cada iteración. Aunque comparte clases con otras iteraciones 
  , les ocurre lo mismo que a la iteración 4.
  Para la iteración 10, 11 y 12 hemos usado un solo módulo ya que por ejemplo comparten la misma interfaz gráfica.
  

* Problemas con Git hub

  Hemos realizado las iteraciones como se refleja en el calendario aunque las subimos a último momento como se puede ver 
  en los commits, debido a un problema con gitHub y eclipse, tambien hemos querido hacer las ramas necesarias pora 
  cada iteración, pero debido a un error de gitHub no hemos podido hacerlo, aunque esa era la idea original, solo hay
  una rama principal. Y hemos realizado el siguiente versionado : 0.1(terminal); 0.2(interfaces); 0.3(Bases de datos).Por 
  supuesto tambien hemos tenido encuenta la correción de errores y la actualización del código para este versionado 
 
 