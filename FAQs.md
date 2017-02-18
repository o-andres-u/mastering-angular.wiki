Esta página es para empezar a incluir un conjunto de elementos que sean necesarios resolver desde un contexto general a Angular 2 como arquitectura entre otros y que posiblemente nos podamos acercar a una persona de PSL luego de que tengamos un mayor contexto de Angular 2.

-----------------------------------------------

**1. El decorador *@Component* tiene un atributo *styleUrls* para definir los estilos que van a utilizar los componentes de dicha directiva. Es buena práctica tener archivos *.css* para cada directiva o es mejor tener un *.css* global a todo el proyecto ?**

**RTAs:**

**2. En la raíz del proyecto se puede tener el archivo *tsconfig.json* junto con todos los archivos *.ts* lo cual ocasionara que en la transpilación se generen allí mismo los archivos *.js* y *.js.map*. Otra estrategia es tener en la raíz del proyecto una carpeta *ts* donde estarán el *tsconfig.json* y los *.ts* y se puede indicar que la transpilación genere los archivos *.js* y *.js.map* en una carpeta *js* al lado de la carpeta *ts*. Cual de las 2 estrategias es mejor ?**

**RTAs:**

**3. Cual es una adecuada estrategia de organización de los archivos del proyecto ? ej: una carpeta *components* para los *ts* que son *directivas*, otra *services* para los *servicios*, otra *model* para los *ts* que son de las *clases* y otra *view* para los *html*.**

**RTAs:**

**4. Los archivos dentro de la carpeta *node_modules* se consideran archivos compilados y no deberían subirse debido a que el *npm install* los crea. Esto mismo debería hacerse con los archivos *.js* y *.js.map* debido a que son generados por la transpilación ?**

**RTAs:**
- o-andres-u: Pienso que los JS sí deben subirse ya que son los que utilizan las páginas HTML. Es como si se subieran los .less que tiene Loggro y no se subieran los .css. TypeScript nos ayuda a traducir código, pero el que realmente se usa es el JS.

**5. Los *atributos* de las clases deberían ser públicos o privados ?**

**RTAs:**
- o-andres-u: Pienso que debe ser lo más similar posible a la POO. TypeScript está hecho para favorecer la POO, por lo tanto deberíamos usar las mismas prácticas.

6.