<!-- translated-from-sha: bfac47527170 -->
<!-- Esta página es una traducción al español de Home.md. Si parece
     desactualizada, compárela con la página original en inglés. -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Home) · [Deutsch](Home.de) · [Français](Home.fr) · [Nederlands](Home.nl) · [简体中文](Home.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramps Connect

Gramps Connect es una interfaz web más rápida y colaborativa en tiempo
real para [Gramps](https://gramps-project.org/), el software libre de
genealogía, construida sobre el servidor
[gramps-web-api](https://github.com/gramps-project/gramps-web-api). Sigue
la misma disposición y el mismo vocabulario que Gramps, sigue siendo
rápida incluso con árboles muy grandes y está pensada para que varias
personas trabajen en el mismo árbol al mismo tiempo.

Existe en dos formas: una versión de escritorio independiente que puede
ejecutar hoy mismo en su propio equipo (**gramps-connect-desktop**), y un
despliegue multiusuario en contenedores para alojar un árbol al que toda
una familia se conecta y comparte. La interfaz es idéntica en ambos casos:
la única diferencia es si hay alguien más en el árbol con usted.

![Un breve recorrido por Gramps Connect: de la página de inicio a los datos de una persona, su árbol familiar y su diagrama en abanico, un mapa de los lugares de su vida y la reproducción de su historia](images/home-tour.gif)

Este wiki explica qué hace la aplicación, cómo está construida y cómo
ejecutarla o desarrollarla.

## Usar la aplicación <a id="using-the-app"></a>

- **[Descripción general](Overview.es)**: un recorrido breve por lo que hace
  Gramps Connect, con enlaces a las páginas siguientes.
- **[Trabajar en equipo](Working-Together.es)**: cambios en vivo, historial de
  ediciones, discusiones e informes y exportaciones compartidos.
- **[Búsqueda y filtros](Search-and-Filters.es)**: encontrar registros, buscar
  en todo el árbol y crear filtros sin lenguaje de consulta.
- **[Diagramas](Charts.es)**: diagramas de ascendientes, descendientes, abanico
  y Generaciones, y cómo exportarlos.
- **[Mapas](Maps.es)**: eventos en el mapa, mapas históricos, superposiciones y
  búsqueda de lugares en Wikidata.
- **[Historias y fotos](Stories-and-Photos.es)**: historias de vida, el blog
  familiar, comparación de fotos y etiquetado de fotos.
- **[Administración y ajustes](Administration-and-Settings.es)**: preferencias
  del árbol para fechas, nombres, lugares e ID, claves de API y el menú
  Ayuda.
- **[Instalación (gramps-connect-desktop)](Installing.es)**: descargar y
  ejecutar la versión de escritorio para un solo usuario en Windows,
  macOS o Linux.
- **[Despliegue](Deploying.es)**: ejecutar la versión multiusuario real,
  alojada en un servidor, para que la comparta una familia.
- **[Mensajería](Messaging.es)**: Discusiones: hilos con un título,
  vinculados opcionalmente a cualquier número de registros, para todo,
  desde un comentario rápido sobre un registro hasta un objetivo de
  investigación completo que reúne sus fuentes y citas.
- **[GOQL: el lenguaje de consulta de búsqueda](GOQL.es)**: el modo opcional
  y más potente (a una casilla de distancia) del cuadro de búsqueda de
  cada vista de lista, para filtrar el árbol con uniones y
  retroenlaces que una búsqueda de texto simple no puede expresar.
- **[Gramplets y la tienda de complementos](Gramplets.es)**: pequeños
  programas de Python editables que se ejecutan en el navegador y
  amplían la aplicación.
- **[Modelo de datos y edición](Data-Model-and-Editing.es)**: los diez
  tipos de registro con los que trabaja Gramps Connect, y un relato
  honesto de lo que hoy es totalmente editable y lo que todavía no.
- **[Preguntas frecuentes](FAQ.es)**: preguntas habituales sobre la versión
  de escritorio, la seguridad de los datos y cómo se compara con Gramps
  Desktop.

## Desarrollo y contribuciones <a id="building-and-contributing"></a>

- **[Arquitectura](Architecture.es)**: cómo funcionan realmente la caché
  local y la sincronización en vivo, y cómo está organizado el
  repositorio.
- **[Bajo el capó](Under-the-Hood.es)**: notas de implementación más
  pequeñas y trampas, como qué se guarda en el navegador y cómo se
  delimita.
- **[Desarrollo](Development.es)**: poner en marcha un entorno de
  desarrollo, las pruebas y las traducciones.
- **[Escribir Gramplets](Writing-Gramplets.es)**: la API de Gramplets y la
  publicación en la tienda.
- **[Hoja de ruta y limitaciones conocidas](Roadmap.es)**: lo que aún falta
  y en qué se está trabajando activamente.

## Parte de la familia Gramps <a id="part-of-the-gramps-family"></a>

Gramps Connect lee y escribe los mismos formatos de archivo que Gramps
Desktop y gramps-web (GEDCOM y Gramps XML), así que un árbol puede pasar
libremente de uno a otro.

![El ecosistema de Gramps](images/gramps-repo-map.svg)
