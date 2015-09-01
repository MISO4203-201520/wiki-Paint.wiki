# Vista Funcional

![](https://dl.dropboxusercontent.com/u/37766465/Diagrama%20de%20casos%20de%20uso.png)
Figura 1. Diagrama de Casos de Uso 

Este diagrama nos muestra los diferentes casos de uso identificados para el sistema con los cuales interactúan los diferentes actores del sistema (Artista, Cliente y Administrador). Se puede apreciar que dichos actores además de tener diferentes casos de uso asociados, tienen en común el registro de usuario, inicio y la finalización de sesión.

![](https://dl.dropboxusercontent.com/u/37766465/Diagrama%20de%20Componentes.png)
Figura 2. Diagrama de Componentes

La aplicación se compone de 3 componentes de software como se puede apreciar en el diagrama, un componente web (HTML, Js) que se encarga de la presentación, un componente logic (JavaEE, JPA) que se encarga de la lógica de negocio y persistencia y finalmente un componente de Base de datos donde se va a persistir la información resultado del negocio.

# Vista de Despliegue

![](https://dl.dropboxusercontent.com/u/37766465/diagramaDespliegue.png)
Figura 3. Diagrama de Despliegue

De acuerdo con el diagrama, existe un servidor de aplicaciones Glassfish versión 4.0, en el cual se encuentran desplegadas las capas web y lógica de la aplicación. Este servidor se comunica con un servidor de base de datos Postgresql versión 9.3. Por otra parte, los usuarios se comunican con la capa web por medio de REST, HTML 5 y JavaScript.

# Vista de Desarrollo

![](https://dl.dropboxusercontent.com/u/37766465/Diagrama%20de%20paquetes.png)
Figura 4. Diagrama de Paquetes

En este diagrama puede verse la capa lógica y la capa web de la aplicación. En la capa web se encuentran los servicios ofrecidos actualmente para el manejo de artistas, obras de arte, carrito de compras, clientes y usuarios. Estos servicios permiten entre otras funcionalidades básicas, hacer login de acuerdo con un rol registrado. Para ello, también se utilizan las funcionalidades de autenticación de shiro. Por otra parte, en la capa lógica se encuentra un API de 4 interfaces que son implementadas por EJBs para el manejo de artistas, obras de arte, carrito de compras y clientes. Así mismo, se encuentran las entidades y DTOs destinados al acceso a la base de datos del marketplace. En el paquete de persistencia cabe resaltar la existencia de una clase abstracta para las operaciones CRUD, de la cual extienden 4 clases para el manejo persistente de artistas, obras de arte, carrito de compras y clientes.