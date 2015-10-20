# Pruebas Funcionales
## Registrar Hoja de Vida
Ciclo | Fecha Inicio 
:-- | :--: 
**Identificador de la prueba** | C3-R2
**Nombre** | Registrar información de blog
**Descripción** | El artista puede hacer entradas en el blog de su portafolio (Experiencias de él, similar a un blog normal), igualmente los clientes del MarketPlace podrán ver el Blog del Artista.
Usuario | jh.rubiano13
**Pasos** | **Creación de una entrada**
Paso 1 | Autenticarse como Artista.
Paso 2 | Seleccionar la opción **My Blog**.
Paso 3 | Se mostrará todas las entradas del Blog.
Paso 4 | Seleccionar la opción **New Entry**
Paso 5 | Establecer el título y entrada del Blog, la cual soporta texto en formato **HTML**
Paso 6 | Presionar la opción **Save Entry**
**Comentarios** | Al realizar el almacenamiento de la entrada del Blog, se direccionará al usuario (Artista) al listado de entradas del mismo.
**Pasos** | **Vista de un Blog**
Paso 1 | Ingresar a la hoja de vida del artista.
Paso 2 | Seleccionar la opción **Artist Blog/view**
Paso 3 | Se listarán las entradas del artista.


## Búsqueda por artista
Ciclo | 3
:-- | :--: 
**Identificador de la prueba** | C3-R5
**Nombre** | Búsqueda por artista
**Descripción** | Un cliente puede buscar artistas por nombre en el Marketplace.
Usuario | se-busto
**Pasos** | **Buscar artistas**
Paso 1 | Dirigirse al botón de búsquedas avanzadas y hacer clic.
Paso 2 | Seleccionar el botón de búsqueda por artista.
Paso 3 | Ingresar el nombre del artista a buscar y hacer clic en search.
Paso 4 | Se despliega un listado numerado con los nombres de los artistas encontrados.
Paso 5 | Hacer clic sobre el nombre de algún artista encontrado.
Paso 6 | Se despliega la hoja de vida del artista, en la cual se encuentran los enlaces a sus obras y blog.
**Resultado** | Se efectuó la búsqueda usando la palabra clave "artista". Se arrojaron los resultados y se redirige al perfil del artista de manera correcta.


## Calificación de Obras de Arte
Ciclo | 3
:-- | :--: 
**Identificador de la prueba** | C3-R6
**Nombre** | Calificar Obra de Arte
**Descripción** | Un cliente registrado en el marketplace puede calificar una obra de arte que se encuentre en el catalogo de la tienda.
Usuario | lf.mendivelso10
**Pasos** | **Calificar una Obra**
Paso 1 | Autenticarse como Cliente.
Paso 2 | Pulsar la opción **Rate** de alguna de las obras de artes presentadas en el catalgo.
Paso 3 | Se mostrará una ventana modal con la referencia de la obra de arte y un selector de estrellas.
Paso 4 | Seleccionar la cantidad de estrellas a calificar para la obra de arte.
Paso 5 | Se pulsa la opción **Send** para enviar la calificación.
Paso 6 | Se mostrará una mensaje de confirmación de la calificación.
**Condiciones** | Al terminar el usuario regresará al catalogo y solo cuando actualice la vista, se cargará la calificación. Además, si intenta calificar varias veces, el sistema solo registrará un única vez. 
**Resultado** | La prueba es aceptada, cumple con toda los pasos y condiciones dispuestas. 