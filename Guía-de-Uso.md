### Clonar el proyecto:
**git clone https://github.com/Victor-Landa/mongo.git**

### Dependencias usadas:
* express
* mongoose
* morgan
* ejs
* nodemon

### En tu consola ejecuta el comando `mongo` para iniciar mongo de manera local o ve a la carpeta donde tienes mongo instalado y abre el archivo mongo.exe

### Una vez que mongo esté iniciado de manera local debemos abrir una nueva consola (sin cerrar la de mongo) y dirigirnos a la ruta donde tenemos nuestro proyecto y ahí ejecutar:
`npm run dev` esto es para que funcione con nodemon

Una vez que hayamos iniciado nuestro proyecto en la consola donde ejecutamos `npm run dev` debemos de tener los mensajes **server on port 3000** y **DB conected**

Ahora podemos abrir el proyecto dirigiéndonos a **http://localhost:3000/**, dentro veremos una interfaz gráfica para agregar el nombre de una banda y algún álbum de ellos.

**Screenshot** https://images2.imgbox.com/a8/c4/hRIYNawc_o.png

Allí podemos agregar tantos datos como queramos.

**Screenshot** https://images2.imgbox.com/5d/bb/skhdqhUt_o.png

En la consola donde estamos corriendo nuestro proyecto veremos cada cambio reflejado.

**Screenshot** https://images2.imgbox.com/f5/32/DwbCowx9_o.png Esto lo hacemos gracias a la dependencia `morgan`

Los datos que hayamos metido los podemos actualizar, eliminar o cambiar su status.
Todo esto se guarda en una base de datos llamada crud-mongo, podemos verla escribiendo `show dbs` en la consola donde está corriendo mongo.

**Screenshot** https://images2.imgbox.com/de/00/b04XNNv1_o.png

Para entrar a la base de datos escribimos `use crud-mongo` después podemos ver la colección que tenemos con `show collections` , tendremos una llamada albums.

**Screenshot** https://images2.imgbox.com/b4/82/HUYjR1Rt_o.png

Podemos ver nuestros documentos haciendo la consulta `db.albums.find().pretty()` conforme editemos nuestros datos desde la interfaz gráfica se irán actualizando en la base de datos.



