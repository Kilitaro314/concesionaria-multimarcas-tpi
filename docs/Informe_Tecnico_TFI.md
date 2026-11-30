# Informe técnico — Trabajo Final Integrador (versión preliminar)

## Datos de la cátedra y del equipo

- **Universidad:** UTN - FRRe 
- **Carrera:** Tecnicatura Universitaria en Programación
- **Cátedra:** Programación II
- **Docentes:** Wirz Jorge, Uferer Facundo
- **Comisión:** 2
- **Título del trabajo:** Concesionaria multimarcas de Vehiculos

### Integrantes

| N.º | Apellido y nombre | Legajo |
|---:|---|---|
| 1 | Insaurralde Matias | 31902 |
| 2 | Lopez Menacho Elias | 31297 |
| 3 | Obregón Gabriel Andrés | 31299 |

## 0. Introducción

Este informe explica el diseño de la aplicación de consola para administrar el inventario de la concesionaria. Describe el modelo de vehículos, la separación por capas y la persistencia local en archivos. También registra el uso de IAG durante el desarrollo. Los datos personales, la comparación de herramientas y la reflexión final deben completarse antes de entregar.

## 1. Escenario y objetivo

El sistema administra el stock de una concesionaria multimarcas que comercializa automóviles, camionetas y motocicletas, tanto nuevas (0 km) como usadas. Cada unidad registra ID, marca, modelo, año, color, precio, kilometraje, condición y estado de stock. Autos, camionetas y motos incluyen además sus atributos propios.

La aplicación es de consola. En esta versión, las operaciones disponibles son alta, listado, búsqueda por ID numérico y baja de unidades.

## 2. Organización y arquitectura

El código separa la interacción con el usuario de las reglas del negocio y de la persistencia:

- `aplicacion`: menú y captura de datos por consola.
- `servicio`: validaciones y operaciones de inventario.
- `modelos`: entidades y enums de dominio incorporados al proyecto.
- `persistencia`: contrato genérico `Repositorio<T>` y almacenamiento serializado en archivo.
- `excepcion`: errores propios presentados con mensajes comprensibles.

El servicio depende de `Repositorio<Vehiculo>`, contrato genérico con las operaciones `listar()` y `guardar(List<T>)`, y no de `RepositorioVehiculosArchivo`. Así, el servicio no conoce los detalles del archivo.

## 3. Modelo orientado a objetos

`Vehiculo` es una clase abstracta serializable con los datos compartidos. `Automovil`, `Camioneta` y `Motocicleta` heredan sus atributos comunes y agregan sus datos específicos. Cada subtipo es serializable por herencia; el flujo conserva el objeto concreto y sus atributos sin reconstruirlo campo por campo.

`Condicion`, `EstadoStock`, `TipoCarroceria`, `TipoCabina`, `TipoTraccion` y `TipoMoto` representan valores enumerados del dominio. `TipoCabina.SIMPLE` corrige el nombre `SIMLE` que tenía el enum agregado. Los atributos son privados y se exponen mediante getters y setters; las entidades cuentan con constructores vacíos y de datos para seguir la convención JavaBean. `toString()`, `equals()` y `hashCode()` se sobrescriben para mostrar y comparar unidades.

## 4. Reglas principales

Los setters de los modelos validan los atributos y la consistencia entre condición y kilometraje. `ServicioVehiculos` valida las reglas aplicables a las operaciones de inventario, como la unicidad del ID y los datos específicos requeridos.

- El ID entero identifica cada unidad y debe ser positivo y único.
- Marca, modelo, color y atributos específicos son obligatorios.
- El año debe ser válido y el kilometraje no puede ser negativo.
- Las unidades con condición `NUEVO` se registran con 0 km y el estado de stock debe estar definido.
- El precio se ingresa como número y debe ser finito e igual o mayor que cero.

## 5. Persistencia en archivos

La aplicación guarda la lista completa de vehículos en `inventario.dat` mediante serialización Java con `ObjectOutputStream` y `ObjectInputStream`. La ruta es relativa al directorio de trabajo del proceso; hay que ejecutar desde la raíz del proyecto para volver a abrir el mismo inventario.

Si el archivo no existe, `listar()` devuelve una lista vacía. También interpreta `EOFException` como inventario vacío. Cuando hay contenido, `readObject()` devuelve `Object`, el repositorio lo convierte a `List<Vehiculo>` y devuelve una nueva `ArrayList`. Por *type erasure*, esa conversión requiere `@SuppressWarnings("unchecked")`.

`guardar()` reemplaza directamente el archivo con `Files.newOutputStream` y `ObjectOutputStream`; no usa archivo temporal ni reemplazo atómico. Una interrupción durante la escritura puede dejar el inventario incompleto. `IOException` se envuelve como `UncheckedIOException`; `ClassNotFoundException`, como `IllegalStateException`. Los modelos implementan `Serializable` y declaran `serialVersionUID = 1L`.

## 6. Colecciones, genéricos y wrappers

`Repositorio<T>` define dos operaciones: `listar(): List<T>` y `guardar(List<T>)`. `RepositorioVehiculosArchivo` implementa `Repositorio<Vehiculo>` y `ServicioVehiculos` recibe ese contrato por constructor. De este modo, el servicio no depende de la implementación en archivo.

Se programa contra `List<Vehiculo>` y se utiliza `ArrayList` como implementación. El repositorio devuelve una lista nueva; el servicio también crea una copia antes de agregar o eliminar y luego guarda la lista completa. Es una copia superficial: los vehículos contenidos no se duplican.

El servicio busca IDs recorriendo la lista y comprueba duplicados del mismo modo, con costo O(n). No hay un `Map` ni `HashMap` implementado. Esa optimización quedó pendiente y debe presentarse como una posibilidad futura, no como parte del sistema actual.

La lectura de enteros utiliza `Integer.parseInt`; la de importes usa `Double.valueOf` y conserva el wrapper `Double` en el atributo precio. La entrada acepta coma o punto decimal.

## 7. Excepciones y controles de consola

`ExcepcionNegocio` es la excepción comprobada base. `ExcepcionValidacion` identifica datos o reglas inválidas y `ExcepcionNoEncontrado` indica que no existe el vehículo buscado. `Principal` captura la excepción base para informar el problema y mantener el menú en ejecución. La persistencia comunica errores de entrada/salida mediante `UncheckedIOException` y errores de clase no disponible mediante `IllegalStateException`.

`ServicioVehiculos` valida ID positivo y único, textos obligatorios, año, precio, kilometraje, condición, stock y atributos específicos de cada subtipo. Los setters de los modelos validan sus propios valores; `validarKilometrajeYCondicion()` mantiene la regla cruzada de vehículo nuevo con 0 km. `EntradaConsola` repite la lectura ante errores de formato y opciones fuera del rango.

### Aspectos pendientes y límites

- No se implementó `Map`/`HashMap`; las búsquedas y el control de IDs siguen siendo lineales.
- La escritura reemplaza el archivo directamente y no es atómica. Un archivo truncado puede ser leído como inventario vacío cuando provoca `EOFException`.
- La compatibilidad de datos serializados depende de conservar nombres de clases y versiones serial compatibles.

## 8. Compilación y ejecución

El proyecto requiere JDK 17 o superior y no usa Maven ni librerías externas. Desde PowerShell, en la raíz del proyecto:

```powershell
$fuentes = Get-ChildItem -Recurse src -Filter *.java | ForEach-Object FullName
javac -encoding UTF-8 -d out $fuentes
java -cp out aplicacion.Principal
```

## 9. Diagrama de clases

El diagrama de clases está en [`Diagrama_Clases.md`](docs/Diagrama_Clases.md). Dicho diagrama refleja el contrato `Repositorio<T>` y la implementación actual.

## 10. Uso de IAG y justificación técnica

**Gabriel:** En esta asistencia utilice ChatGPT/Codex (Versión 26.1120.50957) en su versión gratuita configurado con una cuenta de gmail personal. Sirvio como apoyo para estructurar la aplicación, redactar código inicial e ir documentando el diseño.
Opte por esta herramienta de IAG de apoyo porque se adaptó al trabajo iterativo que requería el proyecto. Pude consultar sobre la estructura de las clases, revisar errores y documentación, y ajustar las propuestas a medida que precisaba los requisitos, por ejemplo, al definir que tipo de estructura era conveniente para el proyecto y que la aplicación sería de consola. También me resultó útil mantener el contexto entre consultas para revisar el código y la documentación en conjunto. Tomé las respuestas como sugerencias y las contrasté con el código y las necesidades del trabajo; no asumí que fueran correctas automáticamente. La elección se basó en su adecuación a mi forma de trabajar mas que nada, no en afirmar que sea superior a todas las demás IAG.

**Elias:** Utilicé [ChatGPT, Modelo GPT-6] en su modalidad gratuita y, como apoyo durante la práctica, OpenCode con el modelo Big Pickle. No las elegí porque considere que sean superiores a otras IAG: las uso porque son las que tengo disponibles y las que costumbro usar. Eso me permitió trabajar en español, mantener el contexto entre consultas y pedir ejemplos chicos para entender `List` contra `ArrayList`, copia defensiva, `try-with-resources`, `Map`/`HashMap` y el recorrido menú → servicio → repositorio. Frente a otras opciones gratuitas que menciona la guía (Gemini, Claude Free, DeepSeek), la diferencia para mí fue la familiaridad y la continuidad, no una superioridad técnica que pueda afirmar sin haberlas probado en profundidad. Tomé las respuestas como sugerencias y las contrasté compilando con `javac` y ejecutando el menú; cuando algo no cerraba, lo revisaba con un ejemplo concreto. Declaro la modalidad y el modelo según lo que muestra mi cuenta: no presento ninguna sesión pagada como gratuita.

**Matias:** En este trabajo utilicé Gemini en su modalidad gratuita con mi cuenta personal como apoyo para revisar el código, aclarar conceptos de programación orientada a objetos y prepararme para explicar el funcionamiento del sistema. Elegí esta herramienta porque me resulta cómoda para consultar dudas paso a paso, pedir explicaciones sencillas sobre partes del proyecto que no me quedaban del todo claras y contrastar cómo encajan las clases entre sí. No la elegí asumiendo que sea superior a otras opciones de IAG, sino por costumbre y por la facilidad de ir repasando tema por tema a medida que avanzaba. Tomé las respuestas como una guía de estudio y no como verdad absoluta: siempre las contrasté con el código real del proyecto y con lo que hablamos en el grupo para asegurarme de entender el porqué de cada decisión. Declaro la herramienta y su modalidad gratuita tal como la utilicé, sin presentarla como una versión paga.

## 11. Errores e inexactitudes observados durante el trabajo

### Caso 1 — Herramientas y almacenamiento no pedidos

La primera propuesta agregó Maven y un repositorio en memoria. El estudiante aclaró que el proyecto no debía depender de Maven y que la persistencia debía realizarse en archivos. Se quitó el `pom.xml`, se cambiaron los nombres de clases al español y se adoptó el contrato genérico `Repositorio<T>` con la implementación `RepositorioVehiculosArchivo`.

### Caso 2 — Referencias incompletas al renombrar clases

Durante el cambio de nombres quedaron constantes de enums en inglés y una asignación a un campo con nombre incorrecto. La compilación con `javac` detectó esos errores; se corrigieron las referencias y se volvió a compilar el código.

### Caso 3 — Clases de modelo sin paquete y typo en enum

Las clases agregadas en `src/modelos` estaban en el paquete por defecto, lo que impedía importarlas desde el resto del código organizado en paquetes. Se incorporó `package modelos;`. También se corrigió `SIMLE` a `SIMPLE` en `TipoCabina`.

### Caso 4 — Configuración de ejecución innecesaria en IntelliJ

Durante la configuración para ejecutar el programa se generaron archivos locales como .run/ y el archivo .iml. Después se revisó si eran necesarios para ejecutar el proyecto y se aclaró que esos archivos corresponden a configuraciones del entorno de desarrollo, no al código de la aplicación.

### Caso 5 — Inconsistencia entre el formato de persistencia pedido y el implementado

En una etapa se solicitó conservar un archivo .txt, pero la implementación y la documentación terminaron describiendo serialización Java en inventario.dat, que genera un archivo binario. Fue necesario revisar la decisión para que el formato, la extensión y la explicación coincidieran.

## 12. Reflexión personal sobre la codificación asistida

**Gabriel:** considero que el uso de IAG es de gran aporte para el desarrollo en general y en relación con la reducción de tiempos de codificación, es una herramienta que brinda grandes oportunidades de crecimiento, pero al mismo tiempo, creo que es sumamente importante conocerlas para saber que podemos disponer de cada una y sus limitaciones, y a la vez ser concientes del control posterior en cada pedido para asegurar que lo creado sea acorde a los requerimientos técnicos deseados y las reglas de negocio propias de cada proyecto. Delegar completamente la creación de código sin estar conciente de lo que se puede ir agregando en el medio es una situación critica en el ciclo de vida de cada proyecto porque puede llegar a verse afectado el proyecto para el que se este trabajando.

**Elias:** Para mí la IAG sirvió sobre todo para destrabar dudas puntuales y repetir conceptos hasta poder explicarlos con mis palabras: `List` contra `ArrayList`, copia defensiva, `try-with-resources`, `Map`/`HashMap` y el recorrido menú → servicio → repositorio. Lo que más ayudó fue pedir ejemplos chicos y traducirlos a código con un `for`. Lo que rechacé fue una corrección que me dieron mal sobre el orden de `containsKey`, que descarté después de probarla con un ejemplo. Verifiqué cada cambio compilando con `javac` y ejecutando el menú; cuando algo no cerraba, volvía a explicarlo con un caso simple. Aprendí que la herramienta acelera la exploración pero no reemplaza la verificación: puedo defender el código porque lo probé y lo expliqué, no porque venga de una respuesta. Su límite es que no conoce el estado real de mi proyecto ni las decisiones del equipo, así que todo hay que contrastarlo con la consigna y con los compañeros.

**Matias:** A mí la IAG me sirvió sobre todo para destrabar dudas puntuales y repasar conceptos hasta poder entender como funciona cada elemento del codigo. Lo que más me ayudó fue pedir explicaciones cortas y contrastarlas directamente con el código que teníamos armado para ver si lo que decía tenía sentido en nuestro proyecto. Aprendí que la herramienta puede acelerar el repaso y ayudar a ordenar ideas, pero no reemplaza leer el código, probarlo y entenderlo por cuenta propia. Su principal límite es que si no le mostrás el contexto exacto del código o de lo que pide la cátedra puede darte respuestas genéricas o desajustadas, por lo que siempre hay que verificarlo contra el proyecto real y el trabajo en equipo.