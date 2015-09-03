# Análisis del código actual - Sonar

En el presente apartado se muestra versión a versión la calidad de código del proyecto, haciendo uso de la herramienta de análisis de código estatico SonarQube. A continuación se presentan los resultados obtenidos:

Versión 1.0.0

![Versión 1.0.0](https://raw.githubusercontent.com/MISO4203-201520/wiki-Paint/master/Documentos/Calidad%20de%20C%C3%B3digo/ArtMarketPlace-code-version-1.0.0.png)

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
