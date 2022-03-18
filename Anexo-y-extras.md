# Conclusion

## Desarrollo individual

Como se ha explicado en la seccion de problemas encontrados, el desarrollo de una aplicacion unitaria, al menos en mi caso, resulta de una tarea algo mas compleja, puesto que no tiendo a ser inpulsivo con las decisiones y analisis y no tengo el punto de otra persona que me contradiga o simplemente me hada ver las cosas desde otro punto de vista. Ademas de una parte importante que es que del diseño UX UI no son para nada un punto donde me sienta comodo.
Sin embargo como punto positivo recalcar que al ser una persona sola no se generan conflitos en el repositorio.

## Imagen y usabilidad

En cuanto a la imagen y la usabilidad de la aplicacion se ha buscado dar una imagen sencilla facil de comprender y comoda de usar, que facilite a los usuarios usar nuestra aplicacion de cara a que no necesiten tener un conocimiento demasiado grande de lo que supone la aplicacion.

se han buscado una escala de colores que resultara agradable y atractiva para los usuarios, intentando hacer asi la aplicacion mas estetica ya que siendo sinceros lo determinante a la hora del exito de una aplicacion son su estetica, comodidad de uso y funcionalidades.

# Mapa de navegación

![Mapa de navegacion](https://i.ibb.co/tLPrMvx/imagen-2022-03-18-051407.png)

Desde las ventanas de login y registro podremos navegar entre ellas, una vez hagalos login accederemos por defecto a la pagina de inicio, desde ella se nos abriara el desplazamiento al resto de vistas de la app, desde cualquieras de las vistas donde nos aparezcan post de usuarios podremos navegar a sus perfiles clickando en su nombre o a la cadena de ese post clickando en la fecha de publicacion o en las respuestas que tiene en la parte inferior.

Desde las paginas de lanzamientos y ofertas tendremos la opccion de ir a la pagina web del vendedor para que podamos adquirir el producto o verlo mas en detalle, esta nueva ventana no sustituira en la que estemos navegando para evitar asi que el usuario abandone nuestra aplicacion.

# Despliegue de la aplicacion

Para el despligue de la aplicacion bastaria con descargar el repositorio en el equipo, ya sea de manera manual o a traves de git

`git clone https://github.com/IamUnder/SNKRS.git`

Una vez tengamos el proyecto en el equipo habra que montar la base de datos, para ello poodemos usar una base de datos mongo que tengamos en nuestro equipo, usar la que se proporciona de docker en la carpeta _Database_ del proyecto o usar una gratuita de [MongoDB Atlas](https://www.mongodb.com/atlas/database)

Una vez esto realizado esto habra que copiar el archivo .env de la carpeta _Backend_ y completarlo con nuestros valores.

Ademas si queremos poder utilizar la funcion de subir imagenes, necesitaremos de crear un proyecto en firebase y pegar el fichero json que descargemos con los credenciales dentro de la carpeta _Backend/Confid_ con el nombre de firebase.json

Una vez realizado esto bastara con que realicemos los comandos para levantar cada una de las partes, siendo estos:

 - Frontend 
`npm run serve`

 - Backend 
`npm start`