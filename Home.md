# Trabajo práctico 1

**Isec**
**PP6 2018**
**Profesor: Carlos Gorosito**
**Alumna: Silvia Martelo**

## ¿Qué es Markdown (MD)?
**Markdown** es un lenguaje desarrollado en 2004 por John Gruber, que permite añadir facilmente estilo, imágenes y enlaces a un simple documento de texto y, también es una herramienta de software que convierte el lenguaje en HTML válido. Por lo tanto, al utilizar la sintaxis de Markdown, se producen archivos que pueden ser legibles como texto plano y que a la vez están listos para ser formados en otras plataformas. 

## ¿Qué relación tiene MD con HTML?
**Markdown** se relaciona con **HTML** porque es un método rápido para generar lenguaje html, o sea, el éxito principal de **Markdown** radica en que transforma a la perfección el texto que escribimos en lenguaje html, por ello es sencillo de editar y fácil de leer, permitiendo además ahorrar tiempo, ya que resulta mucho más sencillo a la hora de introducir contenido.

## ¿Cómo se construyen en el lenguaje Markdown, las siguientes opciones de textos/documentos?
##   `Títulos` 

   # Título nivel 1 (h1)
   ## Título nivel 2 (h2)
   ### Título nivel 3 (h3)
   #### Título nivel 4 (h4)

## Párrafos
Para crear párrafos, se debe separar el texto mediante una línea en blanco (pulsando dos veces intro). Como sucede con HTML, Markdown no soporta dobles líneas en blanco, así que si intentas generarlas éstas se convertirán en una sola al procesarse.

¡Bienvenidos!  


Hoy aprenderemos sobre el lenguaje Markdown. 

## Citas (Blockquotes)
Las citas se generan utilizando el carácter mayor que > al comienzo del bloque de texto.

   > Este es un trabajo práctico de práctica profesionalizante.
    
   > Ejemplo de Citas.

## Viñetas (numeradas y sin numerar) 
Markdown soporta la creación de listas ordenadas y sin ordenar.

####    Lista numerada (ordenada)
Para crear listas ordenadas se debe utilizar la sintaxis de tipo: “número.” 1. y también se pueden anidarlas o combinarlas.
Para generar listas anidadas dentro de otras, simplemente hay que añadir **cuatro espacios en blanco antes del siguiente *, - o + 

    1. Elemento de lista 1
    2. Elemento de lista 2
        - Elemento 1 de lista 2
        - Elemento 2 de lista 2
    
#### Lista desordenada
Para crear listas desordenadas se utiliza * asteriscos, - guiones, o + símbolo de suma.

* Un elemento de la lista desordenada
- Otro elemento de la lista desordenada
+ Y uno más

        
## ¿Cómo se generan caracteres de código, e insertamos código de otro lenguaje descriptivo o de programación? 
Markdown convierte el texto marcado con tres acentos abiertos (```) al principio y al final en un bloque de código.
Por ejemplo:
```javascript
    <script type="text/javascript">
        document.write("¡Hola, mundo!");
    </script>
````
```html
    <html>
  <head>
    <title>Hola Mundo</title>
  </head>
  <body>
	¡Hola Mundo!
  </body>
</html>
````
## ¿Cómo se inserta un hipervínculo?
Una dirección web (URL) se convierte automáticamente en un enlace:
    https://www.linkedin.com/

Además se pueden crear enlaces HTML más complejos con la siguiente sintaxis:
[abrir gmail](https://www.gmail.com)

También se pueden escribir enlaces en dos estilos con formato de referencia:
[Snapchat][1] es una red social.
[1]: https://www.snapchat.com

[Snapchat] es una red social.
[Snapchat]: https://snapchat.com

## ¿Cómo se inserta una imágen?
Una imágen se inserta casi de la misma manera que un hipervínculo, sólo con la diferencia que se agrega un caracter de exclamación ( ! ) al principio de la pareja de corchetes que definen el nombre del enlance. También se puede añadir un título alternativo entrecomillándolo al final de la ruta. Este sería el título mostrado al dejar el cursor del mousse sobre la imagen.

![Marilyn por Andy Warhol (Revista de arte)](https://i2.wp.com/www.revistadearte.com/wp-content/uploads/2018/01/marilyn-andy-warhol-museum-pittsburgh-CaixaForum-Madrid.jpg?fit=3569%2C3521&ssl=1)

![Marilyn por Andy Warhol (Revista de arte)](https://i2.wp.com/www.revistadearte.com/wp-content/uploads/2018/01/marilyn-andy-warhol-museum-pittsburgh-CaixaForum-Madrid.jpg?fit=3569%2C3521&ssl=1 "Marilyn por Andy Warhol")

## Referencias bibliográficas:
 - https://markdown.es/sintaxis-markdown/
 - https://programminghistorian.org/es/lecciones/introduccion-a-markdown
 - https://joedicastro.com/pages/markdown.html#mark11

