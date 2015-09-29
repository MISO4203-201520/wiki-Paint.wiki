# Pruebas Funcaionales
## Registrar Hoja de Vida
Ciclo | Fecha Inicio 
:-- | :--: 
**Identificador de la prueba** | C2P1
**Nombre** | Crear hoja de vida de artista
**Descripción** | El artista una vez logeado en el sistema, debe ir a la opción de la hoja de vida y crear una con la información personal. Posteriormente, debe salvar la información. Se espera que vuelva a entrar para verificar que esta haya quedado correcta. Igualmente, debe agregar un registro de educación y de experiencia.
Usuario | artistaV5
**Pasos** | 
Paso 1 | hacer clic en el botón Resume del catalogo.
Paso 2 | llenar los datos personales del artista.
Paso 3 | hacer clic en guardar.
Paso 4 | entrar de nuevo a la hoja de vida.
Paso 5 | agregar un registro de experiencia/educacion.
**Comentarios** | Se logra persistir correctamente la información. Por tanto se crea correctamente la hoja de vida del artista. Con respecto al registro de experiencia o educación, este no se esta visualizando una vez se da clic en agregar. Para verificar si guardo, es necesario refrescar la página.


## Calificar Artista
Ciclo | Fecha Inicio 
:-- | :--: 
**Identificador de la prueba** | C2P2
**Nombre** | Calificar Artista
**Descripción** | Cuando un cliente este viendo el perfil del Artista, debe pulsar la opción de "Rate" para calificar al artista, la calificación dada por el mismo se debe incluir en el promedio de calificación recibido por el artista y se debe evidenciar en el perfil del Artista..
Usuario | cliente3
**Pasos** | 
Paso 1 | Cliente pulsa en el enlace de un artista descrito en una obra de arte
Paso 2 | Se Pulsa el boton "Rate" para calificar el artista.
Paso 3 | Una vez se ha abierto el modal, se califica con una valor entre 1 a 5 al artista.
Paso 4 | Se Pulsa el boton "Send" para enviar la calificación 
Paso 5 | Se espera la notificación que se calificado al artista, y Se actualiza la vista para ver el cambio.(Nota: no se hace el cambio de forma inmediata, porque se puede recibir N peticiones al tiempo).
**Comentarios** | Se logro exitosamente la operación.
