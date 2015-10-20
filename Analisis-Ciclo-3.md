# Análisis y Diseño de los Requerimientos
Cada uno de los integrantes realizó un análisis y diseño de los requerimientos del ciclo 3 indicando los siguientes aspectos:

* ID del requerimiento 
* Requerimiento
* Descripción
* Componentes a modificar
* Actividades y Estimación
* Mockups


ID | C3-R1
:-- | :--: |
**Requerimiento** | Formulario de pago.
**Descripción** | Debe permitir en el formulario varios medios de pago: tarjeta débito, crédito, PSE y paypal. Debe dar feedback al usuario: un mensaje sobre el resultado del pago (simulando que el pago se hizo).
**Componentes a modificar** | **Front End:** Payment.svc.js, Payment.mod.js, Payment.ctrl.js, Pay.tpl.html. **Services:** PaymentService.java. **Back End:** PaymentEntity.java, PaymentPersistence.java, PaymentTypeEnum.java, PaymentLogic.java, PaymentConverter.java.
**Mockups** |  ![](https://github.com/MISO4203-201520/wiki-Paint/blob/master/Documentos/Mockups/C3-R1/1-M.PNG),
![](https://github.com/MISO4203-201520/wiki-Paint/blob/master/Documentos/Mockups/C3-R1/2-M.PNG)



ID | C3-R2
:-- | :--: |
**Requerimiento** | Registrar información de blog.
**Descripción** | El artista puede hacer entradas en el blog de su portafolio (Experiencias de él, similar a un blog normal).
**Componentes a modificar** | **Front End:** artist.ctr.js. artist.svc.js, artist.mod.js, artist.tpl.html. **Services:** ArtistServiceTest.java, ArtistService.java **Back End:** ArtistEntity.java, ArtistDTO.java, ArtistConverter.java, ArtistLogic.java, ArtistLogicTest.java, ArtistPersistenceTest.java.
**Mockups** |  ![](http://s4.postimg.org/5hrvjzhp9/req2.png)


ID | C3-R3
:-- | :--: |
**Requerimiento** | Gestionar material gráfico de la obra.
**Descripción** | Una obra de un artista puede ser expuesta en la galería mediante imágenes, videos o textos, estos deben ser utilidad para ser presentados en el catálogo de producto o en la galería del artista. De acuerdo a cada tipo, el sistema debe ajustar su vista para presentar el contenido en cuestión.
**Componentes a modificar** | **Front End:** artwork.mod.js, catalog.tpl.html, artistCatalog.tpl.html. **Testing:** ArtworkLogicTest.java, ArtworkPersistenceTest.java, ArtworkServiceTest.java. **Back End:** ArtworkEntity.java, ArtworkConverter.java, ArtworkDTO.java, ArtworkGaleryItemEntity.java (Nuevo, ArtworkGaleryItemConverter.java (Nuevo, ArtworkGaleryItemDTO.java (Nuevo)
**Mockups** |  ![](http://s1.postimg.org/pgn7acbn3/req3.png)

ID | C3-R4
:-- | :--: |
**Requerimiento** | Búsqueda por clasificación de obras: El Marketplace debe ofrecer al comprador un servicio de búsqueda por clasificación de obras. (Arte moderno, arte contemporaneo, etc).
**Descripción** | Búsqueda por clasificación de obras: El Marketplace debe ofrecer al comprador un servicio de búsqueda por clasificación de obras. (Arte moderno, arte contemporaneo, etc).
**Componentes a modificar** | **Front End:** artwork.svc.js, catalog.ctrl.js, search.tpl.html. **Services:** ArtworkService.java **Back End:** IArtworkLogic.java, ArtworkLogic.java, ArtworkPersistence.java, ArtworkEntity.java **Testing:** ArtworkLogicTest.java, ArtworkPersistenceTest.java
**Mockups** |  ![](http://s14.postimg.org/ai4rsni2p/req34.png)


ID | C3-R5
:-- | :--: |
**Requerimiento** | Búsqueda por artista.
**Descripción** | El Marketplace debe ofrecer al comprador un servicio de búsqueda por artista.
**Componentes a modificar** | **Front End:** artwork.svc.js, catalog.ctrl.js, search.tpl.html. **Services:** ArtworkService.java **Back End:** IArtworkLogic.java, ArtworkLogic.java, ArtworkPersistence.java, ArtworkEntity.java **Testing:** ArtworkLogicTest.java, ArtworkPersistenceTest.java
**Mockups** |  ![](http://s7.postimg.org/p83mt8zff/req5.png)

ID | C3-R6
:-- | :--: |
**Requerimiento** | Calificación de Obras.
**Descripción** | Un comprador dentro del Marketplaces puede hacer calificar una obra de un artista, y dicha calificación se debe almacenar en la base de datos.
**Componentes a modificar** | **Front End:** artwork.mod.js, artwork.svc.js, catalog.ctrl.js, catalog.tpl.html. **Services:** ArtworkService.java. **Back End:** IArtworkLogic.java, ArtworkLogic.java, ArtworkPersistence.java,ArtworkEntity.java, ArtworkConverter.java, ArtworkRatingEntity.java(Nuevo),ArtworkRatingPersistence.java(Nuevo),ArtworkRatingConverter.java(Nuevo),IArtworkRatingLogic.java(Nuevo), ArtworkRatingLogic.java(Nuevo). **Pruebas:** ArtworkLogicTest.java,ArtworkPersistenceTest.java, ArtworkServiceTest.java, ArtworkRatingLogicTest.java(Nuevo),ArtworkRatingPersistenceTest.java(Nuevo).
**Mockups** |  ![](http://s21.postimg.org/6csrt3r9j/req6.png)