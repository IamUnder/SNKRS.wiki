# Wireframes

Los wireframes elaborados para la aplicación son los siguientes:

## Login / Registro

Las paginas de login y registro siguien la misma estructura

![Pagina de login / registro](https://i.ibb.co/yhLkb6p/Login-registro.png)


## Foro

Se encuentra como pagina principal de nuestra aplicación:

![Pagina de foro (inicio)](https://i.ibb.co/WkFjzNZ/foro.png)


## Perfil personal

El perfil personal cuenta con 3 modos de visualizacion:

### Perfil mensajes

Vista donde el usuario podra ver sus mensajes su repost ect..

![Perfil - mensajes](https://i.ibb.co/x74hmCN/perfil-mensaje.png)

### Perfil coleccion

Vista donde el usuario podra ver su colección y añadir modelos

![Perfil -  colección](https://i.ibb.co/4Y6TcnW/perfil-coleccion.png)

### Perfil compra/venta

Seccion donde los usuarios podran visualizar los productos que tenga ese usuario a la venta

![Perfil - compra/venta](https://i.ibb.co/gDvRbGq/perfil-ventas.png)


## Compra/venta

Seccion donde se visualiza todos los productos que venden los usuarios de tal manera que puedes buscar por el producto deseado con los filtros proporcionados

![Compra/venta](https://i.ibb.co/VpM3TJV/ventas.png)


## Lanzamientos

Pagina donde los usuarios podrane informarse de los proximos lanzamientos ademas de cosultar los precios de los modelos que deseen

![Lanzamientos](https://i.ibb.co/PrWDHNc/Lanzamientos.png)


# Mapa de navegación



# Estructura de color

Para la estructura de la aplicacion se ha obtado por una peleta de colores calidos con contrastes en azul para los botones enlaces y demas utilidades, de tal manera que al usuario de resulte comodo visualizar estas opciones.

![Paleta de colores](https://i.ibb.co/25SqcYM/imagen-2022-02-11-145052.png)

# Estructura base de datos

![estructura base de datos](https://i.ibb.co/jV8wM6J/imagen-2022-03-18-043206.png)

# Pantallas 

## Login / Registro

Las paginas de login y registro siguien la misma estructura tal como se indico en los wireframes

![Pagina de login](https://i.ibb.co/2yfPkzD/login.png)
![Pagina de registro](https://i.ibb.co/WBcXGdX/regsitro.png)

## Foro

Se encuentra como pagina principal de nuestra aplicación, es otra de las paguinas que han mantenido la estructura mas similar al diseño inicial:

![Pagina de foro (inicio)](https://i.ibb.co/MN3NzNs/inicio.png)


## Perfil personal

En el perfil personal cuenta se han obviado los 3 modos de visualizacion al no incorporarse las funciones como se detalla en el siguiente punto:

![Perfil - compra/venta](https://i.ibb.co/S6bP2hZ/perfil.png)


## Ofertas (Compra/venta)

Finalmente al no incorporarse la funcion de compraventa se ha obtado por atribuir su vista a la seccion de ofertas donde los usuarios pueden votar en relacion al precio de la oferta:

![Ofertas](https://i.ibb.co/PcWRy5L/ofertas.png)


## Lanzamientos

Vista que se cambio un poco para facilitar la lectura de los datos

![Lanzamientos](https://i.ibb.co/T4y97NX/lanzamientos.png)

## Pagina de post 

Pagina pagina la cual muestra el "hilo" entero del post seleccionado con sus respuestas y su padre

![post](https://i.ibb.co/NYq41RV/post.png)

# Problemas encontrados

Los problemas encontrados se pueden desarrollar en las siguientes categorias:

## Problemas de planteamiento

La aplicacion se planteo con una necesidades que en el proyecto final, siendo sinceros no se han visto satisfechas de modo total, ya que por la mala gestion de tiempo y proyectos personales ha sido imposible incluir funciones como la de la seccion de anuncios ya que esta, sin el chat no se veia de mucha utilidad.

## Problemas de despliegue

Al utilizar scraping web hace que el despliegue de este en plataformas gratuitas como heroku, AW3.... sea imposible de completar correctamente, ya que en estas maquinas no es posible que el navegador headless de puppeteer carge correctamente el javascript de las paginas, ademas de que con las pocas opciones que permitian ejecutarlo hacian que en determindas paginas el navegador fuera detectado como un bot y no dejara acceder al contenido

## Problema del desarrollo unitario

Al ser una sola persona desarrollando la aplicacion esto conlleva muchos cambios de plateamiento al no tener previamente una fase de analisis y discursion que suele ocurrir cuando se trata de un equipo donde las ideas se ponen en comun para plantear unos cimientos mas basicos. Ademas de cometerse errores que al ser de uno mismo no se suelen ver hasta que es demasiado tarde, en este caso podriamos resaltar el error de que la vista de los post, codigo que se repite muchisimo en toda nuestra aplicacion podria y deberia de haberse sacado a un componente externo para asi facilitar su reutilizacion.