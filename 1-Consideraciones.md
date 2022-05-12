_En este capitulo explicaremos cuestiones de diseño, alcance del proyecto entre otras cuestiones._

## Consideraciones
Se mencionan en este apartado algunas consideraciones de diseño:
1. El portfolio es **único**, con esto nos referimos a que el portfolio esta diseñado a que se puede implementar uno por vez, es decir no fue planteado que haya múltiple usuario y que cada usuario con su login pueda traer toda la información que haya cargado. Si no que es un portfolio que puede ser accedido por múltiples usuarios y editado también por múltiple usuarios pero nuestra base de datos almacena información de un único usuario. Con esto nos referimos también al alcance del proyecto.

2. Se intentó utilizar todas las herramientas con respecto al framework Angular es decir, se utilizó data binding, formularios reactivos, routing, servicios y se utilizaron interceptor y Guard para la autentificación del front-end. Estas cuestiones te verán en ítems posteriores. 

3. Si bien se implemento un formulario de _Contactame al final de la pagina_, este forumulario es solamente un template sin funcionamiento al momento de la fecha. 

### Metodología de diseño
Al igual que en el back-end nuestro proyecto lo dividimos en las siguientes partes:
* Usuario: Esta referido a los datos personales
* Educación: Datos académicos.
* Experiencias: Datos de la experiencia personal.
* Skills: Habilidades que también esta subdividido en Idioma y Lenguajes de programación.

Además de estos que están muy vinculado a los datos que están en en back-end, también tenemos otras partes:
* Bara de navegación superior.
* Login.
* footer. 
### Educación
Al igual que en el back-end, aquí explicaremos una parte que es la Educación ya que las otras 4 partes se trato de la misma manera.
En el UML de abajo se muestra como estan vinculados nuestros componentes en la seccion de Educación.

![UMLEDUCACION - Página 1](https://user-images.githubusercontent.com/86896491/168139777-8b1a2f7e-370a-4861-98d1-2f6289ea701b.png)

Para sintetizar en los sectores mencionados vamos a tener un componente que se va a encargar de instanciar el servicio para obtener los datos del back-end a traves de las APIs creadas. En este caso el componente **Educacion** que a su ves este componente se comunicara con un componente que mostrara el template de un item de la Educacion; y esto lo hara la veces que sea necesario para poder mostrar toda la información recibida. Su componente es para el caso del sector de la educación es **ItemEdu**. 

También por otro lado tendremos un componente que se encargara de presentar el formulario para cargar un  item nuevo o para editar un item existente, para este caso el componente se llamara **AddEdu**.


En la tabla de abajo especificamos los nombres de los componentes segun su funcionamiento.

|  Componente	|  Componente principal	| Componente template 	| componente formulario 	|
|---	|---	|---	|---	|
|  	Educacion|Educacion  	|  ItemEdu	|  AddEdu	|
|  Experiencia	|  Experiencia	|ItemExp  	|NewExp  	|
|  Usuario	|Acercade y Header  	|  btn-lapiz	| btn-edit-lapi 	|
|  Skills	|Skills1  	|idioma y Skills1(lenguaje de programacaion, el template se encuentra en Skills1)  	| Add-Lang y Add-Prog 	

