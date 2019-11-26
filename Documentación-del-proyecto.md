# Motivación
Antes de iniciar con el curso de SIGE, se trabajó en el ámbito profesional con OpenLayers (OpenLayers, 2019).
OpenLayers es una herramienta hecha en javascript y css que permite visualizar información geográfica.
La misma es muy genérica y permite que el programador realice diversas acciones, tales como mostrar información fija en un mapa, o incluso consumir servicios cumpliendo los estándares de OGC (Open Geospatial Consortium, 2019) a partir de la url de los mismos. 
El problema que se pudo visualizar, es que un desarrollador de software orientado a desarrollo web, muchas veces no tiene conocimientos de los estándares, tampoco sabe cómo se deben utilizar los geoservicios, cuáles están disponibles, o dónde buscarlos. Esto genera que la curva de aprendizaje resulte mayor de lo esperado, y demande demasiado esfuerzo para lograr el resultado deseado, llegando incluso a descartar la idea que pretendía desarrollar.

Por otro lado, del 2013 al 2016 el estado uruguayo creó un órgano desconcentrado de Presidencia de la República que se llama IDEuy (Infraestructura de Datos Espaciales de Uruguay, 2019) y definió el trabajo de los siguientes años.
Dicho órgano fomenta la creación de información geográfica de Uruguay fiable, oportuna, e interoperable por organismos. Se basa en estándares y recomendaciones para solucionar la interoperabilidad y el acceso a los datos.
Además, cuenta con un geoportal que sirve como concentrador de metadatos de todos los servicios publicados por los organismos públicos, al cual cualquier persona puede tener acceso.

Además, la encuesta anual de GitHub, correspondiente al año próximo pasado (Octoverse 2018), volvió a posicionar a JavaScript por más de 4to. año consecutivo como el lenguaje de programación más utilizado.
Cabe destacar que GitHub es un servicio en al nube, que permite almacenar y administrar código con control de versionado, y actualmente cuenta con más de 96 M de repositorios y más de 31 M desarrolladores registrados.

Debido a la suma de estos antecedentes, es que este proyecto se centra en los desarrolladores de software con conocimiento técnico de desarrollo web pero con poco o ningún conocimiento de Sistemas de Información Geográficos.
Se implementa un envoltorio sobre OpenLayers, el cual permite la configuración básica por medio de parámetros como por ejemplo qué capa(s) base utilizar, la(s) capa(s) secundaria(s), y capturar la información arrojada por las capas activas cuando se hace click en un punto del mapa.

El componente se publica en NPM (Node Package Manager, 2019) para que el público objetivo pueda descargarlo e instalarlo de forma ágil, y pueda usarlo con una línea de código.

A dicho componente lo llamamos “uruguay-mapa” para que se favorezca en el posicionamiento en los buscadores basándonos  en SEO (Search engine optimization, 2019).

# Funcionalidades y requerimientos
El objetivo del proyecto por sí mismo plantea requerimientos funcionales y no funcionales que no quedan claros. En esta sección se refinan los mismos.

De la frase: “El objetivo de dicho componente es que se instale fácilmente, y se pueda usar en aplicaciones web o móviles sin tener conocimiento avanzados en sistemas de información geográficos, los protocolos actuales y los servicios que disponen del estado.”

Se pueden extraer la mayor parte de los requerimientos funcionales y no funcionales.

**Requerimientos funcionales:**
Manejar mediante parámetros la(s) capa(s) base.
Capas base disponibles:
El Correo Uruguayo.
Google.
IDEuy rasters.
Open Street Maps.
Manejar mediante parámetros la(s) capa(s) secundaria(s).
Capas secundarias disponibles:
Padrones.
Caminería Nacional.
Ubicación del dispositivo.
Selector de capa base y secundarias.
Emitir un evento al hacer click en el mapa, que contenga la información del punto clickeado en base a las capas encendidas, a fin de que el programador pueda utilizar la información como le parezca conveniente.
Manejar mediante parámetros los controles del mapa.
Controles disponibles:
Botón para centrar en la ubicación del usuario.
Botones de zoom +/-.
Barra de zoom (slider).
Línea de escala.
Selector de capas.
Manejar mediante parámetros el centro inicial del mapa.
Opciones disponibles:
Centrar en la posición del dispositivo.
Centrar en un punto específico (pasando latitud y longitud).
Manejar por parámetro el zoom inicial.
Ingreso de capas personalizadas, pasado coordenadas de los puntos, estilos para su representación y otros datos relevantes.
El caso de uso más común, es mostrar las sucursales de una empresa.
Posibilidad de agrupar los puntos de la capa cuando debido al nivel del zoom con el que se está visualizando el mapa, los mismos queden a menor distancia de una definida también mediante un parámetro.

**Requerimientos no funcionales:**
Generar empaquetado en NPM en JavaScript.
Que el componente pueda ser utilizado sin conocimientos de GIS, simplemente efectuando la llamada al mismo, omitiendo incluso cualquier parámetro de configuración. En resumen ver el mapa escribiendo una sola línea de código.
Que presente un diseño sobrio, visto que se desea que pueda ser utilizado en diversas aplicaciones, que tendrán su propio diseño.
Diseño responsivo.


# Contribuciones 
Se implementó un prototipo que está operativo, se puede descargar la versión actual de distribución desde: 
https://www.npmjs.com/package/uruguay-mapa

Tambien se puede acceder a una demo online en: https://uruguay-mapa-como-usar.herokuapp.com/

En la misma página hay un manual de cómo utilizarlo en un proyecto Angular 7. Pero además se realizó un video que explica cómo usarlo.
https://www.youtube.com/watch?v=aITfBc4Dz0U&feature=youtu.be
El proyecto que se muestra el video se puede acceder en https://github.com/veiro/uruguay-mapa-como-usar-video 

Por otro lado, cómo es un proyecto de libre y que se espera que pueda servir a algún desarrollador de software se publicó el código.
El proyecto se encuentra en https://github.com/veiro/uruguay-mapa
En el repositorio se tiene un manual de cómo descargarlo y utilizarlo. 
También hay un video que explica cómo desarrollar cambios:
https://www.youtube.com/watch?v=SdEi4gZqRvk&feature=youtu.be
Y otro video que explica cómo crear una nueva versión de distribución:
https://www.youtube.com/watch?v=QW1JbcMwHB8&feature=youtu.be


# Referencias
Se utilizó las normas APA (Normas APA, 2019) para hacer las referencias bibliográficas.

Normas APA (2019). Recuperado de: https://normasapa.com/como-citar-referenciar-paginas-web-con-normas-apa/

OpenLayers (2019). Recupero de https://openlayers.org/

Open Geospatial Consortium (2019). Recuperado de https://www.opengeospatial.org/

Infraestructura de Datos Espaciales de Uruguay (2019). Recuperado de https://www.gub.uy/infraestructura-datos-espaciales/ 

Search engine optimization (2019). Recupero de https://es.wikipedia.org/wiki/Posicionamiento_en_buscadores

ngx-openlayer (2019). Autor: Quientin-ol. Recuperdo de https://github.com/quentin-ol/ngx-openlayers

Angular (2019). Recuperado de https://angular.io/

Node js (2019). Recuperado de https://nodejs.org/es/

SIGE (2019), Autor: Sistemas de Información Geográficos Empresariales. Recupero de 
https://eva.fing.edu.uy/pluginfile.php/61479/mod_resource/content/2/SIGE-AplicacionesEmpresariales.pdf

Ionic Framework (2019). Recuperado de https://ionicframework.com/