# JUnit EN LENGUAJE JAVA

## _**¿Qué es?**_

* JUnit es un framework (entorno de trabajo) de pruebas para la plataforma Java que permite realizar pruebas unitarias sobre código escrito o modificado en el lenguaje de programación Java o lenguajes que sean compatibles con Java. Por medio de JUnit se puede realizar de forma automatizada pruebas unitarias que permitan asegurar que los programadores no introducen regresiones en sus códigos fuente.

* Es decir, en función de algún valor de entrada se evalúa el valor de retorno esperado; si la clase cumple con la especificación, entonces JUnit devolverá que el método de la clase pasó exitosamente la prueba; en caso de que el valor esperado sea diferente al que regresó el método durante la ejecución, JUnit devolverá un fallo en el método correspondiente.

* En la actualidad herramientas de desarrollo como NetBeans y Eclipse cuentan con plug-ins que permiten la generación de plantillas para la creación de pruebas a realizarse en una clase de Java de manera automática, facilitando al programador enfocarse en la prueba y el resultado esperado.

## Ejemplo

1. Tenemos la clase Operaciones con sus diferentes métodos.

![2](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-rm-palacios/master/2.png)

2.  Luego damos clic derecho en la clase Operaciones, clic en Tools(Herramientas) y damos clic en  Create/UpdateTests (Crear Prueba).

![1](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-rm-palacios/master/1.png)

3. Nos saldrá una ventana que nos dará por defecto el nombre de la clase y donde estará ubicada, además nos marcara una serie de opciones que la dejaremos tal cual.

![3](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-rm-palacios/master/3.png)

4. Nos creará una nueva clase con diferentes métodos de las operaciones antes declaradas.

![4](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-rm-palacios/master/4.png) 

y si declaramos correctamente los parámetros tanto en esta clase de prueba como la clase principal Operaciones no presentaremos errores al momento de ejecutar.

![5](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-rm-palacios/master/5.png)

5. Si en la clase Operaciones tenemos declarado de forma errónea operador como se muestra en la imagen, 

![6](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-rm-palacios/master/6.png)

pues al momento de hacer la prueba el programa nos dirá específicamente donde se encuentra el error, que en este caso seria el testRestar.

![7](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-rm-palacios/master/7.png)



# BIBLIOGRAFÍA

***

[JUnit - makigas](https://www.makigas.es/series/junit)

[Curso de Especialista en Aplicaciones y Servicios Web con Java Enterprise](http://www.jtech.ua.es/j2ee/publico/lja-2012-13/sesion04-apuntes.html)

[Wikipedia](https://es.wikipedia.org/wiki/JUnit)

[Makigas, primeras pruebas en JUnit](https://www.youtube.com/watch?v=1k22KuD4si0)