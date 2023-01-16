# Proyecto GPS/ASEE - GB04

# Introducción 
En este presente texto se documentará los proyectos tanto de la asignatura "Gestión de proyectos software" como de "Arquitecturas software para entornos empresariales" definiremos la descripción de la idea, los diferentes requisitos y casos de uso, la planificación del proyecto y como se llevará a cabo.

# Propuesta inicial

## Descripción de la idea
La idea nace de la necesidad de ahorrar a la hora de disfrutar de la pasión de los videojuegos de ordenador, en la industria del videojuego existen numerosas tiendas online que ofrecen a sus clientes comprar videojuegos de forma digital pero entre ellas existe alguna diferencia de precio. Por esto, nuestro objetivo es ofrecer al usuario de nuestra aplicación un comparador de precios a tiempo real de sus videojuegos favoritos y así poderlos comprar al precio que más se adapte a sus necesidades.

## Funcionalidad principal
La funcionalidad principal será por tanto, ofrecer a los usuarios una colección de precios de videojuegos de ordenador para así comparar precios y que encuentre lo que busca al mejor precio que le ofrece el mercado en ese mismo instante.

## Público objetivo
El público objetivo será cualquier entusiasta de los videojuegos de ordenador que busque ahorrar al máximo en sus compras. Sobre todo gente joven que no disponga de muchos recursos económicos y quiera seguir disfrutando de su hobbie. Nos centraremos 
principalmente en la franja de edad de 18 a 27 años ya que son los usuarios con menos 
recursos económicos que más hacen uso de videojuegos.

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

## Conjunto de casos de uso
Para dar mayor realismo al proyecto dispondremos de dos subconjuntos de casos de uso, el primer subconjunto constará de 12 casos de uso de los cuales 4 serán estructurales y 8 no estructurales. El segundo subconjunto que llegará a partir de la iteración 5  estará compuesto de 1 casos de uso estructural y 3 casos de uso no estructurales.
 
### Primer subconjunto
* CU01: Crear usuario
* CU02: Añadir valoración
* CU03: Añadir amigo
* CU04: Añadir a recomendados
* CU05: Detalle usuario
* CU06: Borrar usuario
* CU07: Borrar amigo
* CU08: Borrar valoración
* CU09: Ver lista de recomendados
* CU10: Borrar recomendados
* CU11: Buscar y listar videojuegos
* CU12: Comparar precios

### Segundo subconjunto
* CU13: Añadir seguimiento
* CU14: Actualizar usuario
* CU15: Eliminar seguimiento
* CU16: Enviar notificación

# Metodología de desarrollo
## Proceso de desarrollo
Para este proyecto la metodología seleccionada ha sido el "Proceso unificado", una metodología usada habitualmente en procesos de desarrollo software.

![image](https://user-images.githubusercontent.com/94077050/197153210-3046b382-a74f-4fad-95ec-549d0ab87f92.png)

El proceso Unificado de Desarrollo es un proceso de ingeniería de software. Proporciona un enfoque disciplinado para asignar tareas y responsabilidades dentro de una organización de desarrollo. Su objetivo es garantizar la producción de software de alta calidad que satisfaga las necesidades de sus usuarios finales dentro de un calendario y presupuesto predecibles.
La figura en la parte superior muestra la arquitectura general del PUD.

El proceso Unificado de Desarrollo tiene dos dimensiones:

* El eje horizontal representa el tiempo y muestra los aspectos del ciclo de vida del proceso a medida que se desarrolla.
* El eje vertical representa disciplinas, que agrupan actividades lógicamente por naturaleza.
La primera dimensión representa el aspecto dinámico del proceso a medida que se promulga, y se expresa en términos de fases, iteraciones e hitos.

La segunda dimensión representa el aspecto estático del proceso: cómo se describe en términos de componentes del proceso, disciplinas, actividades, flujos de trabajo, artefactos y roles.

El gráfico muestra cómo varía el énfasis con el tiempo. Por ejemplo, en las primeras iteraciones, dedicamos más tiempo a los requisitos, y en las iteraciones posteriores dedicamos más tiempo a la implementación.

## Planificación del proyecto
A continuación se detallará la planificación del proyecto y todas las actividades que se han llevado a cabo.
### Proceso de planificación
En primer lugar vamos a conocer los recursos que tendremos disponibles en el proyecto, estos serán: El jefe de proyecto, el arquitecto software, el desarrollador senior y el desarrollador junior. El proyecto consta de 7 semanas y la jornada laboral es de 8 horas al día de lunes a viernes. Ya que no se trabaja nunca el 100% del tiempo le hemos aplicado una productividad del 82,08% la las horas totales.
Ese dato ha sido recogido de la siguiente fuente: [Fuente productividad](https://www.americaeconomia.com/articulos/reportajes/de-tu-jornada-laboral-diaria-cuantas-horas-eres-realmente-productivo)

A continuación se muestra una tabla con los datos detallados.

![image](https://user-images.githubusercontent.com/94077050/197158262-39acc6b8-7672-4b6c-b225-752eff8abe18.png)

Tras tener el tiempo total disponible, definimos las disciplinas, los roles encargados y el porcentaje asignado:

![image](https://user-images.githubusercontent.com/94077050/197161200-164ae3a9-87f7-4338-9fc8-436f77b10da6.png)

Tras esto asignamos los diferentes porcentajes a cada apartado del proyecto:
* Casos de uso: 85%
  * Modelado en proyect (BM): 6,67%
  * Emplear casos de uso 93,33%
* Gestión: 15%

![image](https://user-images.githubusercontent.com/94077050/197169910-fc967a7f-5553-4456-9aa4-e4f6d3f8edce.png)


### Distribución de casos de uso

El proyecto está compuesto por un listado de casos de uso en total 16, estos se dividen en casos de uso estructurales y no estructurales, el proyecto se encuentra dividido en 2 subconjuntos de casos de uso:
* Primer subconjunto de casos de uso: Se trata de la especificación inicial del proyecto el cual consta de 12 casos de uso de los cuales 4 son estructurales y 8 son no estructurales.
* Segundo subconjunto de casos de uso: Se trata de una especificación ampliada del proyecto que entra en acción a partir de la iteración 5, la cual consta de 1 casos de uso estructural y 3 no estructurales.

De las horas obtenidas anteriormente y la dedicación a cada disciplina obtenemos las horas dedicadas a cada rol y disciplina de rol.

![image](https://user-images.githubusercontent.com/94077050/197169824-76015fa2-f461-4760-8cb9-a51b0dff1e27.png)

Las tareas relacionadas con las disciplinas han sido asignadas con la mayor homogeneidad posible entre los roles disponibles con el fin de optimizar al máximo los tiempos, por ello en ocasiones comparten la misma tarea pero siempre dentro de la misma iteración.

A continuación se mostrará todo el reparto para 7 iteraciones y 12 casos de uso, cabe destacar que no aparece el jefe de proyecto ya que este se encarga de tareas de modelado de negocio y gestión.

Horas asignadas al Arquitecto software para 7 iteraciones y 12 casos de uso:
![image](https://user-images.githubusercontent.com/94077050/197175448-2a7d370d-2898-44b7-a470-bb9241537498.png)

Horas asignadas al Desarrollador Senior para 7 iteraciones y 12 casos de uso:
![image](https://user-images.githubusercontent.com/94077050/197175644-14f71c8e-2b45-4583-8c9f-f92d2538092c.png)

Horas asignadas al Desarrollador Junior para 7 iteraciones y 12 casos de uso:
![image](https://user-images.githubusercontent.com/94077050/197175736-44691531-76e5-4a60-9e50-2b8285e00b4b.png)

Tabla de casos de usos para 7 iteraciones y 12 casos de uso:
![image](https://user-images.githubusercontent.com/94077050/197176403-e64db67e-a9e6-4b5c-98a7-dfea96e4b3ec.png)

A continuación se mostrará todo el reparto para 9 iteraciones y 16 casos de uso, cabe destacar de nuevo que no aparece el jefe de proyecto ya que este se encarga de tareas de modelado de negocio y gestión.

Horas asignadas al Arquitecto software para 9 iteraciones y 16 casos de uso:
![image](https://user-images.githubusercontent.com/94077050/197177897-23c67ab6-92ff-44d6-99b0-6e532ff75930.png)

Horas asignadas al Desarrollador Senior para 9 iteraciones y 16 casos de uso:
![image](https://user-images.githubusercontent.com/94077050/197177965-fe2f26ac-7a7f-4a3c-a8b2-7c31d3962ff7.png)

Horas asignadas al Desarrollador Junior para 9 iteraciones y 16 casos de uso:
![image](https://user-images.githubusercontent.com/94077050/197178033-45176aa7-3812-48c8-b25a-2b94056ec48f.png)

Tabla de casos de usos para 9 iteraciones y 16 casos de uso:
![image](https://user-images.githubusercontent.com/94077050/197176870-92cb6b67-e9d8-4dd1-8ccd-a437af49f605.png)


### Análisis de la distribución
Para el análisis de la distribución veremos diferentes gráficos de como se ha realizado.

Carga de trabajo del Arquitecto software:

![image](https://user-images.githubusercontent.com/94077050/197181725-2f8efb54-3bdd-480d-b2b0-f45231165cc0.png)

Como podemos observar el Arquitecto software aprovecha prácticamente al 100% su número de horas salvo en la iteración 6 que dedica un poco menos de tiempo.

Carga de trabajo del Desarrollador Senior:

![image](https://user-images.githubusercontent.com/94077050/197183695-0bb89aa7-c166-45fb-ad74-c13cc1d80e61.png)

Como podemos observar el Desarrollador Senior en la primera iteración no realiza ninguna tarea ya que en primer lugar se deben hacer las disciplinas de requisitos y este no participa en ellas, por otra parte este aprovecha un 79,04 de su tiempo por iteraciones de media.

Carga de trabajo del Desarrollador Junior:

![image](https://user-images.githubusercontent.com/94077050/197183963-7bcd6d1b-d060-442b-b32c-4f7c9044843b.png)

Como podemos observar el Desarrollador Junior en la primera iteración no realiza ninguna tarea ya que en primer lugar se deben hacer las disciplinas de requisitos y este no participa en ellas, por otra parte este aprovecha un 100% de media por iteración.

### Planificación del proyecto
Para hacer la planificación del proyecto hemos usado la aplicación Project de Microsoft, con ella hemos hecho una planificación por iteraciones y otra por casos de uso. 
Para las dos planificaciones lo primero que hay que hacer es crear los roles en la pestaña de hoja de recursos, en este caso añadimos al Jefe de Proyecto, el Arquitecto Software, el Desarrollador Senior y el Desarrollador Junior con sus respectivos datos tal y como se muestran en las imágenes anteriores que detallan las horas de trabajo y el % de dedicación en el proyecto.

Tras hacer esto, en la planificación por iteraciones, trasladamos la información que contienen las tablas de cada rol para la planificación de 9 iteraciones en la pestaña de hoja de tareas y estructuramos las horas que tienen que trabajar durante los 5 días de la semana de manera equitativa para que no hubiese trabajo sobre asignado a cada rol en la pestaña de uso de recursos, toda esta información nace de una tarea raíz llamada Proyecto.

En la planificación por casos de uso, en la ventana de uso de tareas, también creamos una tarea raíz llamada Proyecto y de esta nacen dos tareas nuevas una llamada Gestión y otra Casos de Usos. En el apartado de Gestión se encuentran todas las tareas realizadas por el jefe de proyecto en cada iteración, y en el apartado de Casos de Usos se encuentran las tareas generales iteración a iteración y los 16 casos de uso en los que se detallan cada disciplina indicando el número de iteración en la que se realiza. Por último se encuentra el apartado de despliegues indicando también en que iteración se realiza el despliegue de cada caso de uso.

A continuación se muestra una imagen de la planificación por iteraciones y de la planificación por casos de uso:

* Planificación por Iteraciones:

![image](https://user-images.githubusercontent.com/94077108/197331784-46e1ef97-caac-4a44-84ab-b007344198cc.png)

* Planificación por Casos de Uso:

![image](https://user-images.githubusercontent.com/94077108/197331935-98e3051f-dde1-4511-9d5f-651a4c44c731.png)


### Análisis de la planificación

Como se puede observar en la imagen inferior en la primera iteración las horas trabajadas se destinan a hacer requisitos, análisis y diseño, desde la iteración 2 hasta la 6 estas horas se reparten para hacer requisitos, análisis y diseño, implementación y test e integración, a partir de la iteración 7 se deja de hacer requisitos para acabar con el análisis y el diseño y poder emplear todo el tiempo en implementación. Finalmente a partir de la iteración 8 comienza el despliegue de pocos casos de uso y se sigue implementando y haciendo pruebas para que en la iteración 9 se termine de implementar y probar los casos de usos restantes y se desplieguen todos los que no se habían desplegado en la iteración anterior.

![image](https://user-images.githubusercontent.com/94077108/197332914-272eb662-8588-478d-8408-bc95b0b24a51.png)

# Configuración del seguimiento de la planificación

Para realizar la configuración del seguimiento de la planificación se ha utilizado el software 
Jira, Jira es un producto de software propietario para la gestión de proyectos,
seguimiento de errores e incidencias. La herramienta fue desarrollada por la empresa
australiana Atlassian. Inicialmente se utilizó para el desarrollo de software,
sirviendo de apoyo para la gestión de requisitos, seguimiento del estado de desarrollo
y más tarde para la gestión de errores. Jira puede ser utilizado para la gestión
y mejora de los procesos, gracias a sus funciones para la organización de flujos de trabajo.

Hemos utilizado un espacio de trabajo proporcionado por la asignatura que se puede acceder 
mediante este enlace http://jira.spilab.es:8080/projects/PGB04/summary 

Para distribuir el trabajo, cada miembro del equipo ha tenido una distribución de casos de uso
y para cada rol se ha rotado entre cada miembro del equipo como podemos ver en la siguiente imagen:

![image](https://user-images.githubusercontent.com/94077050/198827558-86d2282f-745c-42a2-b61c-2b8cc9219ba0.png)

Como podemos observar el señor blanco actuará como Jefe de proyecto y realiza en Jira los casos
de uso CU01, CU02, CU05, CU06, CU08, CU11, CU12 y CU14. El señor marrón por su parte realizará
los casos de uso CU03, CU04, CU07, CU09, CU10, CU13, CU15 y CU16.

A continuación los jefes de proyecto detallarán el proceso seguido y el análisis del proceso.

## Señor Blanco
### Proceso seguido

A este rol se le asignaron los siguientes casos de uso: 
* CU01: Crear usuario
* CU02: Añadir valoración
* CU05: Detalle usuario
* CU06: Borrar usuario
* CU08: Borrar valoración
* CU11: Buscar y listar videojuegos
* CU12: Comparar precios
* CU14: Actualizar usuario

El proceso seguido en el software Jira ha sido el siguiente:

En primer lugar se crean los sprints que corresponden a las iteraciones, por lo que crearemos 9 sprints. Para ello en el 
apartado "Backlog" pulsaremos en "Crear sprint" indicando el nombre, duración y fechas correspondientes.

![image](https://user-images.githubusercontent.com/94077050/198827597-3837cd87-d85f-4fc2-ae4b-9c353e47eaae.png)

En segundo lugar se crean los diferentes casos de usos a desarrollar, para ello navegaremos al menú lateral en la opción de "incidencias",
pulsamos en "Crear incidencia" y "abrir en dialogo", elegimos el tipo de tarea "Épica" y especificamos los detalles los casos de usos necesarios.
Hemos utilizado la nomenclatura UCX donde X es el número de caso de uso y si el caso de uso es de tipo estructural la prioridad ha sido establecida
en "Alta". También se han añadido las etiquetas correspondientes a la iteración a la que pertenece la tarea y otra identificadora del caso de uso al que se corresponde.

![image](https://user-images.githubusercontent.com/94077050/198827641-6ccb70f3-e0c1-4c8d-9a7b-d9b7b0730695.png)

En tercer lugar se crean las diferentes tareas que componen el desarrollo de cada caso de uso para ello navegaremos al menú lateral en la opción de "incidencias", pulsamos en "Crear incidencia" y "abrir en dialogo", elegimos el tipo de tarea "Tarea" y en el campo "Enlace de épica" seleccionamos la tarea épica relacionada a ese caso de uso además de todos los datos relacionados con esa tarea. En este caso, se han puesto las etiquetas correspondientes a la iteración y el caso de uso al que pertenecen y además se ha añadido otra indicando a que parte del desarrollo pertenece.

![image](https://user-images.githubusercontent.com/94077050/198827972-ac9eb47f-349c-4c1f-937f-9d89d9c24788.png)

En el caso de que una tarea la realicen más de un rol hemos creado subtareas en las que no hemos asignado un responsable y dentro de ellas hemos creado las subtareas que realiza cada rol indicando en el nombre de la tarea el rol que la realiza. Para ello nos vamos a la tarea padre y en el apartado "Más" 
seleccionamos "Crear subtarea".

![image](https://user-images.githubusercontent.com/94077050/198827690-897091cb-098b-4172-81ad-aed7135ed09f.png)

### Análisis del proceso

En primer lugar analizaremos la carga de trabajo del señor Blanco, el cual se encarga de ser Jefe de proyecto y arquitecto software en los casos de uso vistos anteriormente
En la siguiente imagen podemos ver dicha carga:

![image](https://user-images.githubusercontent.com/94077108/201090336-03a3a136-d46d-4e7b-8da6-8ec5fcd26bfc.png)

Como podemos ver en la imagen tiene 93 incidencias asignadas y 13 semanas de trabajo.

En segundo lugar vamos a analizar en cuantas incidencias el señor Blanco es informador, esto lo podemos ver con el siguiente gráfico de tarta:

![image](https://user-images.githubusercontent.com/94077108/201078453-255a3033-9f8b-44e0-9d0b-251c56d269eb.png)

Como podemos ver el señor Blanco tiene dos incidencias más ya que al dividirse en subtareas se le han asignado dos más que al señor Marrón.

En tercer lugar vamos a analizar la asignación de incidencias a cada iteración:

![image](https://user-images.githubusercontent.com/94077108/201090829-dd5c252c-cda4-4043-baf8-d815db204c4d.png)

Como podemos ver en las iteraciones avanzadas existen más incidencias ya que algunas al realizarse por varios roles, generan subtareas que hacen que el número aumente.
Las que aparecen sin iteración se corresponden a las tareas "Épicas" que no se asocian a ningún "sprint".

## Señor Marrón
### Proceso seguido

A este rol se le asignaron los siguientes casos de uso: 
* CU03: Añadir amigo
* CU04: Añadir a recomendados
* CU07: Borrar amigo
* CU09: Ver lista de recomendados
* CU10: Borrar recomendados
* CU13: Añadir seguimiento
* CU15: Eliminar seguimiento
* CU16: Enviar notificación

El proceso seguido en el software Jira ha sido el siguiente:

En primer lugar se crean los diferentes casos de usos a desarrollar en los que el señor Marrón sea el informador, para ello navegaremos al menú lateral en la opción de "incidencias", pulsamos en "Crear incidencia" y "abrir en dialogo", elegimos el tipo de tarea "Épica" y especificamos los detalles los casos de usos necesarios. He utilizado la nomenclatura UCX donde X es el número de caso de uso y si el caso de uso es de tipo estructural la prioridad ha sido establecida en "Alta" como había usado anteriormente el señor Blanco. También se han añadido las etiquetas correspondientes a la iteración a la que pertenece la tarea y otra identificadora del caso de uso al que se corresponde.

![image](https://user-images.githubusercontent.com/94077108/201067686-3e03e3f5-a6a4-45ad-82c3-15a4563f07bf.png)


En segundo lugar se crean las diferentes tareas que componen el desarrollo de cada caso de uso para ello navegaremos al menú lateral en la opción de "incidencias", pulsamos en "Crear incidencia" y "abrir en dialogo", elegimos el tipo de tarea "Tarea" y en el campo "Enlace de épica" seleccionamos la tarea épica relacionada a ese caso de uso además de todos los datos relacionados con esa tarea. En este caso, se han puesto las etiquetas correspondientes a la iteración y el caso de uso al que pertenecen y además se ha añadido otra indicando a que parte del desarrollo pertenece.

![image](https://user-images.githubusercontent.com/94077108/201067998-145c2b0d-b63b-4425-9519-f541b5ef809e.png)


En el caso de que una tarea la realicen más de un rol hemos creado subtareas en las que no hemos asignado un responsable y dentro de ellas hemos creado las subtareas que realiza cada rol indicando en el nombre de la tarea el rol que la realiza. Para ello nos vamos a la tarea padre y en el apartado "Más" 
seleccionamos "Crear subtarea".

![image](https://user-images.githubusercontent.com/94077108/201068456-c16e3455-ff2c-443f-90d8-d8a068a0b308.png)


### Análisis del proceso

En primer lugar analizaremos la carga de trabajo del señor Marrón, el cual se encarga de ser Jefe de proyecto y Arquitecto software en los casos de uso vistos anteriormente
En la siguiente imagen podemos ver dicha carga:

![image](https://user-images.githubusercontent.com/94077108/201077503-744c71c5-31dd-45b9-af08-e2263bcece2d.png)


Como podemos ver en la imagen tiene 90 incidencias asignadas y 12 semanas y media de trabajo.

En segundo lugar vamos a analizar en cuantas incidencias el señor Marrón es informador, esto lo podemos ver con el siguiente gráfico de tarta:

![image](https://user-images.githubusercontent.com/94077108/201078453-255a3033-9f8b-44e0-9d0b-251c56d269eb.png)


Como podemos ver el señor Marrón tiene dos incidencias menos ya que al dividirse en subtareas se le han asignado dos menos que al señor Blanco, además se ven 22 incidencias sin asignar pertenecientes a aquellas que realizan dos roles distintos a la vez.

En tercer lugar vamos a analizar las incidencias realizadas y pendientes para el señor Marrón:

![image](https://user-images.githubusercontent.com/94077108/201082811-0d2b8a0c-1376-476a-9baf-adb3fab43e30.png)

Como podemos ver arriba a la derecha, tiene realizadas 32 incidencias de las 122 que tiene que hacer para completar su parte del proyecto. Debajo podemos ver un desglose de las incidencias que tiene que hacer y el estado en el que se encuentran.

# Diseño inicial de la interfaz de usuario

## Mockup
![image](https://user-images.githubusercontent.com/94077050/196399491-60e8acbc-1ef6-41fd-bff9-a353c93314d3.png)

![image](https://user-images.githubusercontent.com/94077050/196399323-05bae3ee-c56f-45e0-8e14-9f1f584911dd.png)

![image](https://user-images.githubusercontent.com/94077050/196399652-9470e193-e3c0-42bb-8b8d-94df551034e7.png)

## Mapa de navegación: pantalla, patrones y diagrama

![Mapa de navegación](https://user-images.githubusercontent.com/94077108/201086450-e7068a43-bcb2-4c47-9764-82ef463e3a03.png)

En cuanto a  los principales patrones de diseño que se han tenido en cuenta a la hora de realizar los mockups:
* La pantalla inicial de la aplicación, hace uso de tres botones para abrir las siguientes pantallas.
* Las dos pantallas de registro e inicio de sesión, también cuentan con un botón que redirigirá a la ventana inicio aplicación que te muestra ofertas interesantes, al igual que el botón de invitado de la primera pantalla.
* Pulsando en la parte superior izquierda de la pantalla accedemos al menú lateral desde donde accederemos a las demás pantallas
* En la pantalla detalle del videojuego podremos ver los detalles de los videojuegos así como los precios.
* En la pantalla de juegos valorados podremos ver los videojuegos que hemos valorado.
* En la pantalla de ”juegos recomendados” podremos ver los videojuegos que hemos recomendado a otros usuarios.
* En la pantalla “mis amigos” podremos ver el listado de amigos así como el acceso a su perfil y su listado de videojuegos recomendados.
* En la pantalla de seguimiento podremos administrar nuestros videojuegos seguidos así como las notificaciones.
* En la pantalla de editar perfil podremos modificar nuestro perfil y las preferencias de nuestro usuario.

El diagrama de fujo sería el siguiente:

![diagrama de flujo](https://user-images.githubusercontent.com/94077108/201086852-c4992c5a-639a-4e06-9e41-e53eebb21e52.png)

En el diagrama de flujo podemos ver que la aplicación se inicia en la pantalla de inicio y desde allí podremos iniciar sesión, registrarnos o acceder directamente a la pantalla principal de la app sin realizar ninguno de estos dos casos, en el caso de que queramos registrarnos tendremos que pasar por la pantalla de inicio de sesión.
A partir de la pantalla principal podremos acceder a través de un menú lateral a las diferentes secciones que tiene la app como acceder a los videojuegos en seguimiento, ver tus amigos, ver tus videojuegos favoritos o tus videojuegos recomendados, buscar un juego o editar tu perfil. En el caso de ver la pantalla de seguimiento, amigos, videojuegos favoritos o videojuegos recomendados se mostrarán una lista de estos. Desde la pantalla de mis amigos podrás acceder a sus videojuegos recomendados.
Por último, desde cualquier pantalla en la que haya una lista de videojuegos podremos acceder a los detalles pulsando sobre él.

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

# Mockup, mapa de navegación y diagrama de flujo final

Tras haber tratados los cambios anteriores sobre los casos de uso se nos hizo necesario realizar cambios en el mockup, el mapa de navegación de la aplicación y en el diagrama de flujo. El resultado fue el siguiente:

## Mockup

![image](https://user-images.githubusercontent.com/94077108/212480258-a86d2e14-c20b-4358-8ce8-4300627d2df4.png)

![image](https://user-images.githubusercontent.com/94077108/212480276-ba67e298-8b07-473a-8696-add2d86ba2ed.png)

![image](https://user-images.githubusercontent.com/94077108/212480299-7caefbbc-d589-4d9f-a36b-c964b455178b.png)

## Mapa de navegación

![Mapa de navegación](https://user-images.githubusercontent.com/94077108/212480934-41a8aa30-2505-431a-88a6-a6f987e083e0.png)

Como se puede observar han desaparecido las pantallas pertenecientes a los casos de uso eliminados y se han actualizado las pantallas al diseño final de la aplicación.


## Diagrama de flujo

![diagrama flujo](https://user-images.githubusercontent.com/94077108/212480952-81827e9a-8c08-4f2a-8ecd-7a7b5bd3afaa.png)

Como se puede observar ahora para viajar por los distintos menús de la aplicación se va a usar el patrón de navegación Navigation Drawer, excepto para la búsqueda que podrá ser accedida las diferentes pantallas de la aplicación.

# Principales características del proyecto final

El proyecto final tiene las siguientes características:
* El usuario podrá registrarse en la aplicación con un nombre de usuario, correo y contraseña
* El usuario podrá iniciar sesión en la aplicación con su previo registro.
* El usuario podrá modificar sus datos personales desde la pestaña ajustes en el menú desplegable lateral
* El usuario podrá eliminar su cuenta desde la pestaña ajustes en el menú desplegable lateral
* El usuario podrá buscar videojuegos desde el icono de la lupa en la parte superior izquierda de la pantalla. Se le mostrarán los resultados de su búsqueda en un listado.
* El usuario podrá desde el listado de búsqueda de videojuegos acceder al detalle del mismo.
* El usuario podrá añadir o dejar de seguir el videojuego
* El usuario podrá ver los juegos que tiene en seguimiento desde la pestaña Seguimiento en el menú desplegable lateral.
* El usuario podrá entrar como invitado en la aplicación y solo tendrá disponible la funcionalidad de búsqueda.

# Diagrama de componentes y Patrones de arquitectura 

## Diagrama de componentes

![Diagrama de componentes](https://user-images.githubusercontent.com/94077108/212481574-87580e87-59d2-43e4-9359-9fc0ad352ca2.png)

En él podemos ver cómo se relacionan las distintas clases dentro de la aplicación. En primer lugar se sitúa la vista (View) que contiene todas las clases encargadas de la funcionalidad de los objetos que se muestran pantalla y aplicarles su diseño, esta tiene una relación con los View Model para tener actualizados los elementos que se van a mostrar y para ello necesita obtener los datos tanto de los juegos como de las ofertas (deals), y esto lo puede hacer a través de la base de datos accediendo a los objetos DAO con peticiones a la base de datos o a través de peticiones a la API remota de la aplicación, en este caso CheapShark.

## Patrones de diseño

### 1. Patrón Model-View-ViewModel (MVVM)

El patrón de arquitectura MVVM se refiere a un modelo de diseño que tiene el objetivo de llevar a cabo la separación del apartado de la interfaz de usuario (View) de la parte lógica (Model). Esto lo hace con el objetivo de que el aspecto visual sea completamente independiente.

El recurso de ViewModel, por su lado, destaca como el componente que se encargará de servir como puente entre la interacción de la Vista (View) y el Modelo (Model).

De manera que, para hacer uso del patrón de arquitectura MVVM, se debe comprender la manera en la que se factoriza el código de las aplicaciones en las clases adecuadas y entender su interacción con los componentes del diseño.

A continuación se muestra una imagen de la estructura de este patrón:
![Patrón MVVM](https://user-images.githubusercontent.com/94077108/212481648-326652f2-9950-41c7-ad54-10a903bb3156.png)

### 2. Repository

El patrón repository consiste en separar la lógica que recupera los datos y los asigna a un modelo de entidad de la lógica de negocios que actúa sobre el modelo, esto permite que la lógica de negocios sea independiente del tipo de dato que comprende la capa de origen de datos, en pocas palabras un repositorio media entre el dominio y las capas de mapeo de datos, actuando como una colección de objetos de dominio en memoria.

![Patrón repository](https://user-images.githubusercontent.com/94077108/212481818-4db4310c-d862-4904-b3c3-4e98775781ad.png)

### 3. Observer

El patrón de diseño Observer  ofrece la posibilidad de definir una dependencia uno a uno entre dos o más objetos para transmitir todos los cambios de un objeto concreto de la forma más sencilla y rápida posible. Para conseguirlo, puede registrarse en un objeto (observado) cualquier otro objeto, que funcionará como observador. El primer objeto, también llamado sujeto, informa a los observadores registrados cada vez que es modificado.

![Patrón observer](https://user-images.githubusercontent.com/94077108/212482011-91cf8e0f-0f75-4b36-9f6a-c625754daada.png)

### 4. Singleton

Singleton es un patrón de diseño creacional que nos permite asegurarnos de que una clase tenga una única instancia, a la vez que proporciona un punto de acceso global a dicha instancia.

![Patrón singleton](https://user-images.githubusercontent.com/94077108/212482066-87a2a74d-0406-405c-8a7b-3c08d0a03083.png)

### 5. Factory

Factory Method es un patrón de diseño creacional que proporciona una interfaz para crear objetos en una superclase, mientras permite a las subclases alterar el tipo de objetos que se crearán.

![Patrón factory](https://user-images.githubusercontent.com/94077108/212482108-30f66cbc-e423-4612-bf72-d0d65843292d.png)

# Aspectos estéticos

* Logo de la aplicación: se ha creado un logo que aparece como icono de la aplicación y en diferentes partes de la interfaz. Para ello hemos modificado los archivos ic_launcher seleccionando la imagen correspondiente a nuestro icono, realizando los siguiente pasos: File > New > Image Asset > Poner dirección de la imagen en el path de Source Asset.

* TextView: se ha creado un fichero XML y se le ha asociado para cambiar su estética con fondo blanco y bordes negros. Para aplicarlos se ha de especificar en cada TextView el diseño que se va a aplicar, concretamente tuvimos que incluir la siguiente línea en el archivo XML android:background="@drawable/edit_text_style".

* Fondo de la aplicación: se ha establecido un fondo personalizado para la aplicación. Para ello hemos importado una imagen a la carpeta drawable con el fondo y en las actividades o fragments que queremos que se nos aplique el fondo hemos incluido la siguiente línea android:background="@drawable/fondoapp" al inicio del fichero XML en el que se declara el tipo de layout que se va a mostrar.

* Elementos RecyclerView: se ha establecido un diseño para mostrar los datos de los videojuegos o las distintas ofertas que tiene un videojuego. Para ello hemos modificado el diseño en el archivo XML que se aplica al mostrar un objeto de un RecyclerView. 

Por ultimo, agradecer el trabajo que la ilustradora <a href="https://www.instagram.com/monikeey/">@monikey</a> ha realizado para dibujar el logo y fondo de nuestra aplicación.

# Reflexión sobre el trabajo desarrollado

La realización de este proyecto nos ha supuesto un gran desafío, hemos aprendido desde cero el funcionamiento de un entorno de desarrollo android como es Android Studio así como todas las herramientas utilizadas para crear aplicaciones Android. Al ser dos integrantes en el grupo el trabajo ha sido mayor pero no un impedimento para terminarlo ya que la comunicación y el trabajo en equipo ha sido constante. Este proyecto además al combinarlo con la asignatura de GPS nos ha ayudado a integrar esa planificación previamente realizada con la implementación del software, lo que nos servirá para un futuro trabajo. En resumen, ha sido un trabajo costoso pero gratificante al aprender bastante sobre Android, asentar mejor nuestros conocimientos de programación en Java y trabajar en equipo.








