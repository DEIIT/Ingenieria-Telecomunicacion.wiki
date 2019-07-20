# ARCHIVOS

## TIPOS DE ARCHIVOS

- Se permiten todos los archivos que no estén contemplados en el [`.gitignore`](https://github.com/DEIIT/Ingenieria-Informatica/blob/master/.gitignore).
- Dicho archivo podrá ser editado a discreción de los administradores del repositorio.

## NOMBRES DE ARCHIVOS

- Los nombres de archivo deben seguir la sintaxis `[Tema/Práctica] [#] - [Título]`. Por ejemplo, `Tema 6 - Funciones`, `Práctica 6 - Newton Raphson`.
- Los nombres de archivo **nunca** llevarán un identificador de su asignatura, para eso está el árbol de carpetas.



# CONTENIDO DE LOS ARCHIVOS

## CABECERA

La cabecera de todos los archivos debe seguir la siguiente estructura:

```
<center><h1>NOMBRE DE LA ASIGNATURA</h1></center>
<center><b>[#]º Ingeniería Informática - [1<sup>er</sup>/2º] cuatrimestre - [Rama]</b></center>
```

- El nombre de la asignatura debe ir siempre en mayúscula.
- La sección `[#]` indica el número de curso en el que se imparte dicha asignatura.
- La sección `[1<sup>er</sup>/2º]` indica el cuatrimestre. Ambas opciones pueden ser:
  - `1<sup>er cuatrimestre`
  - `2º cuatrimestre`
- La sección `[Rama]` está reservada para las asignaturas de 4º curso o del segundo cuatrimestre de 3º. Consulta las ramas existentes en la [guía de código de asignaturas](https://github.com/DEIIT/Ingenieria-Informatica/wiki/C%C3%B3digos-de-asignaturas).
- **DEBE HABER TRES LÍNEAS EN BLANCO ENTRE LA CABECERA Y LA PRIMERA SECCIÓN DEL DOCUMENTO.**

## PIE DE PÁGINA

El pie de página de todos los archivos debe seguir la siguiente estructura:

```
<p align="center">
   <b>Este repositorio es fruto del esfuerzo de los estudiantes de la Universidad de Granada</b></br>
   <a href="http://deiit.ugr.es/"><img width="200" height="80" src="https://imgur.com/1lXPd4l.png"></a>
</p>
```
- **DEBE HABER TRES LÍNEAS EN BLANCO ENTRE LA ÚLTIMA SECCIÓN DEL DOCUMENTO Y EL PIE DE PÁGINA.**

## SECCIONES

- Las secciones de una sola `#` quedan reservados para el título del archivo.
  - En las páginas de la wiki se pueden crear varias secciones de una sola `#`, ya que el título de la página se muestra fuera del documento.
  - Dicho título debe ir precedido de tres líneas en blanco.
- Las secciones deben ir precedidas y sucedidas de una línea en blanco.
- Las secciones deben contener un número que identifique su apartado dentro del archivo, nunca el índice del archivo dentro del repositorio.
- Cada nivel de subseccionamiento debe ir precedido de una `#` más. Por ejemplo: `## 2 - Definiciones`, `### 2.3 - Placa base`, `#### 2.3.2 - El procesador`.

## PÁRRAFOS

- Los párrafos deben ir separados entre sí por un espacio en blanco y nunca deberán contener sangría de primera línea.
- La longitud recomendada de un párrafo está entre 3 y 20 líneas. 
- Cada párrafo debe explicar una idea o un concepto. Si un párrafo se alarga demasiado, se ha de intentar dividirlo en varios para diferenciar sus ideas.
- Los párrafos de una sola línea deben estar escritos de la forma más resumida posible.
- Se evitarán en todo momento las [líneas huérfanas y viudas](https://es.wikipedia.org/wiki/Viuda_y_hu%C3%A9rfana).

## PIEZAS DE CÓDIGO SIMPLE

- Las piezas de código simple son aquellas que se introducen en el interior de un párrafo.
- Deben incluirse dentro de formato de código simple los siguientes elementos:
  - Caracteres o símbolos a los que se refiere el texto, sin precederlos de `el carácter` o entradillas similares.
  - Nombres de palabras reservadas, funciones, variables u otros elementos de código.
  - Ejemplos de piezas de texto (como es el caso del primer subpunto).

## PIEZAS DE CÓDIGO COMPLEJO

- Las piezas de código son aquellas que se introducen fuera de un párrafo
- Deben ir precedidas y sucedidas por una línea en blanco.
- Deben ir precedidas de tres caracteres ``` ``, que pueden contener el lenguaje en el que se escribe dicho código justo después.
- Los scripts deben ir precedidos de su título, que va precedido de seis `#`.
  - Éstos son los únicos en los que se puede (y debe) no dejar una línea en blanco precedente.
- Los ejemplos de entrada y salida en consola no deben venir declarados en ningún lenguaje.
  - Las entradas en consola van precedidas de `$` y un espacio.
  - Las salidas de consola van precedida de dos espacios.
- Para piezas de código de una línea o varias líneas que del mismo tipo, se prefiere preceder cada línea de cuatro espacios en blanco a usar la sintaxis ```codigo` ``.

## LISTAS

- Los elementos de las listas se declaran mediante `-`, nunca mediante otro carácter.
- Las listas no deben contener espacios en blanco entre el párrafo anterior y su primer elemento a menos que se cumplan alguna de las siguientes excepciones:
  - La lista y el párrafo son independientes el uno del otro.
  - El primer elemento de la lista es la primera línea de una sección.
- Todos los elementos de la lista deben acaban con su signo de puntuación correspondiente.
- La jerarquía de elementos debe crearse con únicamente dos espacios en blanco.

## TABLAS

- Las tablas deben seguir dos estructuras:
  - **Organizacion vertical:** Se declaran los elementos de las columnas EN MAYÚSCULA en la cabecera.
  - **Organización horizontal:** No existe cabecera, todos los elementos deben ir declarados **en negrita**, incluidos los de la cabecera.
- El formato de las tablas se especifica sólo con tres `-` y `:` en las posiciones que corresponda.
- Si una columna no fuera lo suficientemente ancha, se debe añadir `&nbsp;` a ambos lados de la cadena de su cabecera para ampliarla
  - El número de espacios declarados a ambos lados debe ser idéntico.
- Si una tabla consta de una columna de términos y otra de definiciones, la de términos debe ir declarada `como código` si se trata de elementos informáticos o **en negrita** para cualquier otro concepto.
  - En ambos casos, la columna de términos debe ir centrada y la de descripciones o definiciones sangrada naturalmente.

## IMÁGENES

- Deben tener la mayor resolución posible y estar o subidas a imgur o enviadas al correo del propietario.
- Una pull request con imágenes recibirá unos links correctos a dichas imágenes que tendrá que reemplazar antes de ser aprobada.

## OTROS ELEMENTOS A TENER EN CUENTA

- El símbolo `→` sólo debe utilizarse para las definiciones iniciales de las órdenes en los archivos de prácticas. En otros casos, se usará `:` y **en negrita** tal y como ocurre en el elemento superior de esta lista.