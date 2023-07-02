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

- Detalle videojuego: En esta pantalla se muestra los detalles de las ofertas de un determinado videojuego en forma de listado. Además de un botón para añadir o quitar de seguimiento.

- Seguimiento: En esta pantalla se muestra un listado de aquellos videojuegos que el usuario ha añadido a seguimiento.

- Editar perfil: En esta pantalla el usuario puede editar los datos que introdujo al registrarse así como cerrar sesión y borrar su cuenta.

- Preferencias: En esta pantalla se editan parámetros como el tema de la aplicación.

- Redirección web: Al pulsar en una oferta, el usuario navegará a internet mediante un navegador a la web oficial de la tienda.

### Explicación de los patrones de navegación elegidos

En la aplicación desarrollada se han incluido 2 patrones de navegación diferentes.

Se ha utilizado _Bottom Navigation_ ya que mediante cuatro botones en la parte inferior de la aplicación se puede navegar a cualquier parte de la misma. Navegación en listas, se ha incluido ya que es el más adecuado para gestionar listas de elementos relacionados.

El _Bottom Navigation_ se justifica porque se desea conseguir una navegación rápida y directa entre las diferentes vistas, en versiones anteriores del proyecto, se utilizaba _Navigation Drawer_ pero el número de elementos era muy corto para la implementación del mismo por eso en el _Bottom Navigatio_n con únicamente cuatro apartados (Home, Seguimiento, Editar usuario y Preferencias) se puede navegar con facilidad a cualquier apartado de la aplicación.

El de Listas se justifica porque las pantallas están relacionadas por colección y porque el uso de listas de desplazamiento vertical es el tipo más sencillo de interfaz. En la aplicación se encuentra la lista de videojuegos, y si se selecciona un videojuego concreto se podrá acceder a la lista de ofertas de ese videojuego. Además se utiliza este patrón en la home y lista de seguimiento.

También comentar que incluye botón atrás para volver del detalle de un videojuego.
 
### Diagrama

El flujo de navegación se desarrollará de la siguiente forma:

Se comienza en la pantalla de inicio, donde aparecen dos botones, uno para iniciar sesión y otro para registrarse en la aplicaión.

Si navega hacia registrarse, el usuario puede introducir los datos para registrase en la aplicación. Si navega hacia iniciar sesión, el usuario puede iniciar sesión en la aplicación utilizando sus datos de registro.

Una vez se inicie sesión se accederá a la pantalla home donde se le muestran las ofertas destacadas. Desde ahí podrá navegar a las siguientes pantallas: 

- Búsqueda de videojuego: desde la lupa que hay en la parte superior derecha de la pantalla. Al buscar un videojuego le aparece un listado con los resultados y si selecciona alguno de ellos navegará a los detalles del videojuego mostrando su lista de ofertas y el botón seguimiento. Si navega ha una oferta se le redireccionará a la tienda donde puede comprar el videojuego.
- Listado de seguimiento: desde el segundo apartado del _Bottom Navigation_.
- Editar perfil: desde el tercer apartado del _Bottom Navigation_.
- Preferencias: desde el cuarto apartado del _Bottom Navigation_.

Se puede observar el diagrama con los patrones de navegación en la siguiente imagen:

![Diagrama drawio](https://github.com/agarciadug/CheapGamesV2ASEE/assets/94077050/236a3340-1a2a-4d9f-a53f-b2f430381ad7)

## Diseño de la IU
### Mockup
![Mockup](https://github.com/agarciadug/CheapGamesV2ASEE/assets/94077050/3423e7ce-621c-4f49-9654-c33cf229ee99)

# Implementación
## Funcionamiento de la aplicación
1. Registro e inicio de sesión:
> * Los usuarios pueden crear una cuenta en la aplicación proporcionando su nombre de usuario, correo electrónico y contraseña.
> * Los usuarios pueden iniciar sesión en la aplicación utilizando las credenciales de registro previas.

2. Modificación de datos personales:
> * Los usuarios tienen la posibilidad de actualizar sus datos personales desde la pestaña "Ajustes" en el menú inferior.

3. Cierre de sesión y eliminación de cuenta:
> * Los usuarios pueden cerrar sesión en la aplicación desde la pestaña "Ajustes" en el menú inferior.
> * También tienen la opción de eliminar permanentemente su cuenta desde la misma ubicación.

4. Exploración de videojuegos:
> * En la pantalla de inicio, los usuarios pueden encontrar un listado de videojuegos con las mejores ofertas disponibles.

5. Búsqueda de videojuegos:
> * Los usuarios pueden buscar videojuegos utilizando el icono de lupa en la esquina superior derecha de la pantalla.
> * Los resultados de la búsqueda se presentan en forma de lista.

6. Detalle del videojuego:
> * Al seleccionar un videojuego de la lista de búsqueda, los usuarios pueden acceder a una pantalla con información detallada sobre el juego.

7. Ofertas y tiendas:
> * Desde la pantalla de detalle del videojuego, los usuarios pueden ver las ofertas disponibles para ese juego en particular.
> * Tienen la opción de navegar a la tienda correspondiente utilizando un navegador integrado en la aplicación.

8. Seguimiento de videojuegos:
> * Los usuarios pueden seguir o dejar de seguir un videojuego según sus preferencias.
> * Pueden acceder al listado de juegos que están siguiendo desde la pestaña "Seguimiento" en el menú inferior.

9. Preferencias y tema oscuro:
> * Los usuarios pueden personalizar su experiencia cambiando las preferencias de la aplicación.
> * Una de las opciones disponibles es cambiar el tema de la aplicación al modo oscuro.

## CheapShark API

La API de CheapShark ha sido la fuente de datos remoto de la aplicación, ha sido utilizada para obtener información de videojuegos, precios y ofertas en tiempo real. La integración con esta API ha permitido implementar funcionalidades como la búsqueda de videojuegos, el seguimiento de juegos, la visualización de detalles y ofertas, así como la navegación a las tiendas para realizar compras. Esta integración ha enriquecido la experiencia del usuario al proporcionarle datos actualizados y relevantes sobre videojuegos y precios.

## Implementación de cada módulo

![image](https://github.com/agarciadug/CheapGamesV2ASEE/assets/94077050/9febd50c-8aec-459a-89c7-74f8a18d8d53)

* `MainActivityButtons` es una subclase de `AppCompatActivity` que implementa la lógica principal de la actividad principal de la aplicación. Se encarga de gestionar la barra de navegación inferior, cargar fragmentos en el contenedor, manejar eventos de selección de elementos del menú y configurar el modo claro/oscuro de la aplicación.

* `MyApplication` es una subclase de `Application` que representa la clase de aplicación personalizada de la aplicación Android. En esta clase se crea una instancia de `AppContainer`, que se utiliza para mantener y administrar las dependencias de la aplicación. El método `onCreate` se sobrescribe para inicializar el `AppContainer` y asignarlo a la variable `appContainer`.

* `InjectorUtils` proporciona métodos estáticos para inyectar dependencias en la aplicación, incluyendo la obtención de instancias de repositorios y factories para los diferentes componentes de la aplicación.

* `AppContainer` es una clase que proporciona una instancia centralizada de varios componentes necesarios para la aplicación, como la base de datos, las fuentes de datos de red y los repositorios. Además, también contiene instancias de factories y otros componentes relacionados con la vista de la aplicación, como ViewModels. También incluye una instancia de la clase `UsuarioGlobal`, que representa un usuario global en la aplicación.

* `AppExecutors` es una clase que proporciona instancias de ejecutores para hilos de disco, red y el hilo principal de la interfaz de usuario. Se implementa como un Singleton y utiliza ejecutores predefinidos de `java.util.concurrent.Executors` y un `MainThreadExecutor` personalizado para ejecutar comandos en el hilo principal.

### Fragments y activities

* `HomeFragment` es un fragmento que se muestra en la pantalla de inicio de la aplicación. Contiene una lista de las mejores ofertas de videojuegos y se encarga de mostrarlas en un RecyclerView. Utiliza un adaptador llamado `DealAdapter` para mostrar los elementos de la lista y se comunica con el repositorio de `BestDealsRepository` para obtener los datos de las mejores ofertas. El fragmento también utiliza un ViewModel llamado `HomeFragmentViewModel` para gestionar la lógica y la obtención de datos. Además, define un método `showBestDataView()` para mostrar la lista de ofertas cuando hay datos disponibles.

* `AjustesFragment` es un fragmento de la interfaz de usuario que muestra la configuración de ajustes de usuario. Incluye la edición del nombre de usuario, email y contraseña, así como opciones para aplicar los cambios, cerrar sesión y eliminar la cuenta de usuario. Utiliza la clase `AppExecutors` para ejecutar operaciones en segundo plano en el hilo de disco.

* `SettingsFragment` es un fragmento de la interfaz de usuario que muestra la configuración de ajustes de la aplicación. Incluye una preferencia de cambio de tema (modo oscuro) que se actualiza cuando el usuario cambia su estado. Utiliza la clase `AppCompatDelegate` para establecer el modo oscuro en toda la aplicación y se comunica con la actividad `MainActivityButtons` para aplicar los cambios visuales correspondientes. También utiliza `SharedPreferences` para almacenar el estado del modo oscuro y mantenerlo persistente.

* `DetailVideogameActivity` es una actividad que muestra los detalles de un videojuego específico, incluyendo su imagen, título y una lista de ofertas relacionadas. También permite al usuario realizar un seguimiento del videojuego o dejar de seguirlo, según su estado actual. Utiliza adaptadores y un RecyclerView para mostrar la lista de ofertas y se comunica con la base de datos a través de la clase `CheapGamesDB`. Además, se encarga de cargar los datos del videojuego desde la intención y configurar la interfaz de usuario correspondiente.

* `SearchVideogameFragment` es un fragmento que permite a los usuarios buscar videojuegos y muestra los resultados en un `RecyclerView` utilizando el adaptador `VideogameAdapter`. Se utiliza un `SearchView` para capturar las consultas de búsqueda y actualizar los resultados en tiempo real.

* `TracingFragment` es un fragmento que muestra una lista de seguimiento de videojuegos. Utiliza un `RecyclerView` con un adaptador personalizado llamado `TracingAdapter` para mostrar los videojuegos en seguimiento. Los datos se obtienen de la base de datos local y se cargan en segundo plano utilizando la clase `AppExecutors`. Una vez que se obtienen los datos, se actualiza el `RecyclerView` con los videojuegos obtenidos.

### Base de datos local (RoomDB)

* `CheapGamesDB` es una clase de base de datos de Room, contiene tablas para los modelos `Usuario`, `ListaSeguimiento`, `Videogame`, `VideogameDeal` y `VideogameBest`. Utiliza el patrón Singleton y el método `getInstance()` para obtener la instancia de la base de datos. Proporciona métodos abstractos para acceder a los DAO correspondientes.

* `ListaSeguimientoDao` es una interfaz de acceso a datos (DAO) de Room que proporciona métodos para insertar, obtener y eliminar seguimientos de la tabla "seguimiento". Incluye métodos como `insertarSeguimiento()`, `obtenerSeguimientos()`, `obtenerSeguido()` y `borrarSeguimiento()`, que realizan operaciones de inserción, consulta y eliminación en la base de datos.

* `UsuarioDao` es una interfaz de acceso a datos (DAO) de Room que proporciona métodos para registrar usuarios, realizar inicio de sesión, actualizar y eliminar usuarios en la tabla "usuario". Incluye métodos como `registerUser()`, `login()`, `update()` y `delete()`, que realizan operaciones de inserción, consulta, actualización y eliminación en la base de datos. Estos métodos interactúan con la entidad `Usuario`.

* `VideogameBestDao` es una interfaz de acceso a datos (DAO) de Room que proporciona métodos para interactuar con la tabla "videogameBest" en la base de datos. Incluye métodos como `bulkInsert()`, `getVideogamesBest()`, `getNumberVideogameBest()` y `deleteVideogamesBest()`. Estos métodos permiten insertar en masa los datos de los videojuegos mejor valorados, obtener una lista de los videojuegos mejor valorados como LiveData, obtener el número de videojuegos mejor valorados en la base de datos y eliminar los videojuegos mejor valorados de la tabla.

* `VideogameDao` es una interfaz de acceso a datos (DAO) de Room que proporciona métodos para interactuar con la tabla "videogame" en la base de datos. Incluye métodos como `bulkInsert()`, `getVideogamesByTitle()`, `getNumberVideogamesByTitle()` y `deleteVideogamesByTitle()`. Estos métodos permiten insertar en masa los datos de los videojuegos, obtener una lista de videojuegos por título como LiveData, obtener el número de videojuegos por título en la base de datos y eliminar los videojuegos por título de la tabla.

* `VideogameDealDao` es una interfaz de acceso a datos (DAO) de Room que proporciona métodos para interactuar con la tabla "videogameDeal" en la base de datos. Incluye métodos como `bulkInsert()`, `getVideogameDealByID()`, `getNumberVideogameDealByID()` y `deleteVideogameDealByID()`. Estos métodos permiten insertar en masa los datos de las ofertas de videojuegos, obtener una lista de ofertas de videojuegos por ID del juego como LiveData, obtener el número de ofertas de videojuegos por ID del juego en la base de datos y eliminar las ofertas de videojuegos por ID del juego de la tabla.

### Modelo de datos

* La clase `Videogame` es un modelo de datos utilizado en la aplicación. Esta clase representa un videojuego y tiene los siguientes atributos: `gameID`, `steamAppID`, `cheapest`, `cheapestDealID`, `external` y `thumb`. Estos atributos representan diferentes detalles del videojuego, como su ID, el ID de la aplicación en Steam, el precio más barato, el ID de la oferta más barata, la URL externa y la URL de la imagen en miniatura. La clase también implementa la interfaz `Parcelable` para permitir la transferencia de instancias de `Videogame` entre componentes de la aplicación.

* La clase `Deal` es otro modelo de datos utilizado en la aplicación. Esta clase representa una oferta de videojuego y tiene los siguientes atributos: `title`, `gameID`, `storeID`, `dealID`, `price`, `salePrice`, `retailPrice`, `savings` y `thumb`. Estos atributos representan diferentes detalles de la oferta, como el título, el ID del juego, el ID de la tienda, el ID de la oferta, el precio, el precio de venta, el precio minorista, los ahorros y la URL de la imagen en miniatura. La clase también implementa la interfaz `Parcelable` para permitir la transferencia de instancias de `Deal` entre componentes de la aplicación.

## Decisiones de diseño/implementación

Se ha optado por optar como fuente de datos remota la API de CheapShark ya que provee de forma gratuita gran cantidad de datos acerca de los videojuegos así como sus ofertas de las diferentes tiendas.

Se he optado por optar como fuente de datos local RoomDB ya que como hemos visto en clase simplifica considerablemente el proceso de trabajar con bases de datos en Android proporcionando una capa de abstracción con SQLite y soporta LiveData.

Se ha decidido que finalmente para acceder a la aplicación el usuario tenga que registrarse obligatoriamente ya que si no lo hacia las funcionalidades ofrecidas eran muy excasas.

Para conservar el tema de la aplicación, es decir, si es modo oscuro o claro se han utilizado las preferencias de android ya que es una forma fácil de mantener la configuración cuando la aplicación no se usa.

Como se ha comentado anteriormente el patrón más adecuado para cumplir las necesidades de la aplicación es el patrón _Bottom Navigation_ ya que el numero de pantallas es pequeño y así se dota a la aplicación de más simplicidad y rapidez de acceso desde cualquier pantalla. 

## Listado de las pruebas implementadas

Se han realizado pruebas utilizando Espresso y la función "Record Espresso Test" de Android Studio. Estas pruebas verifican la funcionalidad de la interfaz de usuario de la aplicación de manera automatizada. Espresso nos permite interactuar con los elementos de la interfaz, como botones y campos de texto, mientras que "Record Espresso Test" facilita la creación de las pruebas al generar automáticamente el código necesario. Esta combinación ha agilizado el proceso de pruebas.

![image](https://github.com/agarciadug/CheapGamesV2ASEE/assets/94077050/15cbef66-9d7b-4502-a230-0067d0db6529)

Si se ejecutan todos los test se puede exportar los resultados como HTML siendo este el resultado:

![Pruebas](https://github.com/agarciadug/CheapGamesV2ASEE/assets/94077050/f3b86451-ae7b-4211-9b82-694cdc6ee92c)

# Implementación de patrones arquitectónicos y diagrama de componentes

## Patrones de diseño

###  Patrón Model-View-ViewModel (MVVM)

Para que la vista mantenga los datos correctamente en todo momento y sobrevivan a los cambios en el ciclo de vida de los componentes se han creado ViewModels. Para poder generar estos ViewModels, se ha creado una clase que implementa el patrón factory. Esta clase devuelve un ViewModel diferente dependiendo de cuál necesite cada elemento de la vista.

Los diferentes ViewModels implementados son los siguientes:

* DetailVideogameActivityViewModel: Esta clase implementa el patrón ViewModel en la arquitectura de Android, proporcionando una capa de abstracción entre la interfaz de usuario y los datos. Utiliza un repositorio de ofertas (DealRepository) para obtener y gestionar los datos relacionados con los videojuegos y las ofertas. Además, expone una LiveData<List<VideogameDeal>> que contiene las ofertas de videojuegos actuales, permitiendo a la interfaz de usuario observar y actualizar los cambios en tiempo real.

* HomeFragmentViewModel: Esta clase implementa el patrón ViewModel en la arquitectura de Android y se utiliza en el fragmento de inicio (HomeFragment). Utiliza un repositorio de las mejores ofertas (BestDealsRepository) para obtener y gestionar los datos relacionados con los videojuegos y las mejores ofertas. Exponen una LiveData<List<VideogameBest>> que contiene los videojuegos con las mejores ofertas actuales, permitiendo a la interfaz de usuario observar y actualizar los cambios en tiempo real. Además, proporciona un método onRefresh() para actualizar los datos y obtener las últimas ofertas disponibles.

* SearchVideogameFragmentViewModel: Esta clase implementa el patrón ViewModel en la arquitectura de Android y se utiliza en el fragmento de búsqueda (SearchVideogameFragment). Utiliza un repositorio de videojuegos (VideogameRepository) para obtener y gestionar los datos relacionados con los videojuegos y realizar búsquedas. Exponen una LiveData<List<Videogame>> que contiene los videojuegos coincidentes con el título de búsqueda actual, lo que permite a la interfaz de usuario observar y actualizar los cambios en tiempo real. Además, proporciona métodos para establecer el título de búsqueda, actualizar los datos y obtener los últimos resultados de búsqueda disponibles.

### Patrón Repository

* VideogameRepository: Esta clase es el repositorio de datos de videojuegos. Implementa el patrón Singleton y se encarga de gestionar los datos relacionados con los videojuegos. Utiliza una instancia de VideogameDao para acceder a la base de datos local y VideogameNetworkDataSource para obtener los datos desde la red.

El repositorio expone métodos para establecer el título del videojuego, buscar y obtener los videojuegos actuales. También realiza operaciones de base de datos como la inserción y eliminación de videojuegos.

El repositorio se encarga de sincronizar los datos de la red con la base de datos local y garantiza que se actualicen los datos en tiempo real mediante el uso de LiveData. Además, implementa una lógica para determinar si es necesario realizar una nueva solicitud de datos en función del tiempo transcurrido desde la última actualización y la disponibilidad de datos en la base de datos local.

* DealRepository:Esta clase es el repositorio de datos de ofertas de videojuegos. Implementa el patrón Singleton y se encarga de gestionar los datos relacionados con las ofertas de videojuegos. Utiliza una instancia de `VideogameDealDao` para acceder a la base de datos local y `VideogameDetailNetworkDataSource` para obtener los datos desde la red.

El repositorio expone métodos para establecer el ID del videojuego, buscar y obtener las ofertas de videojuegos actuales. También realiza operaciones de base de datos como la inserción y eliminación de ofertas de videojuegos.

El repositorio se encarga de sincronizar los datos de la red con la base de datos local y garantiza que se actualicen los datos en tiempo real mediante el uso de `LiveData`. Además, implementa una lógica para determinar si es necesario realizar una nueva solicitud de datos en función del tiempo transcurrido desde la última actualización y la disponibilidad de datos en la base de datos local.

* BestDealsRepository: Esta clase es el repositorio de datos de las mejores ofertas de videojuegos. Al igual que los otros repositorios, implementa el patrón Singleton y se encarga de gestionar los datos relacionados con las mejores ofertas de videojuegos. Utiliza una instancia de `VideogameBestDao` para acceder a la base de datos local y `VideogameBestNetworkDataSource` para obtener los datos desde la red.

El repositorio expone métodos para obtener las mejores ofertas de videojuegos actuales y realizar una nueva solicitud de datos desde la red. También realiza operaciones de base de datos como la inserción y eliminación de las mejores ofertas de videojuegos.

El repositorio se encarga de sincronizar los datos de la red con la base de datos local y garantiza que se actualicen los datos en tiempo real mediante el uso de `LiveData`. Además, implementa una lógica para determinar si es necesario realizar una nueva solicitud de datos en función del tiempo transcurrido desde la última actualización y la disponibilidad de datos en la base de datos local.

### Patrón Singleton

En esta aplicación, se utiliza el patrón Singleton en los repositorios para garantizar que solo exista una instancia del repositorio en toda la aplicación y proporcionar un punto centralizado de acceso a los datos.

En cada repositorio (VideogameRepository, DealRepository y BestDealsRepository), se implementa un método estático llamado getInstance que devuelve la instancia del repositorio. Este método sigue el patrón Singleton y asegura que solo se cree una instancia del repositorio.

Además el patrón singleton tambien se utiliza para la clase usuario globan donde se almacena el usuario que inicia sesión en la aplicación.

En el método getInstance, se verifica si la instancia sInstance ya ha sido creada. Si es nula, se crea una nueva instancia del repositorio utilizando el constructor privado y se asigna a sInstance. Si ya existe una instancia, simplemente se devuelve la instancia existente.

Al utilizar el patrón Singleton, se garantiza que todas las partes de la aplicación accedan a la misma instancia del repositorio, lo que evita la creación de múltiples instancias innecesarias y permite compartir los mismos datos y estado en toda la aplicación. Esto es especialmente útil cuando se trabaja con datos persistentes o cuando se necesita mantener la coherencia de los datos en diferentes partes del código.

### Patrón Factory

El patrón Factory se utiliza en la aplicación para crear instancias de los ViewModel necesarios en las diferentes partes de la interfaz de usuario.

En lugar de crear directamente los ViewModel utilizando su constructor, se utiliza una clase de fábrica, como DetailVideogameViewModelFactory, que implementa el método create de la interfaz ViewModelProvider.Factory. Este método se encarga de crear y devolver una nueva instancia del ViewModel solicitado.

El patrón Factory se utiliza en la aplicación para crear instancias de los ViewModel de manera centralizada y flexible. Proporciona una separación entre la creación de objetos y su uso, lo que facilita el mantenimiento y la adaptación de la creación de objetos en el futuro.

### Patrón observer

El patrón Observer se utiliza en la aplicación para establecer una comunicación entre los componentes de la interfaz de usuario y los datos subyacentes, como la base de datos o los servicios web. 

En el contexto de la aplicación, se utilizan objetos LiveData para implementar el patrón Observer. Un objeto LiveData es un contenedor de datos observable que puede ser observado por uno o varios componentes, como actividades o fragmentos. Cuando los datos dentro del objeto LiveData cambian, se notifica a los componentes observadores para que puedan actualizar su interfaz de usuario.

A continuación, se explica cómo se utiliza el patrón Observer en la aplicación:

1. Creación de LiveData: Los datos que se desean observar se encapsulan dentro de objetos LiveData. Por ejemplo, en la clase `DealRepository`, se crean LiveData para representar los repositorios y las ofertas de videojuegos.

2. Observación de LiveData: Los componentes de la interfaz de usuario, como las actividades o los fragmentos, se suscriben a los objetos LiveData mediante el método `observe()`. Esto permite que los componentes reciban actualizaciones cuando los datos cambian. Por ejemplo, en la clase `DealViewModel`, se observa el LiveData correspondiente a los repositorios y las ofertas de videojuegos.

3. Actualización de los datos: Cuando los datos dentro de los objetos LiveData cambian, se notifica automáticamente a los componentes observadores. Esto se realiza mediante el método `setValue()` o `postValue()`. Por ejemplo, en la clase `DealRepository`, se actualizan los datos en la base de datos y se notifica a los observadores a través del objeto LiveData.

4. Actualización de la interfaz de usuario: Cuando se reciben las actualizaciones de los datos, los componentes observadores pueden actualizar su interfaz de usuario en consecuencia. Por ejemplo, en las clase `BestDealsFragment`, se actualiza las lista de videojuegos y ofertas en respuesta a las actualizaciones de los LiveData correspondientes.

## Diagrama de componentes de la refactorización

![Diagrama_de_componentes drawio](https://github.com/agarciadug/CheapGamesV2ASEE/assets/94077050/f17d0114-c56c-47c7-b3e4-5dd20c5e1c56)

Dentro de la aplicación, las distintas clases están interrelacionadas para proporcionar su funcionalidad. En primer lugar, encontramos la capa de vista (View), que engloba todas las clases encargadas de la presentación y diseño de los objetos en pantalla. Esta capa se comunica con los View Model para mantener actualizados los elementos que serán mostrados. Para lograr esto, los View Model obtienen los datos de la base de datos local.

La base de datos local actúa como una fuente de datos centralizada y previamente cargada. Los datos se obtienen inicialmente desde la API remota (CheapShark) y se almacenan en la base de datos local. A partir de ese momento, los View Model acceden a los datos almacenados en la base de datos local, en lugar de realizar peticiones constantes a la API remota. Esto proporciona una mejora en el rendimiento y reduce la dependencia de la conexión de red.

El Repository es el encargado de mantener actualizados los datos en la base de datos local. Utiliza la API remota para obtener los datos más recientes y los actualiza en la base de datos local. De esta manera, el Repository se encarga de sincronizar los datos entre la fuente remota y la local, garantizando que los View Model siempre tengan acceso a los datos actualizados.

Los datos utilizados en la aplicación se obtienen de la fuente local, que se carga previamente con los datos de la fuente remota. El Repository se encarga de mantener los datos actualizados en la base de datos local, lo que permite un acceso eficiente y rápido a los datos por parte de los View Model. Esto mejora el rendimiento de la aplicación y reduce la dependencia de la conexión de red.


# Aspectos estéticos

* Logo de la aplicación: se ha creado un logo que aparece como icono de la aplicación y en diferentes partes de la interfaz. Para ello hemos modificado los archivos ic_launcher seleccionando la imagen correspondiente a nuestro icono, realizando los siguiente pasos: File > New > Image Asset > Poner dirección de la imagen en el path de Source Asset.

* TextView: se ha creado un fichero XML y se le ha asociado para cambiar su estética con fondo blanco y bordes negros. Para aplicarlos se ha de especificar en cada TextView el diseño que se va a aplicar, concretamente tuvimos que incluir la siguiente línea en el archivo XML android:background="@drawable/edit_text_style".

* Fondo de la aplicación: se ha establecido un fondo personalizado para la aplicación. Para ello hemos importado una imagen a la carpeta drawable con el fondo y en las actividades o fragments que queremos que se nos aplique el fondo hemos incluido la siguiente línea android:background="@drawable/fondoapp" al inicio del fichero XML en el que se declara el tipo de layout que se va a mostrar.

* Elementos RecyclerView: se ha establecido un diseño para mostrar los datos de los videojuegos o las distintas ofertas que tiene un videojuego. Para ello hemos modificado el diseño en el archivo XML que se aplica al mostrar un objeto de un RecyclerView. 

* Funcionalidad de tema oscuro: la aplicación se puede cambiar el tema a oscuro, con colores más apagados para visualizar la pantalla correctamente en situaciones con baja luminosidad

Por ultimo, agradecer el trabajo que la ilustradora <a href="https://www.instagram.com/monikeey/">@monikey</a> ha realizado para dibujar el logo y fondo de nuestra aplicación.

# Reflexión sobre el trabajo desarrollado

La realización de este proyecto nos ha supuesto un gran desafío, hemos aprendido desde cero el funcionamiento de un entorno de desarrollo android como es Android Studio así como todas las herramientas utilizadas para crear aplicaciones Android. Al ser dos integrantes en el grupo el trabajo ha sido mayor pero no un impedimento para terminarlo ya que la comunicación y el trabajo en equipo ha sido constante. Este proyecto además al combinarlo con la asignatura de GPS nos ha ayudado a integrar esa planificación previamente realizada con la implementación del software, lo que nos servirá para un futuro trabajo. En resumen, ha sido un trabajo costoso pero gratificante al aprender bastante sobre Android, asentar mejor nuestros conocimientos de programación en Java y trabajar en equipo.