# Boosted en español

**Boosted: un tema de Moodle para dar a cada sitio su propia imagen en minutos**

[English](https://github.com/f-acedo/moodle-theme_boosted/blob/main/readme.md) · **Español** · [Català](../ca/README.md) · [Français](../fr/README.md) · [Italiano](../it/README.md) · [Português (Brasil)](../pt_br/README.md) · [Deutsch](../de/README.md)

Boosted es un tema para Moodle 4.4 y 4.5, basado en Boost.

## Créditos

2022-2025 koditik dev team<br>
2026-2027 Fernando Acedo

## Descripción

Permite cambiar fácilmente los colores, las fuentes, la cabecera, el pie de página, la página de inicio de sesión y la portada del sitio Moodle desde los ajustes del tema, sin extensiones adicionales.

## Características

### General

Se puede elegir entre los dos estilos incluidos, definir el ancho de página (del 50% al 100%) y añadir un favicon propio y una imagen de fondo para todo el sitio, excepto la página de inicio de sesión, que puede tener su propia imagen. Las imágenes de fondo no se muestran en pantallas de menos de 768 px de ancho.

### Cabecera y pie de página

Se pueden cambiar los colores de la cabecera y del pie de página. El pie admite hasta cuatro bloques, iconos de redes sociales y una nota al pie.

### Colores

Se pueden cambiar el color de marca, el color de fondo de la página y los colores de accesibilidad: borde de enfoque y texto seleccionado.

### Fuentes

Se pueden elegir las fuentes y los colores del contenido y de los encabezados, y el tamaño base del texto. Fuentes incluidas: Lato, Lexend Deca, Montserrat, Noto Sans, Open Sans, Oswald, PT Sans, Poppins, Raleway, Roboto y Source Sans Pro.

### Página de inicio de sesión

Se puede añadir una imagen de fondo y colocar el cuadro de inicio de sesión a la izquierda, en el centro o a la derecha.

### Portada

Se puede añadir una imagen de banner con un texto y un botón, y hasta cuatro bloques de información con cualquier contenido HTML: iconos, imágenes, vídeo... Las listas de cursos se muestran como tarjetas.

### Código personalizado

Se puede añadir código SCSS/CSS propio en los ajustes del tema. La pestaña Estilos muestra un ejemplo de encabezados, botones y colores con los estilos actuales del tema.

## Historial de cambios

- 1.0.0 Primera versión para Moodle 4.0 y posteriores.
- 1.1.0 Corregidos algunos problemas menores. Mejoradas las descripciones de los ajustes. Compatible con Moodle 4.2.
- 1.2.0 Corregido un problema en la página del generador de informes y otros problemas menores. Mejoradas las descripciones de los ajustes. Añadido el paquete de idioma español.
- 1.3.0 Compatible con Moodle 4.3.
- 1.5.0 Compatible con Moodle 4.4 y 4.5.

## Requisitos

- Moodle 4.4 o 4.5
- Boost
- PHP 8.1 a 8.3

## Instalación del tema

1. Ir a *Administración del sitio > Extensiones > Instalador de extensión* y subir el archivo zip.
2. Ir a *Administración del sitio > Apariencia > Temas* y seleccionar Boosted.
3. Abrir los ajustes de Boosted para personalizarlo.

Para instalarlo manualmente, descomprimir el archivo en la carpeta `theme` de Moodle, de forma que el tema quede en `theme/boosted`, e ir a *Administración del sitio > Notificaciones*.

## Instalación del español

Boosted solo incluye el inglés. Desde la versión 1.5.0, los demás idiomas se distribuyen como paquetes independientes en [este repositorio](https://github.com/f-acedo/moodle-theme_boosted_langpacks).

1. Instalar el idioma en Moodle, si aún no está: *Administración del sitio > Idioma > Paquetes de idioma*.
2. Copiar la carpeta `es` en `theme/boosted/lang/` de Moodle, de forma que el archivo quede en `theme/boosted/lang/es/theme_boosted.php`.
3. Purgar todas las cachés: *Administración del sitio > Desarrollo > Purgar todas las cachés*.

Si al actualizar el tema se sustituye su carpeta, es necesario copiarla de nuevo.

## Actualización

Los ajustes se conservan. Después de actualizar a la versión 1.5.0:

- Los bloques de información que superan el número definido en los ajustes ya no se muestran, aunque tengan contenido.
- La ruta de navegación, las cabeceras de las actividades y el botón de edición se comportan como en Boost.

## Informar de errores

Los errores del tema y de la traducción se pueden comunicar en:<br>
https://github.com/f-acedo/moodle-theme_boosted/issues

## Novedades

Las últimas versiones están disponibles en nuestro repositorio:<br>
https://github.com/f-acedo/moodle-theme_boosted

## Personalización

Para cambiar los estilos, lo recomendable es usar los campos de SCSS de la pestaña Avanzado: se conservan al actualizar el tema. No se deben editar directamente los archivos del tema, porque las actualizaciones los sobrescriben.

## Licencias

### Boosted

GPL v3 (GNU General Public License) - https://www.gnu.org/licenses/gpl-3.0.html

### Font Awesome

Boosted usa la versión de Font Awesome incluida en Moodle y no añade una copia propia.

### Fuentes de Google

- Roboto: Apache License 2.0 - https://www.apache.org/licenses/LICENSE-2.0
- Resto de las fuentes: SIL Open Font License 1.1 - https://openfontlicense.org/open-font-license-official-text/
