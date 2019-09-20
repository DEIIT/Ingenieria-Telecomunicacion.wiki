# ESTRUCTURA DEL `MAKEFILE`

La compilación de los apuntes se gestiona enteramente desde el fichero `Makefile` de la raíz del repositorio. Dicho fichero está dividido en las siguientes secciones:

- Presentación
- Macros sobre la estructura del repositorio
- Funciones sobre instrucciones make
- Instrucciones make

## PRESENTACIÓN

Contiene el nombre del fichero en [arte ASCII](https://en.wikipedia.org/wiki/ASCII_art) e instrucciones generales de uso.

## MACROS SOBRE LA ESTRUCTURA DEL REPOSITORIO

Contiene macros tanto de los directorios por los que está formado el repositorio como de aquellos que se generan en tiempo de compilación (directorios `out`). Dichas macros sólo llevan a la raíz de las asignaturas, por lo que es necesario especificar los directorios descendientes en las instrucciones make. 

## FUNCIONES SOBRE INSTRUCCIONES MAKE

Para facilitar la lectura y edición del fichero, las instrucciones make quedan todas recogidas en funciones. Dichas funciones son las siguientes:

**creadir:** Crea directorios en los que se ejecuta alguna instrucción `make`.

- Argumentos:
  - **$(1)** Nombre del directorio a crear. Se pasa a `printf` como cadena de caracteres y se imprime en pantalla.
  - **$(2)** Ruta del directorio a crear. Sólo se aceptan rutas que contengan una macro anteriormente definida.

**creadirv:** Crea de directorios que no contienen órdenes `make` (vacíos). Muestra que dicho directorio se encuentra vacío.

- Argumentos:
  - **$(1)** Nombre del directorio a crear. Se pasa a `printf` como cadena de caracteres y se imprime en pantalla.
  - **$(2)** Ruta del directorio a crear. Sólo se aceptan rutas que contengan una macro anteriormente definida.

**md-pdf:** Compila un documento pdf a partir de uno o más ficheros markdown junto con un fichero de cabecera `.yaml`. Para ello, copia el fichero `.yaml` que se encuentra junto con los ficheros markdown en un documento nuevo, vuelca en él el contenido de todos los ficheros markdown, compila y borra el markdown de volcado.

- Argumentos:
  - **$(1)** Nombre del fichero de salida. Se pasa a `printf` como cadena de caracteres y se imprime en pantalla. También se pasa a las órdenes de creación del documento.
  - **$(2)** Ruta del directorio en el que se encuentran los ficheros de origen. Sólo se aceptan rutas que contengan una macro anteriormente definida, aunque ésta puede contener directorios descendientes a dicha macro.
  - **$(3)** Ruta del directorio en el que se encuentran los ficheros de salida. Sólo se aceptan rutas que contengan una macro anteriormente definida, aunque ésta puede contener directorios descendientes a dicha macro.

## INSTRUCCIONES MAKE

Esta última sección contiene todas las instrucciones de compilación del repositorio. Están ordenadas de igual manera que el árbol de directorios del repositorio, por cursos y cuatrimestres. Cada receta contiene una subreceta `MAIN`, en la que se crea el directorio de salida de dicha sección, y recetas para las diferentes secciones (temario, prácticas...) de la misma. De esta forma, puede verse qué contiene cada asignatura desde la lista de subrecetas.

# EDICIÓN DEL `MAKEFILE`

**No se aceptará ninguna PR que edite las instrucciones, macros o funciones del `Makefile`, pues se consideran actualizaciones de mantenimiento. En cualquier caso, las discusiones sobre su estado siempre son bienvenidas y se trabajará sobre ellas.**
 
Sigue la siguiente lista para crear nuevas instrucciones make:

- **Crea una nueva subreceta:** Si la asignatura sobre la que estás trabajando no tiene una subreceta que englobe el documento que quieres compilar, añádela en la lista de subrecetas.
  - Ponle a la subreceta un nombre con la estructura `ASIGNATURA_CONTENIDO`. Por ejemplo, `PDOO_TEMARIO` o `LMD_EJERCICIOS`.
  - Coloca la subreceta detrás de la subreceta `MAIN_ASIGNATURA` en orden alfabético.
- **Crea una orden de compilación:** A menos que se trate de una orden sencilla, como pueden ser `cp` o `mv`, utiliza una de las funciones que ofrece el script.
  - Si la función que buscas no existe, escríbela a mano y especifícalo en la PR. Nosotros nos encargaremos de incluirla en el `Makefile`.

**No se aceptará ninguna PR que contenga cambios en el `Makefile` que produzcan errores.**