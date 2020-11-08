# Estructura general servidor
Hoy me he dedicado a la parte del servidor. Este va a ser un monolito en [NODEJS](https://nodejs.org/es/) utilizando principalmente el framework [express](https://expressjs.com/es/).

El proyecto se constituye de los `router`, los `controllers` y las `librerías`.

* Los `router`: Forman parte de `express` y se encargan de las rutas.
* Los `controller`: Son una serie de funciones que ejecutarán los `routers`.
* Las `librerías`: Algorítmos...

Para almacenar todos los secrets e información no-publica he creado un archivo `.env` que almacenará toda esta información y nunca será subida a ningun repositorio porque siempre deberá estar ignorada por git. Para definir tu propio `.env` mira el ejemplo de `.env.example`

Comits asociados:
* General server structure ([c039b4e399fd413995bf42ac4a8c24106c18c837](../commit/c039b4e399fd413995bf42ac4a8c24106c18c837))

# Test
Hoy he creado unos pocos test, creado su entorno y actualizado las acciones de github para que me corra los test cada vez que se haga push.
Los test son muy importantes.

Comits asociados:
* auth.utils.test ([6dedbf85a3b32c6e1bd60c3aa8e690c2ea423e8a](../commit/6dedbf85a3b32c6e1bd60c3aa8e690c2ea423e8a))
* Test file.utils.test ([85e75897049eff24e49bad047ca6b7bf6e3881f5](../commit/85e75897049eff24e49bad047ca6b7bf6e3881f5))
* Github actions ([f9c317ac6ed8da93974382218b6b383e0f9e4720](../commit/f9c317ac6ed8da93974382218b6b383e0f9e4720))

# File uploads
Almacenamiento entre la base de datos y el file system. El archivo se guarda en el sistema de archivos y esta información se guarda en la base de datos.

# Validation
Para tener un mejor control de la información para la REST API he usado un modulo `express-validator` para validar todos los inputs de esta.