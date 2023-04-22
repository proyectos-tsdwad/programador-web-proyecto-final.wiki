## Analisis proyecto anterior

En este documento se presenta el análisis del proyecto integrador del módulo Full Stack, año 2022, desarrollado por el Grupo 16. La propuesta presentada consistió en un sitio web de una biblioteca pública donde se puede consultar el catálogo de libros disponibles, filtrar mediante diferentes opciones (nombre, autor, género, etc) y también la posibilidad en el caso de que seas socio, de reservar un ejemplar para luego poder retirarlo del lugar por un tiempo determinado. Existirá una sección de tienda donde la biblioteca comercializa productos seleccionados. La página contará con login de parte del usuario y de parte del administrador.

Funcionalidad por roles:
- Administrador: Puede administrar el stock de los productos disponibles tanto para alquiler como para venta (consultar, agregar, editar, eliminar), puede consultar la información de los usuarios registrados, el estado de su suscripción y su historial de préstamos/venta como así también establecer las condiciones que tienen que cumplir los usuarios para poder realizar préstamos o compras.
- Usuario: Puede consultar el catálogo mediante diferentes filtros, puede gestionar su suscripción a la biblioteca, alquilar y comprar productos y además ver su historial de préstamos/compra.
Para el desarrollo del proyecto se han aplicado las siguientes tecnologías: HTML, CSS, BOOTSTRAP, JAVASCRIPT, Python, MySQL, Git, Github.. 

Se escogió Scrum  como marco de gestión del proyecto, las prácticas de programación y las técnicas de desarrollo de software. Esta metodología encaja en la clasificación de metodologías ágiles.

Se especificaron  los puntos que conforman el ciclo de desarrollo de software, especificación de requerimientos, análisis, diseño e implementación. 

Se trabajó en un ambiente de desarrollo semejante al de producción para así garantizar un despliegue limpio, lo más posible libre de errores, y funcionalmente aceptado tanto por el administrador como los usuarios.

### FRONTEND

Se realizó una etapa de diseño donde se utilizó Figma para armar diferentes prototipos. Se realizó la identidad de la marca, un logo y la selección de la paleta de colores junto a las imágenes e información necesarias.

El frontend se desarrolló con HTML, CSS y JavaScript  y se hosteo en Github pages. Se logró crear la semántica en todas las páginas de la aplicación web.Así como la navegación funcional, el agregado de estilos CSS responsive junto con el framework Bootstrap.


Características desarrolladas:


- Signup, Login y Formulario de contacto

   Para las secciones se realizaron formularios con sus respectivas validaciones realizando el control mediante javascript y css. Los errores son mostrados mediante mensajes insertados de acuerdo al input ingresado. 
En el login  los datos ingresados son almacenados para ser utilizados en el localstorage y localsesion.


- Dashboard administrador 

   Se desarrolló el dashboard del administrador en el cual se pueden ver los libros registrados y sus movimientos recientes, administrar el stock de libros. También se puede ver los usuarios registrados y sus actividades recientes.

- Catálogo de libros

   Se desarrolló la sección donde podemos visualizar todos los libros disponibles en la biblioteca, a su vez podemos seleccionarlos filtrando mediante diferentes géneros. 

- Libros

  Para cada libro se desarrolló su respectiva vista, la cual tiene una página donde se muestran los detalles del mismo, la opción de reserva  y una sección de libros recomendados.


### BACKEND
Se hizo uso del sistema de gestión de bases de datos relacional MysQL junto con Python en el marco del patrón MVC (Modelo-Vista-Controlador).

**MODELO DE BASE DE DATOS**

- Se logró diseñar el modelo de datos conceptual (DER): entidad, atributos y cardinalidad.
- Se diseñó el modelo de datos lógico (Modelo Relacional) a partir del DER.
- Se diseñó el diagrama de clases: Relaciones.
- Se creó script de la base de datos.
- Se creó el CRUD en SQL: select - insert - update - delete - JOIN
- Se crearon clases con Python.
- Se crearon casos de uso para cada modularización.


