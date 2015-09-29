# Análisis y Diseño de los Requerimientos
Cada uno de los integrantes realizó un análisis y diseño de los requerimientos del ciclo 2, indicando los siguientes aspectos:

* ID del requerimiento 
* Requerimiento
* Descripción
* Componentes a modificar
* Actividades y Estimación
* Mockups


ID | C2-R1
:-- | :--: |
**Requerimiento** | Búsqueda por precio: El Marketplace debe ofrecer al comprador un servicio de búsqueda por rangos de precios.
**Descripción** | Búsqueda por precio: El Marketplace debe ofrecer al comprador un servicio de búsqueda por rangos de precios.
**Componentes a modificar** | **Front End:** artwork.svc.js, catalog.ctrl.js, search.tpl.html. **Services:** ArtworkService.java. **Back End:** IArtworkLogic.java, ArtworkLogic.java, ArtworkPersistence.java, ArtworkEntity.java. **Pruebas:** ArtworkLogicTest.java,ArtworkPersistenceTest.java.
**Mockups** |  ![](http://s12.postimg.org/c6mtdxvkt/req1.png)



ID | C2-R2
:-- | :--: |
**Requerimiento** | Galería de obras por artista.
**Descripción** | Galería de obras: Un artista cuenta con una galería de obras donde únicamente se presentan aquellas obras que son de su autoría. Esta puede ser accedida, bien sea por una búsqueda avanzada o al visualizar el perfil del Artista.
**Componentes a modificar** | **Front End:** catalog.ctrl.js, catalogArtista.tpl.html, artwork.svc.js. **Services:** ArtworkService.java. **Back End:** ArtworkEntity.java, ArtworkLogic.java, ArtworkPersistence.java, IArtworkLogic.java. **Pruebas:** ArtworkLogicTest.java,ArtworkPersistenceTest.java.
**Mockups** |  ![](http://s30.postimg.org/apdktx8g1/req2.png)


ID | C2-R3
:-- | :--: |
**Requerimiento** | Registrar comentarios por artista.
**Descripción** | El artista puede hacer comentarios sobre sus obras.
**Componentes a modificar** | **Front End:** catalog.tpl.html. **Services:** ArtworkService.java. **Back End:** RemarkEntity.java, RemarkDTO.java, RemarkConverter.java. **Pruebas:** RemarkTest.java.
**Mockups** |  ![](http://s23.postimg.org/siakubu7v/req3.png)

ID | C2-R4
:-- | :--: |
**Requerimiento** | Consultar información básica del artista.
**Descripción** | Consultar información básica del artista.
**Componentes a modificar** | **Front End:** artist.ctrl.js, resume.mod.js, app.js. **Services:** ArtistService.java **Back End:** IResumeLogic.java, ResumeLogic.java, ResumePersistence.java, ResumeConverter.java, ResumeDTO.java
**Mockups** |  ![](http://s2.postimg.org/b4k0btk55/req6.png)


ID | C2-R5
:-- | :--: |
**Requerimiento** | Registrar hoja de vida.
**Descripción** | Un artista puede registrar información en su hoja de vida(Información personal, donde ha estudiado, donde ha trabajado).
**Componentes a modificar** | **Front End:** app.js, index.html. **Services:** shiro.ini, ArtistService.java. **Back End:** IArtistLogic.java, ArtistLogic.java, ArtistEntity.java, ArtistPersistance.java.
**Mockups** |  ![](http://s7.postimg.org/759x2k063/req4.png)

ID | C2-R6
:-- | :--: |
**Requerimiento** | Calificación de Artista.
**Descripción** | Un comprador dentro del Marketplaces puede hacer calificación de un artista, y dicha calificación se debe almacenar en la base de datos.
**Componentes a modificar** | **Front End:** artist.ctr.js, artist.svc.js, artist.mod.js, artist.tpl.html. **Services:** ArtistService. **Back End:** ArtistEntity, ArtistDTO, ArtistConverter, ArtistLogic. **Pruebas:** ArtistLogicTest, ArtistPersistenceTest, ArtistServiceTest.
**Mockups** |  ![](http://s2.postimg.org/kz9rvx9a1/req5.png)