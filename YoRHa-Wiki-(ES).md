Aquí se pueden visualizar los siguientes contenidos:

* [Estatus del proyecto.](#estatus-del-proyecto)
* [Contexto de la Aplicación.](#contexto-de-la-aplicación)
* [Diagrama de BDD y Documentación.](#diagrama-de-bdd-y-documentación)

## Estatus del proyecto

Actualmente **el proyecto se encuentra en desarrollo**, habiendo completado aproximadamente un 35% del proyecto total. 
Aún hay diversas funciones por implementar, como es la seguridad y autenticación en la aplicación, como nuevas entidades y métodos.

Para poder ver más en profundidad sobre el actual estado del desarrollo de la aplicación, es posible acceder a la pizarra de trabajo de Trello, donde se van creando y finalizando las tareas a medida que se van implementando.

Ver [Pizarra de trabajo en Trello](https://trello.com/b/osxteix8/yorha).

## Contexto de la Aplicación.

La idea de la aplicación viene dada de un videojuego llamado NieR: Automata. En este, existe un grupo de androides creados para defender a la humanidad restante, que reside en La Luna, de unas máquinas alienígenas que invadieron La Tierra hace mucho tiempo.

La aplicación desarrolla un sistema donde los androides se conectan para poder ver diferentes datos e incluso ejecutar órdenes, mandar mensajes y crear androides, dependiendo del rol de el usuario.

Cuando inicias sesión, sería como si un androide con sus credenciales accede al sistema, donde puede ver y hacer lo que le permita su rol.

![Captura_Inicio_Sesion](https://github.com/user-attachments/assets/a930e061-4ae8-4b2c-ac38-9e2b0fd500d2)

## Diagrama de BDD y Documentación.

![YoRHa DB](https://github.com/user-attachments/assets/629c4a1a-0342-4e8f-85e4-e3f3a15d27bb)

Como se observa en la imagen, en la BDD tenemos diversas tablas: **Android, Report, Type, Model, Appearance, State, Operator, Executioner, History, Armory, User, User_Role**.

A continuación, se explicarán todos paso a paso:

### Model

Los modelos son aquellos que definen la clase de androide que crea, habiendo disponibles solo dos: 'YoRHa' y 'Special'. Dependiendo del modelo del androide, tendrá ciertas características u otras.

### Type

Son los diferentes tipos de androide. Cada uno realiza una función representada en su descripción.

Hay que tener ciertas cosas a tener en cuenta:

* **No pueden haber dos tipos con el mismo nombre, obviando las mayúsculas y minúsculas.**
* Un tipo tiene un nombre corto, formado por la primera letra del nombre completo. La letra se representa en mayúscula, incluso si se escribió en minúscula.

### State

Informa si el androide está operativo o no. **Si** da el caso de que **no está operativo** (es decir, que ya no está registrado), **no se le puede asignar a ningún operador o ejecutor, además de que no podrá iniciar sesión**.

### Appearance

Solo un dato que informa sobre la apariencia del androide, si es femenina, masculina o andrógina. No afecta de ninguna forma a ninguna funcionalidad de la aplicación.

### Operator

Los androides de tipo operador pueden realizar diversas acciones que los demás no pueden hacer. Se podría definir como un administrador de androides, pero solo de los asignados a él.

Un androide de tipo operador:

* **Contiene un listado de androides no operadores activos**. 
* El operador puede cambiar el equipo del androide ejecutor a sus órdenes si fuera necesario.

> Cuando un operador es creado por el administrador, es necesario que también le asigne androides disponibles ya que, sin androides asignados, no podrá realizar acciones.

### Executioner

Este tipo de androide se encarga de cambiar el estado de los androides, de activo a fuera de servicio. 

* Un ejecutor, **si no está asignado a un operador, no puede realizar ninguna acción**.
* **El operador es el que mandará a realizar la acción del ejecutor**.
* **Los androides de tipo ejecutor pueden tener un arma asignada de las que ya existen**. 
* El propio ejecutor puede cambiar su arma.

### Report

Los informes son mensajes que son publicados por los propios androides y que pueden leer todos ellos.

* Un informe tiene fecha de publicación. **Si no se le indica, la fecha será la del día en la que se creó, por lo que se publicará una vez creado**.
* Si el informe tiene una fecha de publicación diferente a la actual, **solo podrá verlo el androide que lo creó, siendo capaz de editarlo o borrarlo.**
* **Una vez el informe se ha publicado, no se puede editar, pero sí eliminar**. Solo podrá ser eliminado por el androide que lo creó o por el administrador.
* En el informe, se informará también el androide que publicó el informe.

### History

El historial pertenece a los androides de tipo ejecutor, y contiene información sobre los androides que ese ejecutor deshabilitó.

### Armory

Datos de las armas que existen en la aplicación. No se pueden crear nuevas, y solo puedes ser equipadas por ejecutores.

### Android


