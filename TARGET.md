## General
Desde un principio hemos querido desarrollar este proyecto para que sea facilmente escalable. Es por ello por lo que incluimos la siguiente estructura general

![Estructura general usuarios](https://github.com/nullxx/EclipseTracker/blob/master/wiki/assets/images/estructura_usuarios.png?raw=1)

Los administradores tendrán 3 niveles:
* Administrador supremo: Puede acceder a toda la información recopilada en esa instancia (con multiples entidades).
* Administrador general: Puede acceder a la información de una entidad concreta (con  múltiples grupos).
* Administrador grupo: Puede acceder a la información de un grupo (con múltiples alumnos).

Con el objetivo de entender estos roles podemos poner como ejemplo una universidad:
- El A. supremo y general sería el gestor del sistema (probablemente el mismo director o directiva del centro).
- El A. grupo sería un profesor que puede crear y terminar sesiones (con un identificador único) donde puede añadir a sus alumnos.
## Requerimientos básicos 

### CLIENTE (EXTENSION ECLIPSE - JAVA)
Recolecta información de todo tipo.
- Stático
    - [x] Detalles de cada proyecto en el que se trabaja (nombre, lenguaje, etc) (?).
    - [ ] ~~Lista de dependencias externas (quizás mejor analizarlo en el servidor)~~
- Eventos
    - [ ] Teclas pulsadas.
    - [ ] Cambio de archivos.
- Requiere procesar información
    - [ ] Tiempo invertido en cada archivo.
    - [ ] Cada uno de los anteriores incorpora una marca temporal (unix time).

### SERVIDOR (Localizado en UD - nodejs - SQL)
Recibe la información del cliente
- [x] Testing
- Express (http routing)
    - [x] Authorization (Bearer token)(dashboard para admin o cliente para usuario)
    - [x] Rutas recibir datos del cliente
    - [ ] Rutas para procesar datos (estadísticas).
    - [x] Rutas para perfil (edición, privacidad, etc)
- Dashboard (React)
   - [ ] *
- Elastic search (o alternativas)
   - [ ] Consutar
