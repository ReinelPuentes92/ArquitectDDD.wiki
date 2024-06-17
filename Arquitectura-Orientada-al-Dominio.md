# Arquitectura Orientada al Dominio
- Esta compuesta por 3 capas Application Layer, Domain Model, Infraestructura
- Proporcionar una base consolidada para un tipo concreto de aplicaciones. "Aplicaciones empresariales complejas".
- Este tipo de arquitectura es empleada para aplicaciones que cuya vida es relativamente larga y que tiene un alto volumen de cambios evolutivos.
- Permite un mantenimiento de la aplicacion relativamente facil, con la actualizacion o la sustitucion de tecnologias y framewroks/ORMs por otras versiones.
- El objetivo es que todo se pueda realizar con el menor impacto posible sobre el resto de la aplicacion.
- La comunicacion entre capas se seraliza a traves de interfaces y se mapean por medio de inyeccion de dependencias.

# Microservicios (DDD)
- El microservicio solo debe cumplir un unico fin.
- Hace referencia a los problemas como dominios.
- Describe areas con problemas independientes como contextos delimitados.

![image](https://github.com/ReinelPuentes92/ArquitectDDD/assets/56853061/f6f42b68-9239-4058-ad7f-605be76cd91a)

Cuenta con las siguientes Capas:

1. Capa de Infraestructura de datos: COmunicacion con la persistencia con el gestor de datos.
Data: Conexion a Base de datos
Interfaces: Metodos Crud
Repository: Implementacion de las interfaces, metodos CRUD

2. Capa de dominio: Representa los concpetos, reglas, informacion de negocio. La persistencia no se delega en esta capa.
Entidades: Entidades de negocio, Limites de contexto (Microservicio)
Interface: Definicion de los metodos de negocio
Core: IMplementacion de las interfaces, logica de negocio

3. Capa de aplicacion : Define los trabajos que el software debe realizar. Este novel debe mantenerse. No contiene reglas de negocio ni conocimientos. Coordina la gestion de tareas y delega trabajo.
DTO: Objetos de transferencia de datos
Interface: Definicion de los metodos de Aplicacion
Main: -Implementacion de las interfaces & gestion de cuestion tecnicas
      - Gestion de excepciones
      - Manejo de Transacciones
      - Transformacion de Objetos

4. Capa de Servicio
Web Api : Servicios HTTP Rest
- CORS
- Inyeccion de dependencias
- Seguridad JSON Web Token
- Swagger

5. Capa Transversal
Common: Clases base, interface & funciones comunes.
Mapper: mapeo de objetos (DTO / Entidades & Viceversa)
Logging: Trazabilidad (Stack trace)

# Arquetipo

![image](https://github.com/ReinelPuentes92/ArquitectDDD/assets/56853061/a61b0ee3-e871-4a55-9003-f8ac1b4c4059)

# Métodos de extensión
- Los métodos de extensión, como su nombre indica, son métodos adicionales.
- Los métodos de extensión permiten inyectar métodos adicionales sin modificar, derivar o recompilar la clase, estructura o interfaz original.

