# Encapsulamiento

[← Volver al índice](fundamentos-doo.md)

## 1. Explicación

El **encapsulamiento** consiste en guardar los datos de un objeto junto con los métodos que los manipulan y **proteger esos datos del acceso directo desde afuera**. El estado interno se declara privado y solo puede leerse o modificarse a través de métodos públicos que controlan qué cambios son válidos.

Mientras la abstracción decide **qué** se muestra, el encapsulamiento es el mecanismo que **impide** que se toque lo que no se muestra.

En el consultorio: nadie puede "tachar a mano" el estado de un turno en la planilla. Si un paciente llega, se registra su presencia; si cancela, se cancela por el procedimiento correspondiente. El sistema replica esa regla: el estado del `Turno` solo cambia mediante métodos que validan la operación.

## 2. Ejemplo en el proyecto

**Ejemplo 1 — `Turno`:** sus cinco atributos (`fecha`, `hora`, `estado`, `tipoConsulta`, `fechaRegistro`) son privados. El exterior puede **leer** el estado con `getEstado()` y `getFechaHora()`, pero no existe un `setEstado()` libre. Para modificarlo se usan:

- `establecerEstado(nuevoEstado)`: asigna el estado inicial al crearse el turno (CU-01, `establecerEstado("Pendiente")`), solo con valores válidos.
- `cambiarEstado(nuevoEstado)`: aplica una transición validada; por ejemplo, de `Pendiente` a `Presente` en el CU-02.
- `actualizarFechaHora(nuevaFecha, nuevaHora)`: cambia fecha y hora en una reprogramación (CU-03), sin permitir modificar cada atributo por separado.

**Ejemplo 2 — `GestorBloqueos`:** su lista `bloqueos` es privada. Nadie recibe la lista para agregarle o borrarle elementos: se pregunta con `estaBloqueado(fecha, hora)` u `obtenerMotivo(fecha, hora)` y se agrega con `bloquearRango(rango, motivo)`. `obtenerBloqueosPorFecha(fecha)` devuelve una **copia de solo lectura** para que `VistaCalendario` pueda mostrarlos sin poder modificarlos.

**Ejemplo 3 — `Agenda`:** su `listaTurnos` es privada y está en composición con `Turno`. Los turnos solo se agregan mediante `registrarTurno(datos)`, que antes valida restricciones y disponibilidad.

## 3. Diagrama de clases (capturas del proyecto)

Se utilizan las capturas de clases que ya existen en el repositorio, en la carpeta [`diagramas/01-diagrama-clases/capturas-pilares/`](../../diagramas/01-diagrama-clases/capturas-pilares/). Ambas clases pertenecen al [diagrama de clases final](../../diagramas/01-diagrama-clases/06-clases-diagrama-final.png).

**Captura 1 – `Turno`:** todos sus atributos son privados (`-fecha`, `-hora`, `-estado`, `-tipoConsulta`) y solo expone métodos públicos: un getter de lectura (`getEstado()`) y métodos que modifican el estado de forma controlada (`establecerEstado()`, `cambiarEstado()`).

![Encapsulamiento - Turno](../../diagramas/01-diagrama-clases/capturas-pilares/poo-encapsulamiento-ejemplo-1.png)

> Ver captura en detalle: [poo-encapsulamiento-ejemplo-1.png](../../diagramas/01-diagrama-clases/capturas-pilares/poo-encapsulamiento-ejemplo-1.png)

**Captura 2 – `GestorBloqueos`:** su lista `-bloqueos` y sus `-reglasHorario` son privadas; el exterior solo puede bloquear y consultar mediante métodos públicos.

![Encapsulamiento - GestorBloqueos](../../diagramas/01-diagrama-clases/capturas-pilares/poo-encapsulamiento-ejemplo-2.png)

> Ver captura en detalle: [poo-encapsulamiento-ejemplo-2.png](../../diagramas/01-diagrama-clases/capturas-pilares/poo-encapsulamiento-ejemplo-2.png)

En las capturas, el encapsulamiento se lee en los **modificadores de visibilidad**: el cuadrado (`-`) indica atributo privado y el círculo (`+`) indica método público. Las capturas muestran los miembros principales de cada clase; la versión completa de `Turno` (con `fechaRegistro`, `getFechaHora()` y `actualizarFechaHora()`) y la clase `Bloqueo` se ven en el [diagrama de clases final](../../diagramas/01-diagrama-clases/06-clases-diagrama-final.png). La clase `Agenda`, mencionada en el ejemplo 3, se ve en el anexo de [Abstracción](doo-abstraccion.md).

## 4. Fragmento de código

```java
public class Turno {
    // Estado interno: privado, nadie lo toca directamente.
    private Date fecha;
    private Time hora;
    private String estado;
    private String tipoConsulta;
    private final Date fechaRegistro;

    private static final Set<String> ESTADOS_VALIDOS =
            Set.of("Pendiente", "Presente", "Cancelado", "Reprogramado");

    public Turno(Date fecha, Time hora, String tipoConsulta) {
        this.fecha = fecha;
        this.hora = hora;
        this.tipoConsulta = tipoConsulta;
        this.fechaRegistro = new Date();
    }

    // Lectura controlada: solo getters, no hay setters públicos.
    public String getEstado()      { return estado; }
    public Date   getFechaHora()   { return combinar(fecha, hora); }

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
    private final Map<String, Object> reglasHorario;

    public GestorBloqueos(Map<String, Object> reglasHorario) {
        this.reglasHorario = reglasHorario;
    }

    public void bloquearRango(RangoFechaHora rango, String motivo) {
        bloqueos.add(new Bloqueo(rango.getFechaInicio(), rango.getFechaFin(), motivo));
    }

    public boolean estaBloqueado(Date fecha, Time hora) {
        return bloqueos.stream().anyMatch(b -> b.contiene(fecha, hora));
    }

    // Copia defensiva: quien la recibe no puede alterar la lista interna.
    public List<Bloqueo> obtenerBloqueosPorFecha(Date fecha) {
        return Collections.unmodifiableList(
                bloqueos.stream().filter(b -> b.contiene(fecha, null)).toList());
    }
}
```
> Pseudocódigo con sintaxis de Java: ilustra el diseño del proyecto y no busca ser código compilable.

### Justificación técnica del código

**¿Cómo me doy cuenta en el código de que se están encapsulando los atributos?**

1. **Modificador `private` en todos los atributos** (`private String estado;`, `private final List<Bloqueo> bloqueos`). Si otra clase intenta hacer `turno.estado = "Cancelado";` el compilador lo rechaza. En UML se ve con el signo `-`.
2. **No hay setters públicos por atributo.** No existe `setEstado()`, `setFecha()` ni `setHora()`. Solo hay getters de lectura (`getEstado()`, `getFechaHora()`).
3. **Los cambios pasan por métodos con nombre del negocio que validan:** `cambiarEstado()` lanza una excepción si la transición no es válida y `establecerEstado()` rechaza valores fuera de `ESTADOS_VALIDOS`. El objeto **se protege a sí mismo**.
4. **Atributos `final`** (`fechaRegistro`, `bloqueos`): la referencia no puede reemplazarse después de construido el objeto.
5. **Copias defensivas:** `obtenerBloqueosPorFecha()` devuelve una lista no modificable. Si devolviera la lista original, cualquiera podría hacer `.clear()` y el encapsulamiento se rompería aunque el atributo fuera `private`.

## 5. Justificación de las clases seleccionadas

| Clase | Qué encapsula | Cómo lo protege |
| --- | --- | --- |
| `Turno` | El estado del turno y su fecha/hora | Atributos privados, getters de solo lectura, cambios validados con `establecerEstado`, `cambiarEstado` y `actualizarFechaHora` |
| `Agenda` | La colección de turnos y el gestor de bloqueos | `listaTurnos` privada; los turnos se agregan solo con `registrarTurno()`, que valida antes |
| `GestorBloqueos` | La lista de bloqueos y las reglas horarias | Lista privada y `final`; consultas mediante `estaBloqueado` y `obtenerMotivo`; copia defensiva al exponerla |
| `Bloqueo` | Fecha de inicio, fecha de fin y motivo | Atributos privados; responde con `contiene(fecha, hora)` en lugar de exponer sus fechas para que otro haga la cuenta |

> Observación de diseño: en el diagrama final, `Agenda` expone `getGestorBloqueos()` como método público. Esto debilita el encapsulamiento porque permite que un cliente acceda directamente al gestor. Una mejora sería quitar ese getter y que `Agenda` ofrezca solo las operaciones necesarias (`bloquearRango`, `estaBloqueado`). Por eso el encapsulamiento se ejemplifica principalmente con `Turno`, `GestorBloqueos` y `Bloqueo`.

## 6. Relación con SOLID

- **SRP (Responsabilidad Única):** cada clase es dueña de sus propios datos y de las reglas que los protegen. `Turno` se ocupa de la validez de su estado; `GestorBloqueos`, de sus bloqueos. Ninguna otra clase necesita conocer esas reglas.
- **OCP (Abierto/Cerrado):** como el estado interno no está expuesto, se puede cambiar su representación (por ejemplo, pasar `estado` de `String` a un `enum EstadoTurno`) sin modificar las clases que usan `Turno`.
- **LSP (Sustitución de Liskov):** cuando una subclase hereda, no puede saltearse las validaciones de la clase base porque los atributos son privados; esto ayuda a que las subclases respeten los invariantes de la base.

## 7. Relación con los patrones de diseño

- **Adapter:** cada adaptador (`AdaptadorWhatsApp`, `AdaptadorEmail`, `AdaptadorSMS`) encapsula la API de su proveedor externo (`WhatsAppGateway`, `EmailGateway`, `SMSGateway`). El resto del sistema no conoce esas APIs.
- **Factory Method:** encapsula la lógica de creación de turnos dentro del creador (`CreadorTurno`), de modo que el cliente no hace `new` de las clases concretas.
- **Strategy:** cada estrategia de vista encapsula su forma de armar la agenda (diaria o semanal) detrás de `IEstrategiaVistaAgenda`.

[← Anterior: Abstracción](doo-abstraccion.md) · [Volver al índice](fundamentos-doo.md) · [Siguiente: Herencia →](doo-herencia.md)
