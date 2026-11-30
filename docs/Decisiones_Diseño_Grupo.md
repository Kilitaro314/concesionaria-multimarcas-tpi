# Decisiones de diseño

Registro de decisiones tomadas y de las implicaciones que se asumieron con cada una.
Cada entrada se escribe con las palabras de quien la tomó; se ajusta la técnica, no el sentido.

## Usar setters dentro del constructor

- **Decisión:** replicar las validaciones solo en los setters y llamar a esos setters desde el constructor, en vez de repetir la validación en ambos lugares.

- **Por qué:** primero por un principio que aprendí con proyectos personales, a la mala: *no te repitas*. Si repetía la validación exactamente en dos lugares, multiplicado por la cantidad de cosas a settear, el archivo se extendía mucho y navegarlo se volvía tedioso.

  Pero hay una razón técnica más importante: la **centralización de la validación**. Si tengo dos validaciones distintas, corro el riesgo de que al arreglar una, la otra quede desactualizada o diferente. Al usar el mismo setter desde el constructor, modifico una sola vez y me aseguro de que se aplique en todo el archivo y en sus subclases.

- **Limitación asumida:** el peligro clásico de llamar a un método sobreescribible desde el constructor. El constructor de `Vehiculo` **sí se ejecuta**, pero esa llamada se resuelve con polimorfismo: si una subclase sobreescribe el setter con la **misma firma**, corre la versión de la subclase **antes** de que se inicialicen los campos propios de esa subclase. Puede validar con valores por defecto y provocar errores silenciosos. Aunque la llamada nazca en el `super`, la validación ya no es la nuestra.

  Aclaración técnica: esto aplica solo a **sobrescritura** (`override`). La **sobrecarga** (`overload`, firma distinta) no intercepta la llamada: Java elige el método por su firma en tiempo de compilación.

- **Mitigación:** hacer que los setters sean `final`, es decir, que no se puedan sobreescribir sin error de compilación. Hoy lo están los nueve setters de `Vehiculo` y también los de las subclases (`setTipoCarroceria`, `setCapacidadCarga`, `setTipoCabina`, `setTraccion`, `setCilindrada`, `setTipoMoto`). Esto elimina el problema de la sobreescritura.

- **Limitación derivada de la mitigación:** al no poder modificarse, si una subclase necesitara validar de forma distinta usando los setters canónicos de la clase abstracta, tendría que buscar una alternativa válida. El negocio queda más rígido. Sí se pueden **agregar** setters nuevos para atributos propios de la subclase —de hecho eso hice—, pero no cambiar el comportamiento de los heredados.

- **Cómo lo defiendo:** asumí esa rigidez porque, después de considerar los casos, no encontré uno lo suficientemente relevante que obligara a sobreescribir un setter de la clase abstracta. Salvo el caso hipotético de incorporar una subclase de vehículos acuáticos, donde no está claro si el kilometraje aplica. Después de eso, no encontré motivos sólidos para pensar que la rigidez de los setters `final` fuera razón suficiente para descartar esta implementación.

- **Aclaraciones:** después de implementarlo se me ocurrieron otras formas, como un método extra de validación por setter que se llamara desde ambos lugares. El problema es que por cada setter se crea un nuevo método y puede crecer mucho con cada atributo nuevo. También consideré unos pocos métodos genéricos que agrupen cada caso de argumento ilegal según el tipo de clase. Ya existe algo parecido en el proyecto: `validarKilometrajeYCondicion()`, que centraliza la consistencia entre dos campos en vez de repetirla.

## Repositorio genérico `Repositorio<T>`

- **Decisión:** definir la interfaz `Repositorio<T>` con `listar()` y `guardar(List<T>)`, e implementarla como `RepositorioVehiculosArchivo implements Repositorio<Vehiculo>`.

- **Por qué:** arranqué porque el TPI lo pedía, sí. Pero al razonarlo me di cuenta de que tiene todo el sentido del mundo y que incluso es necesario: el contrato no habla de vehículos, habla de entidades de tipo `T`. Eso permite al programa ser algo más modular. Es el mismo DRY que apliqué en los setters, pero a nivel de contrato.

- **Qué ganamos:** `ServicioVehiculos` depende de `Repositorio<Vehiculo>`, no de `RepositorioVehiculosArchivo`. Si mañana cambiamos `inventario.dat` por una base de datos, el servicio no se entera. Si aparece otra entidad, reutilizamos la misma interfaz con otro `T` en vez de escribir otro contrato.

- **Limitación asumida:** por *type erasure*, en ejecución `T` ya no existe: `readObject()` devuelve `Object`, hay que castear a `List<Vehiculo>` y usar `@SuppressWarnings("unchecked")`. Es la contrapartida de lo genérico y ya la defendimos en la entrada de persistencia.

- **Cómo lo defiendo:** “Lo hice porque la cátedra lo pedía, pero tiene sentido porque el contrato no habla de vehículos: habla de entidades de tipo `T`. El servicio depende del contrato y no del archivo, así que mañana podría cambiar la persistencia sin tocar el servicio. Hoy solo hay una entidad, así que el beneficio es arquitectónico: reutilización y desacoplamiento. La contrapartida es el *type erasure*, que explica el cast y el `@SuppressWarnings`.”

## Persistencia binaria con serialización nativa

- **Decisión:** guardar la lista completa de vehículos en `inventario.dat` con `ObjectOutputStream` / `ObjectInputStream`, después de descartar TXT, CSV y JSON. Fue una decisión discutida con el grupo: pasamos por todas esas opciones hasta volver a la serialización nativa.

- **Por qué descartamos las otras opciones:**
  - **TXT:** lo descarté casi al instante porque significaba armar un sistema de parseo a mano que podía llevar bastante tiempo sin aportar nada especialmente útil. Además había que crear una nomenclatura propia y manejar caracteres especiales o símbolos. No niego que me parecía un reto interesante y que en otras circunstancias lo haría por curiosidad, pero por tiempo y documentación no era ideal.
  - **CSV:** caso similar. Fuera de su utilidad en un Excel, tiene prácticamente los mismos problemas: es texto plano con un formato que inventamos y tenemos que mantener nosotros. Cambia el separador, no la complejidad.
  - **JSON:** me dolió un poco más quitarlo porque ya lo usé en proyectos personales y me parece más estándar. Se descartó porque se suele usar con librerías externas y no queríamos arriesgarnos a incumplir alguna regla del enunciado que hubiéramos interpretado mal. El enunciado no pide JSON ni prohíbe librerías, pero agregar una dependencia sin una ganancia clara era un riesgo innecesario.
  - El otro motivo fue la **deserialización polimórfica**: como `Vehiculo` es abstracta, Jackson no sabe a qué subclase concreta instanciar al reconstruir el objeto. Para evitar la excepción habría que asumir un coste extra de configuración y código.

- **Contrafactual breve (qué habría hecho con JSON):** habría que marcar `Vehiculo` con `@JsonTypeInfo` y `@JsonSubTypes` para que el JSON guarde qué subclase concreta es cada unidad, o armar un DTO con un campo `tipo` y mapearlo a mano. En los dos casos aparece configuración extra y el dominio queda acoplado a la librería. La serialización nativa ya guarda esa metadata por nosotros.

- **Por qué elegimos la serialización nativa:**
  - No lo niego: una razón es que el dominio ya traía `Serializable` desde el commit de modelos (`Vehiculo implements Serializable`, con `serialVersionUID = 1L`), así que tenía parte del trabajo lista. Aclaración: JavaBeans no exige `Serializable`; es un *marker interface* del mecanismo de serialización.
  - Su rapidez: al ser nativa del lenguaje, la implementación fue veloz y salió con naturalidad de lo que ya habíamos hecho.
  - Guarda la lista de vehículos entera sin conversiones ni formato propio: `writeObject(datos)` serializa el grafo de objetos, conservando las subclases concretas y los enums.
  - Entra en el eje “Archivos (I/O)” de la rúbrica y no incorpora dependencias externas.

- **Limitaciones asumidas:**
  - El archivo no es legible para humanos: es binario.
  - Depende de que las clases mantengan su nombre; si se renombra o se mueve de paquete `Vehiculo`, aparece `ClassNotFoundException`.
  - Versionado: con `serialVersionUID` explícito, los cambios compatibles se toleran (un campo nuevo queda con valor por defecto). Los cambios incompatibles, como cambiar el tipo de un atributo, pueden lanzar `InvalidClassException`. En desarrollo conviene borrar el `.dat` para evitar estados viejos, pero no es una obligación en todos los casos.

- **Cómo lo defiendo:** “Elegimos serialización nativa porque el dominio ya era de objetos y el mecanismo conserva el polimorfismo sin parseo propio ni dependencias. Descartamos TXT y CSV por el costo de inventar y mantener un formato, y JSON por las librerías y la deserialización polimórfica. Aceptamos un archivo no legible y el riesgo de versionado; lo mitigamos con `serialVersionUID = 1L` y mensajes claros al usuario.”

## `try-with-resources` para cerrar recursos

- **Decisión:** declarar `InputStream` / `OutputStream` y sus envolturas `ObjectInputStream` / `ObjectOutputStream` dentro del cabezal `try (...)` en `listar()` y `guardar()`.

- **Por qué:** antes pensaba que no había alternativa, pero sí la había: el clásico `finally` funciona. Con dos recursos hay que anidar `try/finally`, porque si falla la creación del segundo, el primero igual hay que cerrarlo. Se pone largo y repetitivo. `try-with-resources` hace lo mismo con menos código.

- **Qué ganamos:** cierra automáticamente en orden inverso al de declaración; si falla el cuerpo y también falla un `close()`, guarda la segunda excepción como suprimida en vez de tapar la original; y si falla la creación del segundo recurso, el primero ya declarado igual se cierra. Por eso en `guardar()` tiene sentido nombrar `tubo` aunque después lo envuelva el escritor.

- **Limitación asumida:** solo sirve con objetos que implementan `AutoCloseable` (acá `Closeable`). Además, las variables declaradas en el cabezal viven solo dentro del bloque: no se pueden usar después.

- **Cómo lo defiendo:** “No es que no hubiera alternativas: antes se usaba `finally`. Elegimos `try-with-resources` porque garantiza el `close()` automático, en orden inverso y sin tapar la excepción original. El coste es que solo sirve con recursos `AutoCloseable` y que las variables quedan confinadas al bloque.”

## `List` como contrato y `ArrayList` como implementación

- **Decisión:** declarar variables y firmas con la interfaz `List<Vehiculo>` y crear el objeto concreto con `new ArrayList<>(...)`.

- **Por qué:** `List` es una interfaz: es el contrato que dice “esto se puede recorrer, agregar, sacar”. `ArrayList` es una clase concreta que cumple ese contrato usando un arreglo dinámico por dentro. Al declarar con `List`, el programa queda abierto a usar otra implementación en el futuro sin cambiar las firmas: `LinkedList` y las demás también implementan `List`.

- **Corrección a mi explicación original:** no habría que “cambiar el retorno”, porque el retorno **ya es** `List<Vehiculo>`. Lo único que se cambiaría es la creación concreta, por ejemplo pasar de `new ArrayList<>(datos)` a otra implementación. El servicio ni se enteraría.

- **Qué ganamos:** `guardar(List<Vehiculo> datos)` acepta cualquier lista, no solo un `ArrayList`. Y `listar()` devuelve el contrato, no la clase: es la misma idea del repositorio genérico, aplicada a la colección.

- **Limitación asumida:** la interfaz expone solo lo que promete el contrato. Si necesitara un método propio de `ArrayList` (por ejemplo `trimToSize()`), tendría que declarar la variable como `ArrayList` o hacer un cast. Hoy no lo necesitamos.

- **Cómo lo defiendo:** “Programo contra la interfaz `List` y creo con `ArrayList`. Es para que el programa sea más flexible y fácil de actualizar: si mañana queremos otra lista, cambiamos solo cómo se crea, no el retorno ni el servicio. No es duplicación, son dos papeles distintos.”

## Copia defensiva en `listar()`

- **Decisión:** devolver `new ArrayList<>(datos)` en vez de devolver directamente la lista que reconstruyó `readObject()`.

- **Por qué:** si hiciera `return datos;`, quien llama recibiría la misma lista que salió del archivo. Con una `ArrayList` nueva recibe otra lista con los mismos vehículos adentro: puede agregar, sacar o limpiar esa copia sin tocar la original.

- **Matiz honesto:** hoy el repositorio no guarda `datos` en un atributo: cada `listar()` vuelve a leer el archivo. Así que no estoy protegiendo un campo interno como en otros diseños. Lo que protejo es el **contrato**: `listar()` siempre devuelve una lista propia y modificable, hagamos lo que hagamos por adentro.

- **Qué previene a futuro:** si mañana guardáramos la lista en un campo para no leer el disco cada vez, devolverla directo permitiría que el servicio la modificara sin pasar por `guardar()` y dejara el estado desincronizado silenciosamente. La copia corta ese camino.

- **Limitación asumida:** es copia **de la lista**, no de los vehículos. Los objetos `Vehiculo` adentro son los mismos: si alguien cambia el precio de uno, se ve en ambos lados. Para proteger también los elementos haría falta una copia profunda, que hoy no necesitamos.

- **Cómo lo defiendo:** “La copia defensiva es `new ArrayList<>(datos)`: devuelvo una lista nueva con los mismos vehículos en vez de la que reconstruyó `readObject()`. Hoy no protege un atributo interno porque no lo hay, pero fija el contrato de que `listar()` siempre devuelve una lista propia, y evita que en el futuro alguien modifique la interna sin llamar a `guardar()`.”

## Orden de los `catch` en `listar()`

- **Decisión:** capturar `EOFException` antes que `IOException`, y dejar `ClassNotFoundException` como tercer `catch`.

- **Por qué:** el caso más esperado es un archivo vacío o recortado a mitad de una escritura: eso es lo que lanza `EOFException`. Aclaración: el archivo **inexistente** no llega hasta acá, porque `Files.exists(ARCHIVO)` ya devuelve una `ArrayList` vacía antes del `try`.

  Si pusiéramos `IOException` primero, `EOFException` sería inalcanzable: es subclase de `IOException`, así que Java ni compilaría. La excepción más amplia la estaría “sombreando”. No es una preferencia de estilo: está forzado por la jerarquía, y el compilador nos avisa si alguien lo invierte.

- **Qué hace cada `catch`:**
  - `EOFException` → devuelve lista vacía, porque para nosotros significa “todavía no hay inventario”.
  - `IOException` → la envuelve en `UncheckedIOException`.
  - `ClassNotFoundException` → la envuelve en `IllegalStateException("No se pudo interpretar el inventario", e)`.

- **Sobre `ClassNotFoundException`:** ocurre al leer los objetos del archivo: el stream guardó el nombre de una clase y el `ClassLoader` ya no puede resolverla. Por ejemplo, si `Vehiculo` se renombró, se movió de paquete o se borró. La lanza `readObject()`, no el cast.

- **Cómo lo defiendo:** “Usé ese orden porque el caso más esperado es un archivo vacío o recortado, que es `EOFException`. Si pusiera `IOException` primero, `EOF` quedaría inalcanzable y ni siquiera compilaría: la excepción amplia la sombrearía. `ClassNotFoundException`, en cambio, es cuando al leer los objetos el programa no encuentra entre sus clases la clase que estaba guardada en el archivo.”


## Jerarquía de excepciones propias (ExcepcionNegocio)

- **Decisión:** crear una jerarquía propia de excepciones checked (heredando de Exception) con ExcepcionNegocio como base y dos subclases específicas: `ExcepcionValidacion` y `ExcepcionNoEncontrado`.

- **Por qué:** el enunciado pide manejar errores del dominio de forma controlada y no depender únicamente de excepciones genéricas del lenguaje. Si hubiéramos usado solo IllegalArgumentException o RuntimeException para todo, la interfaz de usuario (Principal) no podría distinguir de forma limpia un error de validación de negocio (como un ID duplicado) de un fallo técnico inesperado. Al tener una jerarquía propia, separamos los errores esperables del negocio de los fallos técnicos de I/O o programación.   

- **Qué ganamos:** 
  - **Contrato explícito:** al ser excepciones checked (heredan de Exception), los métodos de ServicioVehiculos están obligados a declarar throws ExcepcionNegocio, lo que fuerza a la capa de aplicación (Principal) a hacerse cargo del error en tiempo de compilación.   
  
  - **Captura polimórfica en la vista:** en Principal.ejecutar(), un único bloque catch (ExcepcionNegocio ex) atrapa tanto ExcepcionValidacion como ExcepcionNoEncontrado para mostrar un mensaje amigable al usuario sin cortar el bucle del menú.   
  
  - **Granularidad a futuro:** si mañana necesitamos reaccionar distinto cuando algo no existe (ExcepcionNoEncontrado, por ejemplo para devolver un 404 en una API) respecto de un dato inválido (ExcepcionValidacion), ya tenemos los tipos separados sin romper las firmas actuales.   

- **Limitación asumida:** las excepciones checked agregan verbosidad: obligan a propagar throws ExcepcionNegocio en toda la cadena de llamadas (por ejemplo, Principal.registrar(), buscar(), eliminar()), aunque no aporten información extra en los métodos intermedios. Además, hoy en Principal se capturan juntas bajo la clase padre, por lo que en consola aún no se aprovecha la distinción entre las dos subclases.   

- **Cómo lo defiendo:** creamos una jerarquía propia bajo ExcepcionNegocio heredando de Exception para modelar los errores del dominio como parte del contrato de los servicios. Eso obliga a la interfaz a manejarlos de forma controlada y nos permite capturarlos polimórficamente en el menú principal, manteniendo la posibilidad de diferenciar entre un dato inválido (ExcepcionValidacion) y un ID inexistente (ExcepcionNoEncontrado) si la interfaz crece.

## Separación de responsabilidades en la capa de aplicación (Principal y EntradaConsola)

- **Decisión:** extraer toda la lógica de lectura, parseo y bucle de reintento por consola a una clase auxiliar dedicada (EntradaConsola), dejando a Principal únicamente a cargo del menú, el armado de objetos y la coordinación con ServicioVehiculos.   

- **Por qué:** inicialmente es tentador poner scanner.nextLine(), Integer.parseInt() y los bloques try-catch de formato directamente dentro de Principal. Pero al tener que pedir muchos atributos por vehículo (marca, modelo, año, precio, cilindrada, carga, etc.), Principal se iba a volver ilegible y lleno de bucles while (true) repetidos. Aplicamos el mismo principio de no repetirnos (DRY) que en el resto del proyecto.   

- **Qué ganamos:** 
  - **Reutilización con genéricos:** métodos como leerEnum(String mensaje, Class<E> tipo) usan reflexión básica (getEnumConstants()) para listar y validar automáticamente cualquier enum del modelo (Condicion, EstadoStock, TipoCarroceria, etc.) sin escribir un menú distinto para cada uno.   
  
  - **Normalización de entrada:** leerDecimal() reemplaza comas por puntos antes de parsear, evitando que el programa falle si el usuario escribe 15000,50 en lugar de 15000.50.   
  
  - **Consumo limpio del buffer:** se usa scanner.nextLine() en todos los métodos (incluso para leer enteros y decimales) en lugar de nextInt() o nextDouble(), evitando el clásico error del salto de línea pendiente en el buffer de Scanner que hace que se saltee el siguiente texto.   
  
  - **Inyección de dependencias simple:** EntradaConsola recibe el Scanner por constructor, lo que permitiría testearla pasándole un Scanner sobre un String en lugar de System.in.   

- **Limitación asumida:** EntradaConsola queda acoplada a la entrada/salida estándar (System.out y Scanner), por lo que sirve exclusivamente para una interfaz de consola y no es reutilizable si el sistema migra a interfaz gráfica o web. Además, la regla de negocio de que un vehículo NUEVO tiene kilometraje 0 quedó resuelta en la carga de Principal (para no pedir un dato redundante al usuario), lo que exige que el dominio también la respalde por si se instancia desde otro lado.   

- **Cómo lo defiendo:** Separamos EntradaConsola de Principal para que la clase principal solo coordine el flujo del menú y hable con el servicio, mientras que toda la validación sintáctica y los reintentos de lectura quedan encapsulados. Usar nextLine() para todo evita errores de buffer con Scanner, y el método genérico leerEnum nos permitió agregar múltiples tipos de vehículos sin duplicar código de menús.   

## Diferenciación entre errores de formato, reglas de negocio y fallos de persistencia en Principal

- **Decisión:** manejar las excepciones en Principal en tres niveles distintos según su origen:Errores de formato de entrada (tipo de dato incorrecto o fuera de rango) se resuelven localmente con reintentos dentro de EntradaConsola.   Errores de dominio (ExcepcionNegocio e IllegalArgumentException) se capturan dentro del bucle del menú en ejecutar(), informan al usuario y permiten seguir operando.   Errores críticos de carga inicial (UncheckedIOException o IllegalStateException al instanciar el repositorio) se capturan en main() y abortan la ejecución antes de abrir el menú.   

- **Por qué:** no todos los errores tienen la misma gravedad ni se resuelven en el mismo lugar. Si un usuario escribe letras en lugar de un número, no tiene sentido abortar la carga de todo el vehículo y mandarlo de vuelta al menú principal: hay que repreguntarle ese campo. En cambio, si ingresa un ID que ya existe o un precio negativo, la operación entera debe cancelarse sin cerrar el programa. Por último, si el archivo de inventario está corrupto al arrancar, dejar entrar al usuario al menú podría hacer que sobrescriba y pierda datos previos.   

- **Qué ganamos:** una experiencia de usuario consistente donde nunca se muestra un stack trace crudo por consola, se protege la integridad del archivo ante fallos de lectura inicial y se evita frustrar al usuario reiniciando formularios largos por un error de tipeo.   

- **Limitación asumida:** al capturar IllegalArgumentException en ejecutar() junto con ExcepcionNegocio, estamos conviviendo con dos mecanismos de validación: excepciones unchecked en los modelos/setters y excepciones checked en el servicio. Esto obliga a mantener ambos catch en el controlador del menú.   

- **Cómo lo defiendo:** dividimos el manejo de errores según dónde se pueden resolver: los errores de tipeo se corrigen en el momento dentro de EntradaConsola; los de reglas de negocio o invariantes de modelo cancelan la operación actual en ejecutar() sin cerrar el sistema; y los fallos graves al leer el archivo se frenan en main() para no operar sobre un inventario corrupto.  


## Inyección de dependencias por constructor

- **Decisión:** recibir `Repositorio<Vehiculo>` como parámetro del constructor de `ServicioVehiculos` y almacenarlo en un atributo `private final`.

- **Por qué:** no quería que el servicio fuera responsable de crear su propio repositorio. Su trabajo es aplicar las reglas de negocio, no decidir cómo se construye o qué implementación concreta utiliza la persistencia.

  Al recibirlo desde afuera, puedo trabajar contra el contrato `Repositorio<Vehiculo>` sin conocer si los datos se guardan en un archivo, una base de datos o cualquier otra implementación.

- **Qué ganamos:** desacoplamiento entre el servicio y la persistencia. También facilita las pruebas, porque puedo entregar una implementación alternativa o un repositorio simulado sin modificar `ServicioVehiculos`.

- **Otra decisión relacionada:** el atributo es `final` porque el repositorio se establece al construir el servicio y no debería cambiar durante su ciclo de vida. No tendría sentido que una misma instancia del servicio empezara trabajando con un repositorio y después cambiara a otro.

- **Validación de la dependencia:** utilizo `Objects.requireNonNull(repositorio, "El repositorio es obligatorio.")` para evitar que el servicio se construya con una dependencia nula. Es preferible detectar el problema inmediatamente en el constructor y no esperar a que falle alguna operación posterior.

- **Limitación asumida:** el servicio necesita recibir una implementación de `Repositorio<Vehiculo>` para poder construirse. Esto implica que la responsabilidad de crear y proporcionar esa dependencia queda en otra parte del programa.

- **Cómo lo defiendo:** "Inyecto el repositorio por constructor porque no quiero que el servicio conozca cómo se persisten los vehículos. Dependo de una interfaz y no de una implementación concreta. Además, al ser `final`, garantizo que la dependencia no cambie después de construir el objeto. Esto facilita el mantenimiento y las pruebas."

## Validación en la capa de servicio

- **Decisión:** centralizar las validaciones de las operaciones del inventario en `ServicioVehiculos`, mediante el método privado `validar(Vehiculo vehiculo)` y el método auxiliar `requerido(String valor, String nombre)`.

- **Por qué:** los modelos representan los vehículos y sus características, mientras que el servicio es el encargado de aplicar las reglas necesarias para que una unidad pueda incorporarse al inventario.

  No quería mezclar toda la lógica de gestión del inventario con las operaciones propias de los modelos. Por eso, antes de registrar un vehículo, el servicio comprueba que cumpla las condiciones necesarias.

- **Qué se valida:** 
  - Que el vehículo no sea `null`.
  - Que tenga un ID positivo.
  - Que marca, modelo y color no sean nulos ni estén vacíos.
  - Que el año esté entre 1885 y el año actual.
  - Que el precio sea válido, finito y mayor o igual a cero.
  - Que el kilometraje sea mayor o igual a cero.
  - Que la condición y el estado del stock estén definidos.
  - Que un vehículo nuevo tenga obligatoriamente 0 km.
  - Que cada subclase tenga completos sus atributos específicos.

- **Por qué utilizar un método privado:** `validar()` no representa una operación que deba ejecutar cualquier otra parte del programa. Es una responsabilidad interna del servicio, por eso lo declaré `private`.

  Además, al separar la validación del método `registrar()`, evito que este último crezca demasiado y consigo que la lógica de comprobación quede concentrada en un solo lugar.

- **Validaciones específicas de cada subclase:** utilizo `instanceof` para identificar si el vehículo recibido es un `Automovil`, `Camioneta` o `Motocicleta`, y comprobar sus atributos particulares.

  Esto es necesario porque no todos los vehículos tienen las mismas características. Por ejemplo, una camioneta necesita capacidad de carga, tipo de cabina y tracción, mientras que una motocicleta necesita cilindrada y tipo de moto.

- **Método auxiliar `requerido()`:** lo incorporé para no repetir la misma comprobación de textos nulos o vacíos en marca, modelo y color. Recibe el valor y el nombre del atributo, de manera que puede reutilizarse y generar un mensaje específico según el dato faltante.

- **Limitación asumida:** el servicio conoce las subclases concretas del dominio. Si mañana incorporamos otro tipo de vehículo, habrá que agregar su correspondiente validación en este método. Es una contrapartida de centralizar las reglas en un único lugar.

- **Cómo lo defiendo:** "Decidí ubicar las validaciones en el servicio porque es la capa que administra las operaciones del inventario. Antes de registrar una unidad, compruebo que cumpla las reglas del negocio. También separé las validaciones específicas de cada tipo de vehículo, porque no todos tienen los mismos atributos obligatorios. Así evito que se incorporen unidades con información inconsistente."

## Copia de la lista antes de modificar el inventario

- **Decisión:** crear una nueva lista con `new ArrayList<>(repositorio.listar())` antes de realizar las operaciones de registro y eliminación.

- **Por qué:** el repositorio devuelve una lista con los vehículos almacenados. En lugar de modificar directamente esa colección, creo una copia sobre la cual realizar los cambios.

  Esto me permite trabajar con una colección propia y después entregar la lista modificada al repositorio mediante `guardar()`.

- **Qué ganamos:** separo la operación de modificación de la colección que devuelve el repositorio. También evito depender de que la implementación concreta permita modificar directamente la lista retornada.

- **Cómo funciona en `registrar()`:**
  1. Obtengo los vehículos existentes.
  2. Creo una copia mediante `new ArrayList<>()`.
  3. Compruebo que no exista otro vehículo con el mismo ID.
  4. Agrego el nuevo vehículo.
  5. Guardo la lista actualizada.

- **Cómo funciona en `eliminar()`:** sigo el mismo criterio, pero elimino el vehículo de la copia y posteriormente guardo el inventario actualizado.

- **Limitación asumida:** la copia es superficial. Se crea otra lista, pero los objetos `Vehiculo` que contiene siguen siendo las mismas referencias. No estoy duplicando los vehículos, sino la estructura que los contiene.

- **Cómo lo defiendo:** "Creo una nueva `ArrayList` antes de modificar el inventario para no trabajar directamente sobre la colección que devuelve el repositorio. Realizo los cambios sobre esa copia y después guardo el resultado. Es una forma de separar la lectura de la colección y su posterior modificación."

## Uso de Streams para búsquedas y comprobaciones

- **Decisión:** utilizar Streams de Java para comprobar la existencia de un ID al registrar un vehículo y para buscar una unidad mediante `buscarPorId()`.

- **Por qué:** quería aprovechar las operaciones de la API Stream para expresar las búsquedas de manera más declarativa, sin tener que escribir un recorrido manual con `for`.

- **Uso de `anyMatch()` en `registrar()`:** utilizo `inventario.stream().anyMatch(...)` para comprobar si existe algún vehículo cuyo ID coincida con el del nuevo registro.

  Elegí `anyMatch()` porque solamente necesito saber si existe al menos una coincidencia. No necesito recuperar el objeto ni contar todas las coincidencias. Además, la operación deja de recorrer la lista cuando encuentra el primer resultado verdadero.

- **Uso de `filter()` y `findFirst()` en `buscarPorId()`:** primero filtro los vehículos que coinciden con el ID solicitado y después recupero el primero mediante `findFirst()`.

  Como el resultado puede no existir, utilizo `orElseThrow()` para lanzar `ExcepcionNoEncontrado` cuando no se encuentra ninguna unidad.

- **Qué ganamos:** código más expresivo y fácil de leer. Cada operación representa directamente lo que necesito hacer: comprobar una coincidencia o recuperar un elemento.

- **Limitación asumida:** las búsquedas siguen siendo lineales sobre la lista. En el peor caso hay que recorrer todos los vehículos, por lo que su complejidad es O(n). Si el inventario creciera considerablemente, podría evaluar utilizar un `Map<Integer, Vehiculo>` para acceder directamente por ID.

- **Cómo lo defiendo:** "Utilicé Streams porque permiten expresar las búsquedas de manera más declarativa. En el registro utilizo `anyMatch()` porque solo necesito saber si existe un ID repetido, mientras que para buscar una unidad utilizo `filter()` y `findFirst()` porque necesito recuperar el objeto. De todas formas, ambas operaciones siguen teniendo un costo lineal sobre la lista."

## Uso de `removeIf()` para eliminar vehículos

- **Decisión:** utilizar `removeIf()` para eliminar una unidad por su ID, almacenando su resultado en una variable booleana.

- **Por qué:** necesitaba eliminar el vehículo que coincidiera con el identificador recibido y, al mismo tiempo, saber si realmente se había eliminado alguno.

  `removeIf()` permite realizar ambas cosas: elimina todos los elementos que cumplen la condición y devuelve `true` si la colección sufrió alguna modificación.

- **Qué ganamos:** evito realizar una búsqueda previa para comprobar si existe el vehículo y después volver a recorrer la lista para eliminarlo.

  Si `removeIf()` devuelve `false`, significa que no encontró ningún elemento que cumpliera la condición. En ese caso, lanzo `ExcepcionNoEncontrado`.

- **Limitación asumida:** la operación elimina todos los elementos que cumplan el predicado, no solamente el primero. En este caso no representa un inconveniente porque el diseño establece que los ID deben ser únicos.

- **Cómo lo defiendo:** "Elegí `removeIf()` porque puedo buscar y eliminar en una sola operación. Además, su retorno booleano me permite saber si hubo una modificación y lanzar una excepción cuando el ID solicitado no existe."

## Uso de `Double.isFinite()` para validar precios

- **Decisión:** complementar la comprobación del precio con `Double.isFinite()`.

- **Por qué:** inicialmente podría parecer suficiente comprobar que el precio no sea nulo y que sea mayor o igual a cero. Sin embargo, el tipo `Double` permite representar valores especiales como `NaN`, `POSITIVE_INFINITY` y `NEGATIVE_INFINITY`.

  Estos valores no representan precios válidos para el inventario.

- **Qué ganamos:** evito aceptar valores que podrían superar una validación numérica tradicional. Por ejemplo, `NaN` tiene un comportamiento particular en las comparaciones: no es menor que cero ni mayor o igual a cero.

  Con `Double.isFinite()` compruebo explícitamente que el valor sea un número finito.

- **Cómo lo defiendo:** "No me limité a comprobar que el precio fuera positivo o cero. Como utilizo `Double`, también tengo que contemplar valores especiales como `NaN` e infinito. Por eso agregué `Double.isFinite()`, para asegurarme de que el precio sea un número válido."

## Excepciones específicas según el problema encontrado

- **Decisión:** utilizar `ExcepcionValidacion` para los datos incorrectos y `ExcepcionNoEncontrado` para las operaciones que requieren una unidad inexistente.

- **Por qué:** no todos los errores representan el mismo problema. Una cosa es intentar registrar un vehículo con información inválida y otra diferente es intentar buscar o eliminar un vehículo que no existe.

  Separar estos casos permite comunicar con mayor precisión qué salió mal y evita utilizar una excepción genérica para cualquier situación.

- **Cómo se aplica:**
  - `registrar()` puede lanzar `ExcepcionValidacion` cuando los datos no cumplen las reglas o cuando existe un ID duplicado.
  - `buscarPorId()` lanza `ExcepcionNoEncontrado` cuando no existe una unidad con ese identificador.
  - `eliminar()` también lanza `ExcepcionNoEncontrado` cuando no consigue eliminar ninguna unidad.

- **Qué ganamos:** el código que utiliza el servicio puede distinguir los errores y responder de manera diferente según su naturaleza.

- **Cómo lo defiendo:** "Utilicé excepciones específicas porque quería diferenciar los errores de validación de los problemas de búsqueda. No es lo mismo recibir datos incorrectos que solicitar un vehículo que no existe. Esta separación hace que los errores sean más claros y fáciles de manejar."

## Uso de `Year.now()` para validar el año del vehículo

- **Decisión:** utilizar `Year.now().getValue()` como límite superior para validar el año de fabricación.

- **Por qué:** no quería establecer un año máximo fijo en el código, porque quedaría desactualizado con el paso del tiempo. En cambio, utilizo la API `java.time` para obtener el año actual dinámicamente.

- **Qué ganamos:** la validación se adapta automáticamente al calendario. No necesito modificar el código cada vez que comienza un nuevo año.

- **Limitación asumida:** la validación depende del reloj y la zona horaria configurados en el entorno donde se ejecuta el programa. Además, no verifica si el año corresponde realmente a un modelo comercial existente; solamente comprueba que esté dentro del rango permitido.

- **Cómo lo defiendo:** "Utilicé `Year.now()` para evitar un límite superior fijo. De esta manera, el programa siempre toma como referencia el año actual y no necesita modificaciones para seguir funcionando en años posteriores."