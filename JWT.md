# Token
* Un token es una cadena de caracteres alfanumericos, que aparentemente no tiene un significado, sin embargo, tienen significado para el servidor o agente donde es emitido, ademas permite entender que usuario o persona esta tratando de acceder a la informacion

# JSON Web Token (JWT)
* Es un tipo de token el cual engloba una estructura, la cual puede ser desencriptada por el servidor y de esta forma, autenticarnos como usuarios de la aplicacion.

# Estructura de un JWT
* Header: Tipo de token, y algoritmo de encriptacion.
* Payload: Contiene datos de identificacion del usuario.
* Firma: Firma digital que es generada en la maquetacion del header y Payload y sirve para validar que el conetenido no haya sido alterado (header y el payload en base64 y despues encriptado).

# Como se utiliza JWT
* El JWT es utilizado para autenticar usuarios, para realizar esta tarea el usuario debe registrar el usuario y password mediante el login.
* Una vez el backend valida el usuario y la contraseña son correctos, este retorna un token al usuario.
* El token lo debe guardar el cliente. Dado que es necesario para autenticarse en cada uno de los recursos de consulta de informacion.
* El token por lo general es almacenado en cookies o en un local storage, y cuando se necesita enviar un request, este token es recuperado para enviarlo como un header.

# Ciclo de vida de un JWT

![image](https://github.com/ReinelPuentes92/ArquitectDDD/assets/56853061/ddc1f87c-8375-4697-b1a5-71eaf926ef4a)

1. El usuario requiere de una autenticacion tradicional con el servidor, es decir usuario y contraseña.
2. El servidor validará que los datos introducidos sean correctos y generará un Token.
3. El servidor enviará el Token al usuario y este lo tendra que almacenar de cualquier forma.
4. Una vez con el token, el usuario realiza una peticion al servidor, enviando en el header el token.
5. El servidor validara que el token sea correcto, desencriptandolo mendiante la misma llave que utiliza para encriptarlo.
6. Si el token es correcto, entonces el servidor retornara los datos solicitados.

# Para implementar JWT en una Web Api
1. Se debe crear una api de autenticacion.
2. Se debe generar el token de respuesta para asi realizar todas las peticiones.

