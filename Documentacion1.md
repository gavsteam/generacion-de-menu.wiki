***
#GENERACION DE MENU
***
##1. INTRODUCCION
>La materia Taller de Base de Datos de la Universidad Adventista de Bolivia se propuso la necesidad elaborar Sistemas de Información para administración de los servicios de la franquicia de comida rápida Pollos Kingdom en su sucursal de la ciudad de Cochabamba. Desde el comienzo  se tuvo la idea clara de que dentro del proyecto se debía incluir todos los aspectos que se verán dentro de la materia durante el semestre aportando así cada grupo un módulo de sistema para la franquicia.

>En el presente proyecto se tomará como caso de estudio el proceso que se realiza para la generación de menús. En la problemática se encuentra la creación de menús de acuerdo al administrador de la empresa Kingdom como así también del cliente que desea variedad y no solo lo que está en el mostrador del restaurant.

>El Equipo de Trabajo “GAVS TEAM”, para elaboración del proyecto, utilizará la Metodología de desarrollo Ágil “SCRUM”, con la que en el menos tiempo posible y la colaboración de todos sus integrantes se entregará un Sistema que le permita tener un mejor control de los Menús a los Administradores de Pollos Kingdom.

.
***
#2. EQUIPO DE TRABAJO
<2.1 DESARROLLADORES: Vivian Paye,Abiagil Quelca,Gabriela Hurtado,Alfredo Paucara

<2.2 SCRUM MASTER:    Gabriela Hurtado

<2.3 PRODUCTOWNER:    Alfredo Paucara 

***
##3. REQUERIMIENTOS
###3.1 HISTORIAS DE USUARIO/CRITERIO DE ACEPTACION
>https://trello.com/b/mZoyOehB/sistema-de-menu-kingdom

###4. DISEÑO
###4.1 DIAGRAMA DE CASOS DE USO
![](https://fbcdn-sphotos-a-a.akamaihd.net/hphotos-ak-xpf1/v/t1.0-9/11168866_10206697345065495_4153599291066284646_n.jpg?oh=6cfc2e441711dee7c8e5028e90372c5b&oe=56CBAF06&__gda__=1452859513_51b3c444dc7850bb029669566e60d26a):

###4.2 DIAGRAMA DE MODELO DE NEGOCIO ALTERNATIVO
![](https://fbcdn-sphotos-b-a.akamaihd.net/hphotos-ak-xft1/v/t1.0-9/11209677_10206461930100268_6287732766202120076_n.jpg?oh=c5a60b60e3aee3a6be787b87618542d1&oe=56F05699&__gda__=1459121515_78e7a53d6360df18ba5ecb839091eb85):

###4.3 DIAGRAMA DE MODELO ENTIDAD RELACION
![](https://fbcdn-sphotos-a-a.akamaihd.net/hphotos-ak-xta1/v/t1.0-9/12096033_10204160246241267_408249321182887559_n.jpg?oh=7869e11c6f0d24cf0f8b8fb5e1c70a9c&oe=5691E025&__gda__=1456231128_125a7897e166b38636baa4a313c56a9f):

###4.4 DISEÑO DE INTERFAZ
###4.4.1 Interfaz de administrador de usuarios
![](https://scontent-mia1-1.xx.fbcdn.net/hphotos-xpf1/v/t1.0-9/12313906_10206943930170171_8595393192476534094_n.jpg?oh=0b9489115f09ebd41bb4f856d0f8394f&oe=56EFA456):
![](https://fbcdn-sphotos-g-a.akamaihd.net/hphotos-ak-xpf1/v/t35.0-12/12290660_10204351280657008_1713318980_o.jpg?oh=bc57516069cd19546ddc3ca74f4342d1&oe=565918CD&__gda__=1448669916_8d883373c9da4439bded899acc24d6eb):
###4.4.2 Interfaz de proveedores
![](https://scontent-mia1-1.xx.fbcdn.net/hphotos-xfp1/v/l/t35.0-12/12315089_10204351283617082_1979818882_o.jpg?oh=b1a7ba472ea66297385d4e786239f373&oe=565A15A7):
###4.4.3 Interfaz mostrar insumos
![](https://fbcdn-sphotos-c-a.akamaihd.net/hphotos-ak-xfa1/v/t35.0-12/12314823_10204351289777236_94215318_o.jpg?oh=0aa38bb849e372f5cee3efca437ecd0f&oe=5659F496&__gda__=1448677429_c86727be0005a421e59ac18cf7bf81ee):
![](https://fbcdn-sphotos-b-a.akamaihd.net/hphotos-ak-xfp1/v/t35.0-12/12315243_10204351292177296_1227345354_o.jpg?oh=550629f6cb6303e3958b7c65ebf2480e&oe=565A314A&__gda__=1448738335_70daa37f4078554adf974906786934f1):
###4.4.4 Interfaz de Generacion de Menu - Almacen 
![](https://fbcdn-sphotos-c-a.akamaihd.net/hphotos-ak-xpt1/v/t35.0-12/12311859_10204351304457603_46425110_o.jpg?oh=f53a51b3c9edab978900e4acb85bd27f&oe=5658F1BA&__gda__=1448675913_d7f9dfa8e83339a55d894deaa81c6ef4):
![](https://fbcdn-sphotos-f-a.akamaihd.net/hphotos-ak-xfp1/v/t35.0-12/12311848_10204351308297699_1337675113_o.jpg?oh=b2ba87dc9485adb42e2f6f7e6e0d4c59&oe=56591682&__gda__=1448745879_4ef87a92509cb9d86421390b5d82408e):
***
#5.  HERRAMIENTAS
###SqlServer2012
>SQL Server es un sistema de gestión de bases de datos relacionales (RDBMS) de Microsoft que está diseñado para el entorno empresarial. SQL Server se ejecuta en T-SQL (Transact -SQL), un conjunto de extensiones de programación de Sybase y Microsoft que añaden varias características a SQL estándar, incluyendo control de transacciones, excepción y manejo de errores, procesamiento fila, así como variables declaradas.

###Visual Studio 2013 (Windows Form).
<Microsoft Visual Studio es un entorno (IDE, por sus siglas en inglés) para sistemas operativos Windows. Soporta múltiples lenguajes de programación tales como C++, C#, Visual Basic .NET, F#, Java, Python, Ruby, PHP; al igual que entornos de desarrollo web como ASP.NET MVC, Django, etc., a lo cual sumarle las nuevas capacidades online bajo Windows Azure en forma del editor Monaco.

###Visual Studio 
<Permite a los desarrolladores crear aplicaciones, sitios y aplicaciones web, así como servicios web en cualquier entorno que soporte la plataforma .NET (a partir de la versión .NET 2002). Así se pueden crear aplicaciones que se comuniquen entre estaciones de trabajo, páginas web, dispositivos móviles, dispositivos embebidos, consolas, etc.

###Embarcadero.
<ER/Studio Data Architect (o EMBARCADERO),es un software de creación de tablas para bases de datos, permite modelar de manera sencilla y amigable las tablas a utilizarse en las diferentes plataformas de bases de datos, también es una herramienta que permite realizar normalizaciones en tablas.

###Trello.
<Trello,es un nuevo sistema creado para facilitar el trabajo y la colaboración entre miembros de un mismo grupo.

<La idea es permitir que cualquier líder vea lo que está haciendo su equipo en un momento determinado, ofreciendo para ello un panel de información bastante completo e intuitivo.

###GitHub.
<GitHub es una forja (plataforma de desarrollo colaborativo) para alojar proyectos utilizando el sistema de control de versiones Git. Utiliza el framework Ruby on Rails por GitHub, Inc. (anteriormente conocida como Logical Awesome). Desde enero de 2010, GitHub opera bajo el nombre de GitHub, Inc. El código se almacena de forma pública, aunque también se puede hacer de forma privada, creando una cuenta de pago.

###Balsamiq Mockups 3
<Balsamiq Mockups es una aplicación desarrollada con Flex y Adobe Air. La idea de ésta herramienta es facilitarnos el trabajo de armado de prototipos de nuestras páginas web (aunque podría usarse también para aplicaciones de escritorio sin mayor problema)

##5.1 REPOSITORIO
>GitHub. Es una plataforma de desarrollo colaborativo de software para alojar proyectos utilizando el sistema de control de versiones Git. Aloja repositorios de código y brinda herramientas muy útiles para el trabajo en equipo, dentro de un proyecto.

###5.1 OTROS