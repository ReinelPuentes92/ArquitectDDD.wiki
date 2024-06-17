- Las pruebas unitarias consisten en probar ciertas funciones o áreas de nuestro codigo de forma aislada del resto. De esta forma se comprueba que ante una serie de entradas el resultado obtenido es el que se espera.

- Las pruebas unitarias deben ser automatizadas de forma que segun se va programando se va construyendo una bateria de pruebas que en un futuro nos aseguran que el codigo siga funcionando tras modificaciones, refactorizaciones, mantenimientos, etc.

# Caracteristicas de las pruebas unitarias
- Debe ser automatizable.
- Debe tener control sobre todo el codigo que se esta probando.
- Se puede ejecutar en cualquier orden (no debe depender de que se haya ejecutado otro test previamente).
- Se ejecuta en memoria (no requiere disco duro, bases de datos o un servicio web).
- Devuelve siempre el mismo resultado.
- Se ejecuta rápidamente.
- Testea una unica funcionalidad.
- Es facil de leer y entender.
- Es facil de mantener.
- Puedes confiar en el.

# Requisitos de las clases  de P.U
- El atributo [TestClass]: Obligatorio en cualquier clase que contenga métodos de prueba unitaria.
- El atributo [TestMethod]: Indica que un determinado método es una prueba unitaria.

# Estructuras de las P.U
- **Arrange:** Donde se inicializan los objetos necesarios para la ejecucion del codigo.
- **Act:** Donde se eejcuta el método que se va a probar y se obtiene el resultado.
- **Assert:** Donde se comprueba que el resultado obtenido es el esperado.

# Nombre de los métodos de las P.U
El nombre de la prueba unitaria debe representar lo que hace realmente la prueba, sin tener que revisar la prueba en si. Se recomienda utilizar el formato [Método]_[Escenario]_[ResultadoEsperado]

Ejemplo: ProcesarRetiro_CuandoMontoEsMayoAlSaldo_SaldoInsuficiente

# Recomendaciones
- Al crear una clase de prueba, el nombre debe seguir el formato [NombreClase]Test: UserTest, CustomerTest.
- Los métodos de prueba no deben tener parámetros.
- los métodos de prueba deben ser de tipo Void.
- Finalmente, se debe tener en cuenta que una prueba unitaria solo debe probar una funcionalidad especifica, si la prueba se complica por los distintos flujos que se tienen que probar, quiere decir que el método bajo prueba no sigue el principio de responsabilidad única.