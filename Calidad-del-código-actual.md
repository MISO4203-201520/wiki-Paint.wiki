# Análisis del código actual - Sonar

En el presente apartado se muestra versión a versión la calidad de código del proyecto, haciendo uso de la herramienta de análisis de código estatico SonarQube. A continuación se presentan los resultados obtenidos:

Versión 1.0.0

![Versión 1.0.0](https://raw.githubusercontent.com/MISO4203-201520/wiki-Paint/master/Documentos/Calidad%20de%20C%C3%B3digo/ArtMarketPlace-code-version-1.0.0.png)

## 1. Documentación
Esta métrica indica que porcentaje del código ha sido documentado o cuenta con comentarios, todo esto siguiendo la regla definida en el SonarQube de mínimo un 25% de densidad de comentarios por archivo.

La densidad es calculada según la siguiente formula:

Densidad de líneas de comentarios = Líneas de comentarios / (Líneas de código + Líneas de comentarios) * 100

El porcentaje de documentación para el proyecto es de 68.8 %. Sin embargo se puede encontrar que en muchos de los archivos existen comentarios con valores auto generados que no describen el código, lo que cual incrementa el porcentaje de documentación sin que este sea real.

## 2. Líneas de código
De acuerdo con los resultados de Sonar, las líneas de código aumentaron a 3.739, las cuales se distribuyen de la siguiente manera:
* 2.917 líneas Java
* 570 líneas de JavaScript
* 252 líneas web

Una vez finalizados los requerimientos del ciclo 1, se tiene la siguiente distribución:
* 89 ficheros
* 356 métodos
* 19 directorios
* 63 clases

Como se esperaba aumentaron considerablemente las líneas de código del proyecto con respecto a la versión base anterior, dado que en este momento se está cerrando el primer ciclo de desarrollo.

## 3. Duplicados
De acuerdo al informe de duplicados se identifica dentro de los resultados que 456 líneas de código están categorizadas como duplicadas, esto quiere decir el 13.9% del total de líneas de código.

Aunque el porcentaje es alto, realizando una inspección de los incidentes reportados notamos que la gran mayoría de estos duplicados representan métodos set y get de atributos con mismo tipo y nombre que se encuentran en diferentes entidades y DTOs. Por otra parte existe otro grupo de líneas duplicadas que corresponden a sentencias iguales que comparten diferentes archivos .js pero que son necesarias para la implementación. 

Debido a lo anterior, dichas repeticiones son necesarias y no expresan realmente malas prácticas de programación. 

## 4. Complejidad
La Complejidad Ciclomática es una métrica de software que proporciona una medida cuantitativa de la complejidad lógica de una aplicación, a partir del número de caminos independientes dentro de un fragmento código y la cota superior del número de pruebas que se debe realizar para asegurar que se ejecuta cada sentencia al menos una vez.

Su proponente, Thomas McCabe define los siguientes puntos referencia para la evaluación del código, sin embargo, esto están sujetos al contexto de la aplicación, los objetivos de la organización propietaria del producto y el tipo de aplicación.

|Valor|Interpretación|
|---|---|
|1-10|Sencillo, sin mucho riegos|
|11-20|Medianamente complejo, con un riesgos moderados|
|21-50|Fragmentos complejos, con medio-alto riesgo|
|51-Infinito|Fragmentos inestables, con altos riesgos.|

En ese orden de ideas y de acuerdo con el análisis realizado por la herramienta de análisis de calidad de código, el resultado de la Complejidad Climatica del MarketPlace de Obras de Arte es excelente, dado que: 

* La complejidad en métodos al obtener una puntación de 1.8, refleja que son sencillos y sin muchos riesgos, lo que conlleva a una facil mantenibilidad de la aplicación.
* La complejidad en clases es de 5.6, que refleja una estructura clara, facíl de comprender y con pocas estructuras que puedan conllevar a fallos de la aplicación.
* En cuanto a la complejidad fichero, un puntaje de 6.2 señala que la estructura del proyecto en términos de su organización es sencilla, que tiene claramente definido directorios según funciones y que conlleva a que la aplicación de fácil compresión, mantenibilidad y prueba.

## 5. Deuda Técnica
Sonar nos permitió analizar las siguientes métricas respecto a la deuda técnica del proyecto mp-art

* **SQALE Rating:** Según las métricas de calidad de SonarQube calculadas según SQALE (Software Quality Assessment based on Lifecycle Expectations), el proyecto tiene una calificación de A que indica que es un proyecto de calidad con poca deuda técnica. La escala se encuentra entre A como mejor nota y E como peor nota.

* **Technical Debt Ratio:** El proyecto tiene un porcentaje de deuda técnica de 0.8%. Calculado según el esfuerzo requerido para corregir malas prácticas de desarrollo y el tamaño del proyecto en líneas de código. 

* **Issues:** En el proyecto existen 77 evidencias de malas prácticas de desarrollo y baja calidad de código.
  * **Blocker:** No existen evidencias bloqueantes que hagan que el producto no se pueda usar en producción.
  * **Critical:** Existen 6 evidencias críticas que pueden generar un comportamiento inesperado en producción pero sin afectar la integridad del producto.
  * **Major:** 54 evidencias tienen un gran impacto en el desarrollo del producto debido a su complejidad ciclomatica.  
  * **Minor:** 14 evidencias que impactan poco en el desarrollo del producto como convenciones y estándares de nombres.
  * **Info:** Existen 3 evidencias que no están clasificadas en las anteriores categorías debido a que no se sabe que impacto pueden generar al proyecto.  
  * **Debt:** 1 día se demoraría el arreglo de todas las evidencias encontradas que reflejan las malas prácticas de desarrollo existentes en el proyecto mp-art.

La mayoría de deuda técnica que se debe corregir tiene que ver con mantenibilidad y modificabilidad del código fuente, es decir que tan fácil se puede modificar el código existente y agregar nuevas funcionalidades. Otro aspecto a corregir es la confiabilidad del sistema. Se deber corregir evidencias que posiblemente generar comportamiento no predecible en ejecución. 


## 6. Cobertura del código
Sonar permite identificar y evaluar el código para conocer la cobertura actual. En especial el MarketPlace de Obras de Arte cuenta con 56 pruebas unitaria localizadas en la carpeta `src/test/java/co/edu/uniandes/csw/artmarketplace/tests`. Estas pruebas se distribuyen en cada una de las entidades desarrolladas hasta el momento. Además, por cada entidad se presentan tanto pruebas unitarias de lógica y de persistencia. Como es posible observar por cada archivo existen al rededor de 7 pruebas unitarias, estas son:

1. `createXXXTest()`
2. `getXXXsTest()`
3. `getXXXTest()`
4. `deleteXXXTest()`
5. `updateXXXTest()`
6. `getXXXPaginationTest()`
7. `findByName()`

Para cada una de estas pruebas, se obtuvo un resultado adecuado, 100 % de las pruebas son exitosas. Vale la pena mencionar que hasta el momento, la cobertura del código se enfoca solo en un CRUD básico.

Por otro lado, las pruebas unitarias se ejecutaron con un tiempo promedio de 3.7 segundos (s). Donde el mayor tiempo se presenta con las pruebas de persistencia de la entidad Artista, con un valor de 1.1 s; mientras que la persistencia de la entidad Obra de arte tiene un tiempo de ejecución de 194 ms.