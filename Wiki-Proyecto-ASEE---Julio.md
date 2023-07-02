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
