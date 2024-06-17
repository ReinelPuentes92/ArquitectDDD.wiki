# **Principios de Diseño de APIS**

1. Las API REST se diseñan en funcion de los recursos (Cualquier tipo de objeto, datos o servicio a los que el cliente puede acceder).
2. Un recurso tiene un identificador, que es la URI que identifica de forma unica al recurso.
3. Los clientes interactuan con el servicio intercambiando representaciones de recursos (JSON como formato de intercambio).
4. Las API REST utilizan un modelo de solicitud sin estado. Las Solicitudes HTTP deben ser independientes y pueden ocurrir en cualquier orden, por lo que no es factible mantener informacion de estado transitoria entre solicitudes.

# **Tipos de Retorno de Acciones del Controlador **
1. Specific Type: Las acciones o metodos del controlador, de vuelven un tipo primitivo y complejo.
2. IAction Result: Son usados cuando se utilizan multiples tipo de retorno en una accion.
3. ActionResult<T>: Permite retornar un tipo de dato especifico