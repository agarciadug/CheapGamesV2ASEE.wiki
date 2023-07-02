# Proyecto ASEE - GB04 - Julio
# Introducción
En el presente texto se documenta el proceso de desarrollo de una aplicación Android como parte del proyecto de la asignatura "Arquitecturas software para entornos empresariales". Se abordarán aspectos como la descripción de la idea, el análisis de requisitos, el diseño de la aplicación, la implementación de la aplicación, los patrones de arquitectura utilizados y las conclusiones del proyecto.

# Descripción de la idea
La aplicación surge de la necesidad de ofrecer a los aficionados a los videojuegos de ordenador una forma de ahorrar dinero al comprar juegos en línea. En la industria del videojuego, existen varias tiendas en línea que permiten adquirir juegos de forma digital, pero los precios pueden variar entre ellas. El objetivo del proyecto es desarrollar una aplicación que permita a los usuarios comparar los precios en tiempo real de sus videojuegos favoritos, para que puedan adquirirlos al precio más conveniente.

## Funcionalidad principal
La funcionalidad principal de la aplicación es proporcionar a los usuarios una colección de precios de videojuegos de ordenador, permitiéndoles comparar y encontrar el mejor precio disponible en el mercado en ese momento. Para lograr esto, la aplicación se integrará con diversas tiendas en línea, obteniendo los precios actualizados de los videojuegos y mostrándolos de manera clara y concisa para facilitar la comparación.

## Público objetivo
El público objetivo del proyecto abarca a todos los entusiastas de los videojuegos de ordenador que deseen maximizar sus ahorros en sus compras. Se enfocará principalmente en personas jóvenes con recursos económicos limitados pero que aún así desean disfrutar de su afición. Específicamente, se dirigirá a usuarios de entre 18 y 27 años, ya que suelen ser aquellos con menos recursos económicos disponibles y que hacen un uso más frecuente de los videojuegos. Al proporcionarles una herramienta para comparar precios, se espera ayudar a este público a encontrar las mejores ofertas y maximizar el valor de sus compras de videojuegos.

# Análisis
La aplicación tendrá una serie de casos de uso estructurales y no estructurales para satisfacer todas las necesidades de nuestros usuarios. A continuación se detallan.

## Casos de uso estructurales
* **Crear usuario**: El usuario se registra en la aplicación con sus datos personales.
* **Añadir valoración**: El usuario podrá añadir una valoración a un videojuego con una puntuación y un comentario sobre el mismo.
* **Añadir amigo**: El usuario podrá agregar a otros usuarios y ver su perfil.
* **Añadir a recomendados**:  El usuario podrá añadir a su lista de recomendados un videojuego para que otros usuarios puedan verlo.
* **Añadir a seguimiento**: El usuario podrá añadir a seguimiento un videojuego y monitorizar su precio.

## Casos de uso no estructurales
* **Detalle usuario**: El usuario podrá ver los detalles en su perfil.
* **Actualizar usuario**: El usuario podrá modificar sus datos personales de su perfil.
* **Borrar usuario**: El usuario podrá eliminar permanentemente su perfil.
* **Borrar amigo**: El usuario podrá eliminar de amigos a cualquier usuario que previamente haya añadido.
* **Comparar precios**: El usuario verá una comparación de precios de las diferentes 
tiendas en la pantalla de detalle de cada videojuego.
* **Borrar valoración**: El usuario podrá eliminar la valoración que hizo sobre un videojuego.
* **Ver lista de recomendados**: El usuario podrá ver tanto su lista de recomendados como la de los usuarios que tiene agregados como amigos.
* **Borrar recomendados**: El usuario podrá eliminar de recomendados los videojuegos que previamente haya añadido a dicha lista.
* **Buscar y listar videojuegos**: El usuario podrá buscar un videojuegos en concreto y se le mostrará los resultados en forma de lista.
* **Eliminar seguimiento**: El usuario podrá dejar de seguir un videojuego que previamente comenzó a seguir.
* **Enviar notificación**: El usuario podrá recibir notificaciones acerca de sus productos en seguimiento.

# Estado del proyecto en la reunión seguimiento y decisiones tomadas

En la reunión de seguimiento, el proyecto no estaba terminado y se tomaron las siguientes decisiones para continuar con su realización. Al ser dos integrantes en el grupo se solicitó reducir el número de casos de uso y tras comentarlo con el profesor algunos de los casos de uso fueron eliminados de la versión final y otros fueron modificados. 
Los casos de uso eliminados fueron:
* Añadir valoración
* Añadir a recomendados
* Actualizar valoración
* Borrar valoración 
* Borrar recomendado
* Enviar notificación
* Ver lista de recomendados

Los casos de uso modificados y añadidos son:
* Buscar videojuego pasará a ser buscar y listar videojuegos
* Se añade comparar precios
* Se añade Ver lista de seguimientos
* Se añade Ir a la oferta

# Estado del proyecto tras la convocatoria de Enero, deficiencias y decisiones tomadas.
Tras la convocatoria de enero el proyecto se consideró suficiente con una calificación de seis puntos pero se detectaron las siguientes deficiencias:

## En el caso de la documentación:
- la documentación está claramente incompleta. No contiene todos los apartados solicitados ni la profundidad prevista.
- la figura de mapa de navegación es incorrecta
- la figura de “diagrama de flujo” no parece reflejar ninguno de los aspectos esperados en la documentación
- no se presentan ni discuten las decisiones de diseño/implementación realizadas
- no se presentan de forma adecuada la aplicación de los patrones de arquitectura ni el proceso de refactorización

## En el caso del proyecto:
- el patrón de navegación usado no se corresponde con las necesidades de la app
- no se ha implementado una pantalla de preferencias usando las clases adecuadas para ello en Android
- la pantalla de ajustes es realmente una pantalla de perfil
- la pantalla de búsqueda se debe implementar con un fragment y no con un activity
- la clase UsuarioGlobal incumple múltiples principios de la POO y Android, debes refactorizala como un singleton con todos sus atributos a privado y crear el objeto dentro del AppContainer.
- revisar el acceso a atributos y métodos de AppContainer
- el código presenta una falta de modularización clara con porciones de código largas que realizan diversas misiones (normalmente en Activities o Fragments)
- no se entregan pruebas de los casos de uso implementados con Android Expresso

Todas esas deficiencias han sido corregidas con el fin de superar el proyecto en esta nueva convocatoria.

# Diseño
## Mapa de navegación
### Lista de pantallas
![image](https://github.com/agarciadug/CheapGamesV2ASEE/assets/94077050/7a803bbf-2e91-495d-9e3d-0d8f21e5e7d0)

![image](https://github.com/agarciadug/CheapGamesV2ASEE/assets/94077050/dc731a6e-5b3d-4b4b-b323-eb2a381d840e)

![image](https://github.com/agarciadug/CheapGamesV2ASEE/assets/94077050/08075e95-314c-4865-96f6-12c05bc4c41e)

![image](https://github.com/agarciadug/CheapGamesV2ASEE/assets/94077050/a26d2dab-8624-4b4d-947f-cb26400a5deb)

Las pantallas que se han diseñado son las siguientes:

- Pantalla inicial: En primer lugar se ha diseñado la pantalla inicial, la cual contendrá dos botones para iniciar sesión en la aplicación y para registrarse en la aplicación.

- Registro: En esta pantalla aparece un formulario para introducir los datos para registrarse en la aplicación.

- Iniciar sesión: En esta pantalla aparece un formulario para introducir los datos para registrarse en la aplicación.

- Pantalla home: En esta pantalla aparece un listado con las ofertas del momento, concretamente son los cinco videojuegos mejor valorados y con más descuento disponibles.

- Búsqueda: En esta pantalla el usuario puede buscar un videojuego introduciendo el título y se muestra un listado con los videojuegos encontrados con el mismo.

- Detalle videojuego: En esta pantalla se muestra los detalles de las ofertas de un determinado videojuego en forma de listado.


### Explicación de los patrones de navegación elegidos
### Diagrama
## Diseño de la IU
### Mockup