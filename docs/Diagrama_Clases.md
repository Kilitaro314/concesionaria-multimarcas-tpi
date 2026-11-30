# Diagrama de clases

El diagrama refleja las clases y operaciones presentes en `src`, incluido el repositorio genérico actual. La búsqueda se realiza sobre una `List`; no se modela un `Map` porque todavía no está implementado.

```mermaid
classDiagram
    direction TB

    class Vehiculo {
        <<abstract>>
        -Integer id
        -String marca
        -String modelo
        -Integer anio
        -String color
        -Double precio
        -Integer kilometraje
        -Condicion condicion
        -EstadoStock estadoStock
        -long serialVersionUID
        +Vehiculo()
        +Vehiculo(datos comunes)
        +getters()
        +setters finales()
        -validarKilometrajeYCondicion() void
        +equals(Object) boolean
        +hashCode() int
        +toString() String
    }
    class Automovil {
        -long serialVersionUID
        -TipoCarroceria tipoCarroceria
        +Automovil()
        +Automovil(datos comunes, TipoCarroceria)
        +getTipoCarroceria() TipoCarroceria
        +setTipoCarroceria(TipoCarroceria) void
        +toString() String
    }
    class Camioneta {
        -Integer capacidadCarga
        -TipoCabina tipoCabina
        -TipoTraccion traccion
        -long serialVersionUID
        +Camioneta()
        +Camioneta(datos comunes, capacidad, cabina, traccion)
        +getters y setters propios()
        +toString() String
    }
    class Motocicleta {
        -Integer cilindrada
        -TipoMoto tipoMoto
        -long serialVersionUID
        +Motocicleta()
        +Motocicleta(datos comunes, cilindrada, tipo)
        +getters y setters propios()
        +toString() String
    }
    class Condicion {
        <<enumeration>>
        NUEVO
        USADO
    }
    class EstadoStock {
        <<enumeration>>
        DISPONIBLE
        RESERVADO
        VENDIDO
    }
    class TipoCarroceria {
        <<enumeration>>
        SEDAN
        HATCHBACK
        COUPE
        SUV
        FAMILIAR
    }
    class TipoCabina {
        <<enumeration>>
        SIMPLE
        EXTENDIDA
        DOBLE
    }
    class TipoTraccion {
        <<enumeration>>
        DELANTERA
        TRASERA
        INTEGRAL
        CUATRO_X_CUATRO
    }
    class TipoMoto {
        <<enumeration>>
        CALLE
        DEPORTIVA
        ENDURO
        CUSTOM
        SCOOTER
        TOURING
    }
    class Repositorio~T~ {
        <<interface>>
        +listar() List~T~
        +guardar(datos: List~T~) void
    }
    class RepositorioVehiculosArchivo {
        -Path ARCHIVO
        +listar() List~Vehiculo~
        +guardar(datos: List~Vehiculo~) void
    }
    class ServicioVehiculos {
        -Repositorio~Vehiculo~ repositorio
        +ServicioVehiculos(repositorio)
        +registrar(vehiculo: Vehiculo) void
        +listar() List~Vehiculo~
        +buscarPorId(id: Integer) Vehiculo
        +eliminar(id: Integer) void
        -validar(vehiculo: Vehiculo) void
        -requerido(valor: String, nombre: String) void
    }
    class Principal {
        -EntradaConsola entrada
        -ServicioVehiculos servicio
        +main(args: String[]) void
        -ejecutar() void
        -registrar() void
        -listar() void
        -buscar() void
        -eliminar() void
    }
    class EntradaConsola {
        -Scanner scanner
        +EntradaConsola(scanner: Scanner)
        +leerObligatorio(mensaje: String) String
        +leerEntero(mensaje: String) int
        +leerDecimal(mensaje: String) Double
        +leerOpcion(mensaje: String, minimo: int, maximo: int) int
        +leerEnum(mensaje: String, tipo: Class~E~) E
    }
    class ExcepcionNegocio
    class ExcepcionValidacion
    class ExcepcionNoEncontrado

    class Serializable {
        <<interface>>
    }

    Vehiculo <|-- Automovil
    Vehiculo <|-- Camioneta
    Vehiculo <|-- Motocicleta
    Serializable <|.. Vehiculo
    Vehiculo --> Condicion
    Vehiculo --> EstadoStock
    Automovil --> TipoCarroceria
    Camioneta --> TipoCabina
    Camioneta --> TipoTraccion
    Motocicleta --> TipoMoto
    Repositorio <|.. RepositorioVehiculosArchivo
    ServicioVehiculos --> Repositorio : usa
    Principal --> ServicioVehiculos
    Principal --> EntradaConsola
    ExcepcionNegocio <|-- ExcepcionValidacion
    ExcepcionNegocio <|-- ExcepcionNoEncontrado
    ServicioVehiculos ..> ExcepcionValidacion
    ServicioVehiculos ..> ExcepcionNoEncontrado
    Principal ..> ExcepcionNegocio : captura
```
