## Pablo Jordan

## Historia de Internet

## 06/07/2016

La creación de Internet fue llevada a cabo en colaboración de distintas organizaciones gubernamentales y académicas.
De esta manera se ha generado un medio de comunicación abierto para todas las personas sin importar su ubicación geográfica.

La primera red LOCAL fue constatada entre 4 Universidades llamada ARPANET, en 1969. Hasta convertirse en la red mundial que se conoce hoy en día.

La creación de Internet involucro una  metodología en la que involucraban tecnologías en base a estándares abiertos e interoperables. Los padres de Internet son:
Vint Cerf, Robert Kahn, Paul Baran, Marc Andreessen, Tim Berners-Lee.

La red de telecomunicaciones que se creo fue basada en el modelo de Internet que involucra los siguientes aspectos que deben ser tomados en cuenta por las diversas organizaciones y comunidades para conseguir un desarrollo y evolución: Estándares técnicos abiertos, transparencia, procesos de desarrollo libre de tecnologías y politicas y responsabilidad compartida para las funciones técnicas, de gestión, y administrativas.

El modelo de Internet está basado en un documento publicado en 1969 por la UCLA, lo que sería el denominado RFC 1 - Request For Comments (IETF), dicho documento, del cual a partir se crearía una serie de documentación para la manutención del Internet como tal, mediante documentos TÉCNICOS, el RFC 1 – Host Software (Steve Crocker), no ha sido tan trascendental como tal, sino más bien los documentos posteriores que se desarrollaron para lo que es ahora Internet. Los colegas de Crocker tuvieron una visión para lo que sería la red, no tanto sobre un modelo tecnológico, sino una plataforma, en la cual **ellos sabían que a la larga, llegarían otros pioneros, innovadores, desarrolladores que mejorarían esta plataforma y su potencial**, así pues el modelo de Internet tiene por objetivo ser abierto, otorgar un espacio a la creatividad e imaginación de los futuros diseñadores, aunque para llevar a cabo dicha plataforma, infraestructura que empoderaría a los futuros creadores, se deberían romper ciertos esquemas y ortodoxias.

Para acomodar a tecnologías que aún no habían sido concebidas, se creó una arquitectura de red y principios de diseño como la transparencia de datos end-to-end para la comunicación. Todas las tecnologías excitantes que están siendo creadas en el dia a dia, pueden funcionar de manera adecuada en base a la arquitectura y diseño que se le dio en primera instancia que fue creado hace 4 décadas.

### Principios básicos para comprender el Internet:

**Tecnología:** La investigación necesaria en conmutación de paquetes, el desarrollo de ARPANET, el desarrollo del protocolo para conmutación de paquetes TCP/IP (Transimission Control Protocol / Internet Protocol) y la World Wide Web fueron los pilares fundamentales para la construcción e implementación de una red mundial.

**Gestión:** Fue un pilar para la constitución de la Gobernanza de Internet, el ecosistema de Internet., hasta convertirse en lo que es actualmente.
  
  **Comunidad:** Es el aspecto social que tiene relación con la comunidad, esta involucra a todas las partes que interesadas que formaron Internet.

**Comercialización:** El aspecto comercial es el responsable que la red deje sus labores meramente académicas (para transmitir investigaciones y otros), a tener el gran despliegue mundial que posee actualmente.
Aspectos técnicos de Internet:

Son tres las tecnologías que dieron paso a que Internet pueda crearse:

-	La conmutación de paquetes

-	El protocolo TCP/IP (Transmission Control Protocol / Internet Protocol)

-	La World Wide Web (WWW)

## Conmutación de paquetes:

La conmutación de paquetes consiste en el siguiente proceso:

Este proceso es análogo a los de una línea telefónica, pues para que una computadora pueda mandar datos a otra dentro de una red: el emisor primeramente debe establecer una conexión dentro de un circuito que interconecta a ambas computadoras, una vez establecida la conexión desde el emisor, el receptor debe confirmar esta conexión para establecer el circuito de comunicación entre ambas computadoras, una vez finalizada la transmisión, el emisor debe terminar el circuito. Para  establecer una conexión con otra computadora, deberá realizar el mismo proceso, y establecer un circuito distinto,  el proceso de establecer y liberar distintos circuitos se denomina “conmutación de circuitos”.

Aunque a decir verdad esta conmutación de circuitos resultaba ser muy poca eficiente en términos de velocidad y escalabilidad (la capacidad para un sistema de registros, de poder manejar millones de ellos y responder a cada petición de ellos de manera rápida), además que al conectar computadoras en distintos continentes, la conmutación de circuitos es poco práctica.

La conmutación de paquetes, por otra parte permitió reemplazar el tener que establecer circuitos y terminarlos para tener comunicación entre los computadores.
En 1964, el informático Leonard Kleinrock publicó un libro sobre conmutación de paquetes, como su tesis doctoral en el MIT.

Paralelamente otros personajes estarían trabajando en la conmutación de paquetes: Paul Baran (trabajando en RAND Corporation) y Donald Davies (trabajando en NPL: National Physics Laboratory). Por una casualidad el estudio sobre paquetes siendo realizado en el MIT (Kleinrock), RAND (Baran) y NPL (Davies) se realizó de forma paralela sin tener conocimiento respecto del otro.

La idea compartida, que la comunicación entre ordenadores podía ser descompuesta en paquetes de datos,  daría paso a lo que es Internet.

## Conmutación de paquetes: 
Es un tipo de transmisión de información, en el cual el mensaje se descompone en un conjunto de paquetes, que poseen una dirección específica a la cual deben llegar. La red esta compuesta por las computadores y unos dispositivos llamados “routers” o enrutadores, dicho routers son utilizados para asegurarse que el paquete llegará a su destino de forma óptima (la más rápida posible), el modelo de la conmutación de paquetes se basa en que si existe un error con algún router, para dirigir al paquete a su destino, se hallarán todos los caminos posibles para que el paquete pueda llegar al destino.

Si existe algún error con alguno de los routers, pasará al siguiente hasta encontrar una manera de hallar el destino.
Los paquetes (descompuesto previamente) que componen el mensaje, se vuelve “arman” nuevamente o se componen en el computador del receptor, para que este pueda leer, ver o escuchar el mensaje.

Establecer las conexiones requiere inteligencia en medio de la red (telefónica), sea por parte de un operador humano o un equipo de conmutación digital. En el Internet, esta inteligencia se halla en cada uno de los usuarios, en sus computadoras, donde las comunicaciones entre si viajan de manera dinámica y rápidamente cambiante.

## TCP/IP.

El conjunto de protocolos para el control de transmisión e internet están en base a TCP/IP, es el lenguaje propiamente del Internet, es un estándar abierto, no propietario que conecta a las millones de computadoras actualmente.

Vincet Cerf y Robert Kahn desarrollaron este protocolo entre los años 1973-1974, aunque fue en 1975 que se realizaron los primeros experimentos exitosos, se considera que 1975 es la fecha en la que “nació” Internet, pues desde entonces el TCP/IP  ha sido la base principal para el desarrollo de internet.

El termino Internet fue concebido por primera vez en 1974 mediante el RFC 675, el cual fue el primer RFC en hablar respecto al TCP, escrito por Vinton Cerf, Yogen Dalal y Carl Sunshine, que por ese entonces trabajaban en la Universidad de Stanford, en dicho RFC se establece que el TCP  es un protocolo que permite transportar paquetes sobre diferentes medios físicos, permitiendo así la conexión múltiples de redes independientes entre sí. De ahí viene el término **Inter**connection of **Net**works.

Este fue un avance grandioso pues permitía la independencia de medios físicos: lo cual significaba que se podía establecer un canal de comunicación en base a cables de cobre, fibra óptica o inalámbrica, y este fue el hecho de su gran abarcamiento. También hay que destacar que tuvo un gran éxito debido a que dicho protocolo era de licencia libre o estándar abierto, lo que significaba que nadie debía pagar por usarlo.

La comercialización de routers, equipos de Ethernet de distintas marcas, su compatibilidad con todos los sistemas operativos, y la rigurosa estandarización del TCP/IP, fueron los factores del colosal éxito de Internet.

##World Wide Web (WWW)

Las aplicaciones y directrices básicas para implementar Internet fueron montadas décadas atrás del WWW, aunque aún esa red pertenecía a una comunidad algo pequeña y dedicada mayormente al ámbito académico. 

El desarrollo de HTML (Hyper Text Markup Language) y el protocolo HTTP (HyperText Transfer Protocol) fueron los pilares para la evolución de Internet, sus creados Sir Tom Berners Lee y Robert Cailliau. HTML sería el lenguaje de programación para representar contenido mediante navegadores web, y el protocolo HTTP permitiría la comunicación entre navegadores y servidores web. Todo esto se dio a inicios de 1990, y sentaron bases para la World Wide Web.

El CERN (Organización Europea para la Investigación Nuclear), organización para la cual trabajaba Lee, entregaría en 1993 el software que haría posible la World Wide Web al dominio público. El software “necesario para la operación de un servidor web [ahora estaba] disponible libremente, junto con un navegador básico y una biblioteca de código”.
Ese mismo año el Centro Nacional para Aplicaciones de Supercomputación de Illinois, crearon la versión 1.0 de Mosaic, el navegador al cual se le atribuye la popularización de la World Wide Web. Ya que poseía una interfaz innovadora y fácil de representar código HTML, la introducción de animaciones e imágenes, hicieron que Internet sea un ambiente muchísimo más amigable. 

En pocos años se crearon muchas paginas web, se desarrollaron nuevos navegadores y comenzó la revolución de la WWW, y el tráfico de información se volvió enorme.

##Comercialización de Internet 

ARPANET fue el estudio original que llevo a la construcción de Internet, financiados por el Departamento de Defensa de Estados Unidos (DoD).

La primera computadora que se conecto a la red fue en la Universidad de California en Los Angeles, luego se sumaron Stanford, Santa Barbara y Utah. Durante los posteriores 10 años se expandio esta red de manera academica sin tomar, tanto en cuenta la parte comercial. El protocolo TCP/IP fue probado sobre ARPANET y se convirtió en su protocolo por defecto en 1983, el mismo año Paul Mockapetris trabajaba en el Sistema de Nombres de Dominio (DNS).

Poco a poco otras organizaciones prestarían mas atención al uso de una red y de Internet, por lo que la NSF (Fundación Nacional para la Ciencia de Estados Unidos), mandaría el encargo de construir NSFNET, sistema que sustituirá a ARPANET, ARPANET dejo de funcionar en 1990. Paralelamente se desarrollaban otras redes regionales en los distintos continentes.

Varias de estas redes regionales se volvieron en líderes para la comunicación en sus respectivos países/regiones y aportaron de gran magnitud al desenvolvimiento global de Internet.

El desenvolvimiento de NSFNET fue conectándose mayormente con redes comerciales, fue cuando la NFS se dio cuenta que sería el sector privado el que impulsaría lo que es, ahora Internet.

Debido a la gran demanda del sector privado, la NSFNET tuvo que otorgar la red y varias funcionalidades como en DNS al sector privado estadounidense. En 1991 se creó la ley de Ley de computación y comunicaciones de alto rendimiento, que sento las bases para la Infraestructura Nacional de Información (NII) en la administración de Bill Clinton en 
1993.

**El NII es fundamental, pues es una propuesta de un despliegue, por parte del gobierno estadounidense, para promover y proveer el acceso de información, tecnología, educación, y mejoras en los negocios, de manera “razonable” en términos de costos, en la que la ubicación geográfica no sea un obstáculo para que distintos estudiantes accedan a estudios en otras áreas del país, de esta manera se fortalecerá la economía del país, dará mayor oportunidad de empleo para sus habitantes, pues se concibió el impacto que tendría y que (en ese momento) estaba sucediendo en los Estados Unidos. Para este despliegue se tenía como actor principal al sector privado, mediante esta iniciativa se involucraba al Gobierno, y a cualquier otro actor interesado en el tema, de una “red de redes” que proveería grandes beneficios para el país.**

Hubo ciertas tensiones por parte de la comunidad académica, y en el sector comercial.

A pesar de los objetivos definidos en el NII, la NSF convoco presentación de propuestas para la comercialización de Internet:, entre ellas 

* Despliegue de puntos de acceso a la red (NAP)
* Interconexión de redes comerciales
* Gestión del DNS (Sistema de Nombres de Dominio)
* Provisión de servicios de información

La estructura de estos acuerdos serian fundamentales para la Gobernanza de Internet, especialmente el DNS.

**NAP (Network Access Point):** Fueron estaciones, de comunicación de datos, con los cuales los ISP (Proveedor de Servicio de Internet) intercambiaban tráfico, reemplazando así a la NSFNET. Las NAP evolucionaron y actualmente son los denominados IXP (Internet Exchange Point), que forman una gran parte de la infraestructura global de Internet.
 
Las NAP empezaron como un estudio académico patrocinado por el gobierno, sector privado para formar una red de redes. Los últimos obstáculos para transferencia de datos masivos seria en 1995, año que la NSFNET daría por finalizado su servicio como backbone de Internet y dejo de dar el servicio.
Gestión de Internet

Uno de los aspectos más importantes de Internet, fue su manera de organización, de “gobernar” **ya que rompía con los esquemas de la política actual**, por ejemplo en 1986 se creó el IETF (Internet Engineering Task Force), que actuaría como organización sin fines de lucro y de voluntariado para crear nuevos protocolos y establecer estándares para Internet de manera técnica. 

Esto genero un nuevo marco de trabajo para la política actual en aquel entonces, pues surgiría una nueva manera de gobernanza que podría ser tomada como modelo, para el futuro.

En la Declaracion de la independencia del ciberespacio de John Perry Barlow se habla sobre: **rechazo el control gubernamental sobre Internet afirmo que las comunidades electrónicas estaban formando su propio contrato social**, su manera de gobernar, fue esta iniciativa la que promovio las bases para la gobernanza de internet, además que se inspiro en el modelo de la red y del protocolo TCP/IP, el cual permitia generar comunicación dentro de esa red, mediante el acceso a una computadora, evitando barreras tradicionales. 

Aunque el discurso sobre la gobernanza de internet cambiaría mucho luego, en la que sería un medio de interacción para las partes interesadas (stakeholders), y **aun no se ha llegado al acuerdo de un modelo de gobernanza optimo, por lo que sigue en debate**.

## Nombres y números de dominio 

Unos de los problemas latentes de la gobernanza de internet es la designación de nombres de dominio y direcciones IP de los usuarios. A un principio esta tarea fue dirigida por una sola persona: Jon Postel, quien en 1981 estuvo a cargo de asignar un nombre y número de dominio a los que deseen conectarse a la red, de hecho sería el primer empleado de lo que se conoce actualmente como la IANA (Internet Assigned Numbers Authority), la IANA se ocupa de la coordinación global de direcciones IP. Es decir Jon Postel estaba a cargo de gestionar apropiadamente todas las solicitudes para nombres de dominio (de todo nivel).

La manera en la que se gestionaba dicho sistema era dictado por sus creadores, al tomar en cuenta a distintos actores, se cuestionó el modelo actual.

Se incorporaron nuevos actores con distintos intereses, por lo que se generó una gestión/gobernanza de Internet, que empezó a implicar a nuevas culturas y puntos de vista profesionales. La toma de decisiones impulsada por la comunidad inicial de Internet carecia de formalidades necesarias para involucrar a nuevos actores. El punto de mayor tensión por los nombres y números de dominio tuvo inicio a principios de los 90’s cuando la NSF firmo un acuerdo con una empresa privada NSI (Network Solutions) para brindar servicios mediante NSFNET.

## DNS

El Sistema de Nombres de Dominio, utiliza un dominio,  por ejemplo: www.raspberrypi.com, y lo convierte en una dirección IP (que es la dirección que utiliza el computador en la red como identificador único, dentro de esta), mediante el DNS se permite al usuario que se conecte o acceda a un servicio remoto utilizando un nombre de dominio, y no así una dirección IP, pues una dirección IP es más difícil de entender y recordar, pues una dirección IPv4 luce así: 169.254.107.137. Por el lado inverso el rDNS, es el servicio que convierte una dirección IP a un dominio. 
Fue desarrollado por Paul Mockapetris en la Universidad del Sur de California, la estructura del DNS tiene tres aspectos fundamentales:

* El espacio de nombres de dominio, es un espacio estructurado en forma de “árbol”.
* Los servidores de nombres, tienen la información sobre los dominios y su estructura arbolada.
* Los programas que extraen información de ciertos servidores, en respuesta de las solicitudes del usuario.

En 1992 la NSF otorgo a Network Solutions, Inc, un contrato para registrar/gestionar todos los dominios de nivel superior TLD’s (Top Level Domain), como lo es: .org, .com, .net. En 1995 la NSF autorizo a la NSI que cobrará por el registro de nombre de dominio. Esta iniciativa puso en alerta a la comunidad de Internet, con respecto a una monopolización y monetización del DNS. Como solución se creó la ICANN (Corporacion para la Asignación de Números y Nombres) en Internet en 1998. 

En un principio el gobierno de Estados Unidos se mantuvo al margen del tema, pero con los modelos de gobernanza propuestos, infraestructura y DNS, el gobierno tuvo que dar un paso al frente para hacerse cargo de estos problemas. El resultado fue la declaración de política por parte de la NTIA (Administración Nacional de Telecomunicaciones e Información), respecto a la gestión de los nombres y números de dominio, gracias a esto se dio paso a la creación de ICANN, dado que la NTIA destacaba la necesidad de mayor estabilidad para la gestión del DNS, este documento contiene los principios fundamentales para la gestión del DNS: 

* Estabilidad
* Competencia
* Coordinacion privada, de abajo hacia arriba
* Representación

**En 1998 la NTIA contrato a la ICANN para que realizará las funciones de la IANA.**

## El papel de la comunidad técnica

En el inicio de Internet, la red de redes fue gestionada y desarrollada por un conjunto de colegas asociados a Universidades estadounidenses, que compartían una misma idea, y establecieron el modelo de internet, refiriéndose al libre acceso de información, estándares abiertos y oposición a algun tipo de regulación por parte del gobierno.
Las distintas organizaciones ligadas a lo que se ha llamado la comunidad técnica, se pueden mencionar a los siguientes:

* Internet Society (ISOC)
* IAB (Consejo de Arquitectura de Internet)
* IETF (Fuerza de Trabajo en Ingeniería de Internet)
* W3C (Consorcio de la World Wide Web)
* ICANN (La Corporación para la Asignación de Números y Nombres en Internet)
* Los registros regionales de Internet (RIR), incluidos AFRINIC, APNIC, ARIN, LACNIC y RIPE NCC

