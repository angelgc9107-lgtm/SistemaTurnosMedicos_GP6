# Encapsulamiento

El **encapsulamiento** consiste en guardar los datos de un objeto junto con los métodos que los manipulan y **proteger esos datos del acceso directo desde afuera**. El estado interno se declara privado y solo puede leerse o modificarse a través de métodos públicos que controlan qué cambios son válidos.

Su importancia en el diseño orientado a objetos es que cada objeto se hace responsable de mantener su estado siempre válido: ninguna otra clase puede dejarlo en una situación incorrecta. Mientras la abstracción decide **qué** se muestra, el encapsulamiento es el mecanismo que **impide** que se toque lo que no se muestra.

En el consultorio: nadie puede "tachar a mano" el estado de un turno en la planilla. Si un paciente llega, se registra su presencia; si cancela, se cancela por el procedimiento correspondiente. El sistema replica esa regla: el estado del `Turno` solo cambia mediante métodos que validan la operación.

**Relación con los principios SOLID:**

- **SRP (Responsabilidad Única):** cada clase es dueña de sus propios datos y de las reglas que los protegen. `Turno` se ocupa de la validez de su estado; `GestorBloqueos`, de sus bloqueos. Ninguna otra clase necesita conocer esas reglas.
- **OCP (Abierto/Cerrado):** como el estado interno no está expuesto, se puede cambiar su representación (por ejemplo, pasar `estado` de `String` a un `enum EstadoTurno`) sin modificar las clases que usan `Turno`.
- **LSP (Sustitución de Liskov):** cuando una subclase hereda, no puede saltearse las validaciones de la clase base porque los atributos son privados; esto ayuda a que las subclases respeten los invariantes de la base.

**Relación con los patrones de diseño:**

- **Adapter:** cada adaptador (`AdaptadorWhatsApp`, `AdaptadorEmail`, `AdaptadorSMS`) encapsula la API de su proveedor externo (`WhatsAppGateway`, `EmailGateway`, `SMSGateway`). El resto del sistema no conoce esas APIs.
- **Factory Method:** encapsula la lógica de creación de turnos dentro del creador (`CreadorTurno`), de modo que el cliente no hace `new` de las clases concretas.
- **Strategy:** cada estrategia de vista encapsula su forma de armar la agenda (diaria o semanal) detrás de `IEstrategiaVistaAgenda`.

## Ejemplo en el proyecto

### Clases seleccionadas

**`Turno`:** sus cinco atributos (`fecha`, `hora`, `estado`, `tipoConsulta`, `fechaRegistro`) son privados. El exterior puede **leer** el estado con `getEstado()` y `getFechaHora()`, pero no existe un `setEstado()` libre. Para modificarlo se usan:

- `establecerEstado(nuevoEstado)`: asigna el estado inicial al crearse el turno (CU-01, `establecerEstado("Pendiente")`), solo con valores válidos.
- `cambiarEstado(nuevoEstado)`: aplica una transición validada; por ejemplo, de `Pendiente` a `Presente` en el CU-02.
- `actualizarFechaHora(nuevaFecha, nuevaHora)`: cambia fecha y hora en una reprogramación (CU-03), sin permitir modificar cada atributo por separado.

**`GestorBloqueos`:** su lista `bloqueos` es privada. Nadie recibe la lista para agregarle o borrarle elementos: se pregunta con `estaBloqueado(fecha, hora)` u `obtenerMotivo(fecha, hora)` y se agrega con `bloquearRango(rango, motivo)`. `obtenerBloqueosPorFecha(fecha)` devuelve una **copia de solo lectura** para que `VistaCalendario` pueda mostrarlos sin poder modificarlos.

### Diagrama de clases

Se utilizan las capturas de clases que ya existen en el repositorio, en la carpeta [`diagramas/01-diagrama-clases/capturas-pilares/`](../../diagramas/01-diagrama-clases/capturas-pilares/). Ambas clases pertenecen al [diagrama de clases final](../../diagramas/01-diagrama-clases/06-clases-diagrama-final.png).

**Captura 1 – `Turno`:** todos sus atributos son privados (`-fecha`, `-hora`, `-estado`, `-tipoConsulta`) y solo expone métodos públicos: un getter de lectura (`getEstado()`) y métodos que modifican el estado de forma controlada (`establecerEstado()`, `cambiarEstado()`).

![Encapsulamiento - Turno](../../diagramas/01-diagrama-clases/capturas-pilares/poo-encapsulamiento-ejemplo-1.png)

> Ver captura en detalle: [poo-encapsulamiento-ejemplo-1.png](../../diagramas/01-diagrama-clases/capturas-pilares/poo-encapsulamiento-ejemplo-1.png)

**Captura 2 – `GestorBloqueos`:** su lista `-bloqueos` y sus `-reglasHorario` son privadas; el exterior solo puede bloquear y consultar mediante métodos públicos.

![Encapsulamiento - GestorBloqueos](../../diagramas/01-diagrama-clases/capturas-pilares/poo-encapsulamiento-ejemplo-2.png)

> Ver captura en detalle: [poo-encapsulamiento-ejemplo-2.png](../../diagramas/01-diagrama-clases/capturas-pilares/poo-encapsulamiento-ejemplo-2.png)

En las capturas, el encapsulamiento se lee en los **modificadores de visibilidad**: el cuadrado (`-`) indica atributo privado y el círculo (`+`) indica método público. Las capturas muestran los miembros principales de cada clase; la versión completa de `Turno` (con `fechaRegistro`, `getFechaHora()` y `actualizarFechaHora()`) y la clase `Bloqueo` se ven en el [diagrama de clases final](../../diagramas/01-diagrama-clases/06-clases-diagrama-final.png).

### Justificación de las clases seleccionadas

| Clase | Qué encapsula | Cómo lo protege |
| --- | --- | --- |
| `Turno` | El estado del turno y su fecha/hora | Atributos privados, getters de solo lectura, cambios validados con `establecerEstado`, `cambiarEstado` y `actualizarFechaHora` |
| `GestorBloqueos` | La lista de bloqueos y las reglas horarias | Lista privada; consultas mediante `estaBloqueado` y `obtenerMotivo`; copia de solo lectura al exponerla |
| `Bloqueo` | Fecha de inicio, fecha de fin y motivo | Atributos privados; responde con `contiene(fecha, hora)` en lugar de exponer sus fechas para que otro haga la cuenta |

> Observación de diseño: en el diagrama final, `Agenda` expone `getGestorBloqueos()` como método público. Esto debilita el encapsulamiento porque permite que un cliente acceda directamente al gestor. Una mejora sería quitar ese getter y que `Agenda` ofrezca solo las operaciones necesarias (`bloquearRango`). Por eso el encapsulamiento se ejemplifica con `Turno`, `GestorBloqueos` y `Bloqueo`.

## Ejemplo de Código

### Fragmento de código

> Pseudocódigo con sintaxis de Java: ilustra el diseño del proyecto y no busca ser código compilable.

```java
public class Turno {
    // Estado interno: privado, nadie lo toca directamente.
    private Date fecha;
    private Time hora;
    private String estado;
    private String tipoConsulta;
    private final DateTime fechaRegistro;

    private static final Set<String> ESTADOS_VALIDOS =
            Set.of("Pendiente", "Presente", "Cancelado", "Reprogramado");

    public Turno(Date fecha, Time hora, String tipoConsulta) {
        this.fecha = fecha;
        this.hora = hora;
        this.tipoConsulta = tipoConsulta;
        this.fechaRegistro = DateTime.now();
    }

    // Lectura controlada: solo getters, no hay setters públicos.
    public String getEstado()        { return estado; }
    public DateTime getFechaHora()   { /* devuelve fecha y hora combinadas */ }

    // Estado inicial: solo valores válidos.
    public void establecerEstado(String nuevoEstado) {
        if (!ESTADOS_VALIDOS.contains(nuevoEstado)) {
            throw new IllegalArgumentException("Estado inválido: " + nuevoEstado);
        }
        this.estado = nuevoEstado;
    }

    // Modificación controlada: el propio objeto valida la transición.
    public void cambiarEstado(String nuevoEstado) {
        if (!"Pendiente".equals(this.estado)) {
            throw new IllegalStateException("Solo un turno Pendiente puede cambiar de estado");
        }
        establecerEstado(nuevoEstado);
    }

    // Fecha y hora cambian juntas, como una sola operación de negocio.
    public void actualizarFechaHora(Date nuevaFecha, Time nuevaHora) {
        if (!"Pendiente".equals(this.estado)) {
            throw new IllegalStateException("Solo un turno Pendiente puede reprogramarse");
        }
        this.fecha = nuevaFecha;
        this.hora = nuevaHora;
        establecerEstado("Reprogramado");
    }
}

public class GestorBloqueos {
    private final List<Bloqueo> bloqueos = new ArrayList<>();
    private Map reglasHorario;

    public void bloquearRango(RangoFechaHora rango, String motivo) {
        bloqueos.add(new Bloqueo(rango, motivo));   // el Bloqueo guarda fechaInicio, fechaFin y motivo
    }

    public Boolean estaBloqueado(Date fecha, Time hora) {
        for (Bloqueo b : bloqueos) {
            if (b.contiene(fecha, hora)) return true;
        }
        return false;
    }

    // Copia de solo lectura: quien la recibe no puede alterar la lista interna.
    public List<Bloqueo> obtenerBloqueosPorFecha(Date fecha) {
        List<Bloqueo> delDia = /* bloqueos cuyo rango incluye la fecha */;
        return Collections.unmodifiableList(delDia);
    }
}
```

### Justificación técnica del código

**¿Cómo me doy cuenta en el código de que se están encapsulando los atributos?**

1. **Modificador `private` en todos los atributos** (`private String estado;`, `private final List<Bloqueo> bloqueos`). Si otra clase intenta hacer `turno.estado = "Cancelado";` el compilador lo rechaza. En UML se ve con el signo `-`.
2. **No hay setters públicos por atributo.** No existe `setEstado()`, `setFecha()` ni `setHora()`. Solo hay getters de lectura (`getEstado()`, `getFechaHora()`).
3. **Los cambios pasan por métodos con nombre del negocio que validan:** `cambiarEstado()` y `actualizarFechaHora()` lanzan una excepción si el turno no está `Pendiente`, y `establecerEstado()` rechaza valores fuera de `ESTADOS_VALIDOS`. El objeto **se protege a sí mismo**.
4. **Atributos `final`** (`fechaRegistro`, `bloqueos`): la referencia no puede reemplazarse después de construido el objeto.
5. **Copias de solo lectura:** `obtenerBloqueosPorFecha()` devuelve una lista no modificable. Si devolviera la lista original, cualquiera podría hacer `.clear()` y el encapsulamiento se rompería aunque el atributo fuera `private`.

Los métodos utilizados son los del diagrama de clases final (`getEstado`, `getFechaHora`, `establecerEstado`, `cambiarEstado`, `actualizarFechaHora`, `bloquearRango`, `estaBloqueado`, `obtenerBloqueosPorFecha` y `Bloqueo.contiene`).
