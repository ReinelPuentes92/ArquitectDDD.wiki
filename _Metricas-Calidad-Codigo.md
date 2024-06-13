* Las metricas de calidad de codigo son un conjunto de medidas de Software que brindan a los desarrolladores una mejor comprension del codigo que estan desarrollando.

* Al aprovechar las metricas de codigo, los desarrolladores pueden comprender que clases y/o métodos deben refactorizar o realizar pruebas más a fondo.

* Los equipos de desarrollo pueden identificar riesgos potenciales, comprender el desarrollo actual de un proyecto y realizar un seguimiento del progreso durante el desarrollo de software.

### Metricas de VS

* Maintainability Index
* Line of code
* Cyclomatic complexity
* Depth of inheritance
* lass couping

## Indice de mantenibilidad: 
Calcula un valor de indice entre 0 y 100, lo cual representa la relativa facilidad de mantener el código. Un valor alto significa una mejor mantenibilidad.
> Umbrales:
* entre 0 - 9 = rojo (Dificil de mantener)
* entre 10 - 19 = Amarillo (Medio de mantener)
* entre 20 - 100 = Verde (Facil de mantener)

## Complejidad ciclomatica:
Mide la complejidad estructural del código, Se obtiene calculando el numero de diferentes rutas de código en el flujo del programa. Un programa que tiene un flujo de control complejo o alto, requiere mas pruebas para lograr una buena cobertura de código y es menos mantenible.
> Umbrales
* Valores bajos menores a 50.

## Profundidad de herencia: 
Indica la cantidad de clases diferentes que se heredan entre sí, hasta la clase base. La profundidad de herencia es similar al acoplamiento de clases en que un cambio en una clase base puede afectar a cualquiera de sus clases heredadas. Cuanto mayor sea este número, mayor sera la herencia y mayor será la posibilidad de que las modificaciones de la clase base produzcan un cambio radical.
> Umbrales
* Valores bajos menores a 40.

## Acoplamiento de clases: 
Mide el acoplamiento a clases únicas a través de parámetros, variables locales, tipos de retorno, llamadas a metodo, etc. Un buen diseño de software dicta que los tipos y métodos deben tener una alta cohesión y un bajo acoplamiento. El alto acoplamiento indica un diseño que es dificil de reutilizar y mantener debido a sus muchas interdependencias con otros tipos.
> Umbrales
* valores bajos menores a 40.

## Líneas de Código: 
Indica el número exacto de líneas de código fuente que están presentes en su archivo fuente, incluidas las lineas en blanco. Esta métrica está disponible a partir de visual studio 2019 versión 16.4 y del paquete Microsoft.CodeAnalysis.Metrics(2.9.5).
> Umbrales
* 30 lineas por método.
