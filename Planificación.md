# Estudio de otras necesidades.
## Aplicaciones similares.

Obviamente en primer lugar hay que hablar de que al funcionar bajo un esquema "twitter style" podemos usar esa misma plataforma, sin embargo nos encontrariamos en un arena mucho mas general y no tan expecifica y sin el resto de opciones que brindaremos a nuestros usuarios.

Luego centrandonos en los dos grupos de usuarios que usaran nuestra aplicacion nos encontramos con que desde el punto de vista de los runners, se encuentras subforos en grandes foros como Forocoches, taringa y demas, donde esos post raramente son actualizados regularmente para solventar las dudas en cuanto al calzado que puedan tener nuestros usuarios.

Desde el punto de vista del otro grupo de usuarios los "sneakerheads" no encontramos con aplicaciones de compraventa y de listado de colecciones tales como GOAT o StockX, pero en ambas nos encontramos que si estos usuarios quieren comprar o vender al no poder hacerlo de usuario a usuario se topan con comisiones muy altas por parte de estas paginas y hace la experiencia desagradable para los usuarios.

Por parte de ambos grupos con la carracteristica de aviso de proximos lanzamientos nos encontramos con algunas en el mercado como "HEAR MVMNT" sin embargo ni esta ni niguna de las aplicaciones que he encontrado estan basadas en españa, esto hace que sea molesto, ya que las fechas en los lanzamientos no coinciden y algunos modelos son exclusivos de determinado pais.

## Mejoras en el proyecto

Dicho todo lo anterior en punto previo la intencion de la aplicacion seria incorporar todo lo bueno de las paginas anteriormente citadas en un unico punto comun para hacerles a nuestros usuario su hobbie de la manera mas comoda posible.

De tal manera que apotaremos un foto basado en el twitter style totalmente enfocado al tema del calzado con diversas opciones de publicacion en funcion de lo que busque nuesto usario. 
Una seccion de coleccion donde el usuario podra puntuar las zapatillas y compartir esa lista con sus amigos.
Un apartado de compra venta que ponga diractamente en contacto a los usuarios buscando el mejor precio para ambos si que nuestra aplicacion coga una tasa por intermediaria.

Todas estas caracteristicas se veras resaltadas al encontrase dentro de la misma app, la cual contara con un diseño atractivo y con una buena usabilidad que permita a nuestros usuarios usar la aplicacicacion en cualquier lugar y momento


# Estudio del usuario.

Para la realicaicon del estudio de usuario vamos a apoyarnos en en los perfiles de usuarios y las historias de estos.


## Perfiles de usuarios

![perfil de usuario runner](https://i.ibb.co/Nj9sRVv/runner.png)


![perfil de usuario sneakerhead](https://i.ibb.co/341y3Gp/sneakerhead.png)


## Historia de usuarios

Como usuario runner:
* Quiero poder ver las opiniones de otros usuarios para encontrar el modelos adecuado para mi.
* Quiero poder trackear los precios del modelo que me interesa para encontrarlo al mejor precio posible.

Como usuarios snearkead:
* Quiero poder comentar los nuevos lanzamientos
* Quiero poder tener listada mi coleccion para compartirla con otros usuarios.
* Quiero poder tener una seccion de compra/venta sencilla y direccta de usuario a usuario

# Mapa de historias de usuario.

![Mapa historias de usuario](https://i.ibb.co/BzkMVYg/mapa-Usuario.png)


# Necesiades tecnicas y calidad.
## Hardware

Para la ejecucion de la aplicacion en produccion seria necesario un hosting para cada parte de la aplicacion(front, back y base de datos). El cual puede ejecutarse en cualquier servidor compatible con Docker ya que es como se proporcionara el proyecto cuando este en su version final.

## Software y tecnologias utilizadas

**Lenguajes de programacion**

Para los lenguajes de datos del proyecto se ha optado totalmente por Javascript tanto en front como en back, usando NodeJS junto con Express para formalizar el backend y en la parte del front se ha usando VueJS con sus respectivos addons haciendo especial incapie en bootstrap para la contruccion de la web.

En el front ademas de Vue se ha utilizado HTML5 y CSS3

**Base de datos**

Para la base de datos se ha obtado por una base de datos no relacional, tambien denominadas NoSQL, en este caso MongoDB, debido a que para la estructura de almacenamiento de los mensajes nos ofrece un sistema mas sencillo.

**Servidor**

Para el desarollo del proyecto se han utilizado los servidores que tanto back como front, traen prestablecidos, para la base de datos se ha hosteado una maquina docker en propio equipo.

Finalmente el despliegue no ha sigo posible ya que como se explica no ha sido posible en las plataformas gratuitas, y la ejecucion del scraping daba problemas en una raspberry pi 2

**Entorno de desarrollo**

Para la hora de la programacion todo se ha realizado desde Visual Studio Code. Los graficos usados tanto en web como en la documentacion han sido realizados en Adobe Photoshop, y para el testeo de la aplicacion se ha usado el navegador web Opera GX.

# Metodologia de desarrollo

Para la metodologia de desarollo se ha obtado por una metodologia **"Waterfall"** o **cascada**, en la cual las etapas se han organizado de arriba a abajo, de tal manera que la aplicacion se ha dividido en sus principales funciones y se han ido desarrollando una a una.
Al terminar cada etapa se ha realizado una comprobacion del proyecto para ver si esa funcion ha sido terminada antes de empreder la siguiente. De tal manera que se obteniene un producto final antes de proceder a la correccion de errores o de la introduccion de nuevas funcionalidades que no estaban dispuestas inicialmente.
Las etapas en las que se ha divido el proyecto son las siguientes:

![Etapas de metodologia](https://i.ibb.co/phZV5dr/imagen-2022-02-11-143055.png)