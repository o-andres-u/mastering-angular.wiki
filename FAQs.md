Esta página es para empezar a incluir un conjunto de elementos que sean necesarios resolver desde un contexto general a Angular 2 como arquitectura entre otros y que posiblemente nos podamos acercar a una persona de PSL luego de que tengamos un mayor contexto de Angular 2.

-----------------------------------------------

**1.** El decorador _@Component_ tiene un atributo _styleUrls_ para definir los estilos que van a utilizar los componentes de dicha directiva. Es buena práctica tener archivos _.css_ para cada directiva o es mejor tener un _.css_ global a todo el proyecto ?

**RTAs:**
- **Pedro Luis Patrón Espitia:** Bueno, personalmente lo que hago, es tener un archivo por css por componente, de esa manera cuando hay que hacer modificaciones a los estilos se a que archivo ir, teniendo siempre cuidado de colocarles nombres de espacio a cada uno, así no colisionan los estilos para ningún componente. Así que si, es mejor tener un archivo de estilos por componente. Y un archivo de estilos base para los estilos que se comparten en toda la aplicación. 
*Sugiere leer sobre _shadow DOM_*


***

**2.** En la raíz del proyecto se puede tener el archivo _tsconfig.json_ junto con todos los archivos _.ts_ lo cual ocasionara que en la transpilación se generen allí mismo los archivos _.js_ y _.js.map_. Otra estrategia es tener en la raíz del proyecto una carpeta _ts_ donde estarán el _tsconfig.json_ y los _.ts_ y se puede indicar que la transpilación genere los archivos _.js_ y _.js.map_ en una carpeta _js_ al lado de la carpeta _ts_. Cual de las 2 estrategias es mejor ?

**RTAs:**
- Alejo : Para mi lo mejor seria tener una carpeta con los archivos .ts y que en la misma se generen los .js y .js.map, la opcion de generar los mismos en otra no me parece mala idea lo unico que pienso es que como por ahora apenas estamos conociendo las funcionalidades de los archivos de configuraciòn puede que tengamos algunos problemas utilizando esta configuracion a al hora de desplegar la aplicacion aunque como todo ... esto es de intentar y estrellarnos hasta cogerle el golpe.
- **Pedro Luis Patrón Espitia:** Tengo un directorio donde tengo todos lo componentes de la app y allí
components y luego dentro de cada una un nuevo component por cada módulo, todo en un solo punto (mejor lejible)

***

**3.** Cual es una adecuada estrategia de organización de los archivos del proyecto ? ej: una carpeta _components_ para los _ts_ que son _directivas_, otra _services_ para los _servicios_, otra _model_ para los _ts_ que son de las _clases_ y otra _view_ para los _html_.

**RTAs:**
- **Pedro Luis Patrón Espitia:** 
-- Filtros: visualización de la info
-- Servicios
-- Model
-- Components
--- View
--- Css
--- Test  (*_spect)

***

**4.** Los archivos dentro de la carpeta _node_modules_ y _typings_ se consideran archivos compilados y no deberían subirse debido a que el _npm install_ los crea. Esto mismo debería hacerse con los archivos _.js_ y _.js.map_ debido a que son generados por la transpilación ?

**RTAs:**
- o-andres-u: Pienso que los JS sí deben subirse ya que son los que utilizan las páginas HTML. Es como si se subieran los .less que tiene Loggro y no se subieran los .css. TypeScript nos ayuda a traducir código, pero el que realmente se usa es el JS.
- Alejo: al igual que Oscar pienso que si se deberian de subir porque nosotros en este momento tenemos configurado el ambiente para que transpile automaticamente los ts y genere los js, pero se puede dar el caso en que no se tenga esta configuracion y al descargar el proyecto no correria adecuadamente, o quizas alguien solo quiere descargar y ejecutar.
- **Pedro Luis Patrón Espitia:** no se trackean.

***

**5.** Los _atributos_ de las clases deberían ser públicos o privados ?

**RTAs:**
- o-andres-u: Pienso que debe ser lo más similar posible a la POO. TypeScript está hecho para favorecer la POO, por lo tanto deberíamos usar las mismas prácticas.
- o-andres-u: Hice la prueba colocando los atributos como privados y se pueden acceder desde los componentes como si fueran públicos.
- **Pedro Luis Patrón Espitia:** personas que no viene de backend no les importa mucho, pero las que si lo viene si lo son mucho. (Personal) Hay algo raro aca, en la medida se trabajé se resolverá.

***

**6.** Cual es la mejor práctica de utilización de string con comilla simple ('), comilla doble (") o comilla ondulada (`) ?

**RTAs:**
- **Pedro Luis Patrón Espitia:** 
--templeating--
`hola soy ${nombre}`;
nombre = 'pedro';
"hola soy pedro"

***

**7.** Cuando se realiza un _import_ en un archivo _.ts_ es posible importar cada elemento o importar todos los elementos con asterisco (*). Cual es la mejor práctica ? Hay algo de malo que se haga con asterisco (*) ?

**RTAs:**
- **Pedro Luis Patrón Espitia:** No existe, (no esta seguro, toca mirar).

***

**8.** Cual es la última versión de Angular 2? Como se instala con el npm? Como se configura en el package.json? Se debe importar como 'angular/core' o '@angular/core'?

**RTAs:**
- **Pedro Luis Patrón Espitia:** No sabe una diferencia clara entre las 2. La versión actual de Angular 2 es 2.4.8 y ya están sacando la 4.x.x

***

**9.** ¿Cuál es la diferencia entre ~ y ^ para las versiones de las dependencias?

**RTAs:**
- **o-andres-u:** En el siguiente link está la respuesta https://docs.npmjs.com/files/package.json#dependencies
