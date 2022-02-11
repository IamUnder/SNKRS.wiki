# Conclusion

## Desarrollo individual

## Imagen y usabilidad

# Mapa de navegación con pantallas

# Despliegue de la aplicacion

Para el despligue de la aplicacion bastaria con descargar el repositorio en el equipo, ya sea de manera manual o a traves de git

`git clone https://github.com/IamUnder/SNKRS.git`

Una vez tengamos el proyecto en el equipo habra que montar la base de datos, para ello poodemos usar una base de datos mongo que tengamos en nuestro equipo, usar la que se proporciona de docker en la carpeta _Database_ del proyecto o usar una gratuita de [MongoDB Atlas](https://www.mongodb.com/atlas/database)

Una vez esto realizado esto habra que copiar el archivo .env de la carpeta _Backend_ y completarlo con nuestros valores.

Una vez realizado esto bastara con que realicemos los comandos para levantar cada una de las partes, siendo estos:

 - Frontend 
`npm run serve`

 - Backend 
`npm start`