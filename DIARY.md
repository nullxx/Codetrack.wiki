# 26/10/2020 - Estructura general servidor
Hoy me he dedicado a la parte del servidor. Este va a ser un monolito en [NODEJS](https://nodejs.org/es/) utilizando principalmente el framework [express](https://expressjs.com/es/).

El proyecto se constituye de los `router`, los `controllers` y las `librerías`.

* Los `router`: Forman parte de `express` y se encargan de las rutas.
* Los `controller`: Son una serie de funciones que ejecutarán los `routers`.
* Las `librerías`: Algorítmos...

Para almacenar todos los secrets e información no-publica he creado un archivo `.env` que almacenará toda esta información y nunca será subida a ningun repositorio porque siempre deberá estar ignorada por git. Para definir tu propio `.env` mira el ejemplo de `.env.example`

Comits asociados:
* General server structure ([c039b4e399fd413995bf42ac4a8c24106c18c837](../../commit/c039b4e399fd413995bf42ac4a8c24106c18c837))