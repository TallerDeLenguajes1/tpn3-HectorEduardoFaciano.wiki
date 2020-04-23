# Welcome to the tpn3-HectorEduardoFaciano wiki!

## 2.¿Qué es una wiki?¿Para que suele usarse? Investigue, como usar la wiki del github.  
* La wiki es una sección de nuestro repositorio.
* Se usa para diseñar la hoja de ruta de su proyecto, mostrar el estado actual y documentar mejor el software.
* Como usar la wiki...

Editando la primera página.
Vamos a https://github.com/login nos autenticamos con nuestro usuario de Github.

Una vez autenticados, en el menú Switch Context (debemos pulsar sobre él para desplegarlo) nos aparecerán los repositorios a los que pertenecemos.

Seleccionamos el repositorio al que queremos acceder:
Una vez hemos accedido al repositorio deseado, únicamente debemos seleccionar la opción donde pone Wiki. Entre paréntesis nos saldrán el número de páginas que contiene la Wiki concreta de ese repositorio.

El siguiente paso es crear nuestra primera página. Pulsamos el botón New Page y le damos el nombre que queramos:

Ahora ya podemos empezar a editar nuestra nueva página. En el siguiente ejemplo podemos ver cómo se edita una página (en modo Markdown) con diferentes componentes.
Los botones de la parte superior, nos ayudarán a que nos sea más fácil realizar la tarea.
Si no queremos usar los botones, en el modo de edición Markdown, podemos utilizar la siguiente sintaxis (el texto en cursiva es variable y en negrita fijo):
# Texto : Escribiría un título grande
## Texto : Este sería un título mediano
### Texto : Título pequeño
[[Nombre de la página a enlazar]] : Enlace a una página del Wiki
[Texto de enlace externo](http://www.destinodelenlace.com) : Enlace a un destino externo a la Wiki
![Texto alternativo a la imagen](http://www.destinoimagen.com/img/imagen.png) : Imagen y texto alternativo
**Texto** : Texto en negrita
_Texto_ : Texto en cursiva
xml
<tag>Codigo xml</tag>
: Esto escribiría un bloque de código XML
txt
Código en texto plano
: Esto escribiría un bloque de código en texto plano
+ Texto : Elemento de lista no numerada
– Texto : Elemento de lista no numerada
* Texto : Elemento de lista no numerada
1. Texto : Elemento de lista numerada
*** : Separador
> Texto : Bloque de texto

Histórico de la Wiki.
La Wiki de GitHub nos da la opción de consultar el histórico de cambios en la Wiki de nuestro repositorio. Para ello, pulsando en la opción del sub-menu Wiki History podremos ver la lista de las acciones realizadas en las páginas de nuestra Wiki, comparar versiones y recuperar cambios.

Clonar la Wiki en nuestro repositorio local.
Como no podía ser de otra manera, GitHub nos permite clonar la Wiki de nuestro repositorio en nuestro repositorio local. Esto nos permitirá trabajar sin conexión con todos los archivos.

Para ello pinchamos en el sub-menu Git Access, copiamos la url que nos aparece (en mi caso https://marlandy@github.com/autentia/mirepositorio.wiki.git) y tecleamos el siguiente comando (como usuario root):

$ sudo git clone https://marlandy@github.com/autentia/mirepositorio.wiki.git

## 3.  Diferencia entre memoria dinámica y estática. ¿Cuáles son las características de cada una? ¿En qué casos se debe usar cada una?
* La diferencia entre memoria dinámica y estática es que durante la ejecución de un programa en la memoria dinámica el tamaño de la estructura puede cambiar y en la memoria estática el tamaño de la estructura no cambia.
* Características
* * Memoria dinámica: Usa menos transistores. Es mas rápida. Requiere refresco (Cte. de fugas). Mas lenta y barata que la estática.
* * Memoria estática: Cada celda necesita 6 transistores. Retiene su valor mientras esté alimentada. Mas rápida y cara que la dinámica.
* El uso de memoria dinámica es necesario cuando no se sabe el numero exacto de datos o elementos a tratar y es asignada en tiempo de ejecución. Lo contrario sucede con la memoria estática, es asignada por el programador en tiempo de compilación cuando se conoce el numero de datos a tratar. 