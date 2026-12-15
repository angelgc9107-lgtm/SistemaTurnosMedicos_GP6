# Abstracción

[← Volver al índice](fundamentos-doo.md)

## 1. Explicación

La **abstracción** consiste en representar un concepto del mundo real quedándonos solo con lo que es relevante para el sistema y ocultando los detalles de cómo se resuelve internamente. Una clase abstraída le muestra al resto del sistema **qué puede hacer** (sus métodos públicos, con nombres del negocio) y esconde **cómo lo hace**.

En el consultorio, la secretaria no necesita saber cómo se guarda internamente la lista de turnos ni cómo se verifica que una franja esté libre: solo necesita poder pedir "registrar un turno", "consultar disponibilidad" o "bloquear un rango horario". Eso es exactamente lo que ofrece la clase `Agenda`.

## 2. Ejemplo en el proyecto

El ejemplo elegido es el flujo del **CU-04 Bloquear horario**:

1. La pantalla de la secretaria le pide a `ControlSistema` que confirme un bloqueo.
2. `ControlSistema` no valida nada ni guarda nada: **delega** en `Agenda` mediante un único mensaje, `bloquearRango(rango, motivo)`.
3. `Agenda` resuelve el pedido internamente usando dos colaboradores que el cliente no conoce:
   - `ValidadorDisponibilidad`, que verifica que el rango sea válido y no choque con turnos;
   - `GestorBloqueos`, que registra el bloqueo.
4. `Agenda` devuelve un `Resultado` (`ok` o `error`), sin exponer cómo llegó a esa respuesta.

Para `ControlSistema`, la `Agenda` es una "caja negra" que sabe bloquear horarios. Si mañana cambia la forma de validar o de almacenar los bloqueos, `ControlSistema` no se entera.

## 3. Diagrama de clases (capturas del proyecto)

Se utilizan las capturas de clases que ya existen en el repositorio, en la carpeta [`diagramas/01-diagrama-clases/capturas-pilares/`](../../diagramas/01-diagrama-clases/capturas-pilares/). Ambas clases pertenecen al [diagrama de clases final](../../diagramas/01-diagrama-clases/06-clases-diagrama-final.png).

**Captura 1 – `Agenda`:** la abstracción. Expone operaciones con nombre del negocio (`consultarDisponibilidad`, `registrarTurno`, `bloquearRango`, etc.) y oculta su estado (`-listaTurnos`, `-gestorBloqueos`).

![Abstracción - Agenda](../../diagramas/01-diagrama-clases/capturas-pilares/poo-abstraccion-ejemplo-1.png)

> Ver captura en detalle: [poo-abstraccion-ejemplo-1.png](../../diagramas/01-diagrama-clases/capturas-pilares/poo-abstraccion-ejemplo-1.png)

**Captura 2 – `ControlSistema`:** el cliente. Solo tiene métodos públicos de coordinación y ningún atributo: no guarda turnos ni bloqueos, todo lo delega en `Agenda`.

![Abstracción - ControlSistema](../../diagramas/01-diagrama-clases/capturas-pilares/poo-abstraccion-ejemplo-2.png)

> Ver captura en detalle: [poo-abstraccion-ejemplo-2.png](../../diagramas/01-diagrama-clases/capturas-pilares/poo-abstraccion-ejemplo-2.png)

En el [diagrama de clases final](../../diagramas/01-diagrama-clases/06-clases-diagrama-final.png), `ControlSistema` se relaciona con `Agenda` mediante la asociación **"delega a"**, y `Agenda` se relaciona con `GestorBloqueos` y `ValidadorDisponibilidad` mediante asociaciones **"usa"**. `ControlSistema` no tiene relación directa con `GestorBloqueos` ni con `ValidadorDisponibilidad`: todo pasa por la abstracción `Agenda`. La captura de `GestorBloqueos` se encuentra en el anexo de [Encapsulamiento](doo-encapsulamiento.md).

## 4. Fragmento de código

```java
// Cliente: solo conoce QUÉ hace la Agenda, no CÓMO lo hace.
public class ControlSistema {
    private final Agenda agenda;

    public ControlSistema(Agenda agenda) {
        this.agenda = agenda;
    }

    public Resultado confirmarBloqueo(Date fechaInicio, Date fechaFin, String motivo) {
        RangoFechaHora rango = new RangoFechaHora(fechaInicio, fechaFin);
        return agenda.bloquearRango(rango, motivo);   // un solo mensaje, nombre del negocio
    }
}

// Abstracción: interfaz pública simple, detalle interno oculto.
public class Agenda {
    private final List<Turno> listaTurnos = new ArrayList<>();
    private final ValidadorDisponibilidad validador;   // colaborador oculto (asociación "usa")
    private final GestorBloqueos gestorBloqueos;       // colaborador oculto

    public Resultado bloquearRango(RangoFechaHora rango, String motivo) {
        if (!validador.validarRango(rango)) {
            return Resultado.error("El rango indicado no es válido o tiene turnos asignados");
        }
        gestorBloqueos.bloquearRango(rango, motivo);
        return Resultado.ok("Bloqueo registrado");
    }

    public List<Turno> consultarDisponibilidad(String matricula, Date semana)  { /* ... */ }
    public Turno registrarTurno(Map<String, Object> datos)                     { /* ... */ }
    public void reprogramarTurno(Turno turno, Date nuevaFecha, Time nuevaHora) { /* ... */ }
}
```
> Pseudocódigo con sintaxis de Java: ilustra el diseño del proyecto y no busca ser código compilable.

### Justificación técnica del código

- **¿Cómo me doy cuenta de que hay abstracción en el código?**
  - El cliente (`ControlSistema`) invoca **un único método público** con nombre del dominio (`bloquearRango`), sin pasos intermedios.
  - Los colaboradores `ValidadorDisponibilidad` y `GestorBloqueos` son **atributos privados** de `Agenda`: `ControlSistema` no tiene referencias a ellos ni sabe que existen.
  - El método devuelve un objeto de alto nivel (`Resultado.ok(...)` / `Resultado.error(...)`) en lugar de estructuras internas como la lista de bloqueos.
  - Si se reemplaza la lógica de validación, la firma `bloquearRango(rango, motivo)` no cambia y el cliente sigue compilando igual.
- En UML, la abstracción se ve en que el cliente solo se relaciona con `Agenda` ("delega a") y nunca con las clases de detalle.
- El atributo `validador` del código implementa la asociación "usa" entre `Agenda` y `ValidadorDisponibilidad` que figura en el diagrama final (en el diagrama aparece como relación y no como atributo).

## 5. Justificación de las clases seleccionadas

| Clase | Rol en la abstracción |
| --- | --- |
| `ControlSistema` | Cliente. Trabaja con la abstracción `Agenda` sin conocer su implementación. Coordina el caso de uso, no lo resuelve. |
| `Agenda` | Abstracción principal. Representa la agenda del médico y expone solo operaciones del negocio: consultar disponibilidad, registrar, reprogramar y bloquear. |
| `ValidadorDisponibilidad` | Detalle oculto. Encapsula las reglas para decidir si un rango es válido. |
| `GestorBloqueos` | Detalle oculto. Administra los bloqueos de la agenda. |
| `Resultado` | Abstracción de la respuesta: el cliente solo sabe si salió bien o mal y el mensaje, no cómo se calculó. |

Otro ejemplo de abstracción del proyecto es la clase **`Persona`**, declarada `abstract`: reúne lo esencial de cualquier persona del consultorio (nombre, apellido, DNI) y no se puede instanciar, porque en el sistema nunca existe "una persona" genérica, sino un `Paciente`, un `Medico` o una `Secretaria`.

## 6. Relación con SOLID

- **SRP (Responsabilidad Única):** la abstracción permitió separar responsabilidades: `ControlSistema` coordina, `Agenda` administra turnos, `ValidadorDisponibilidad` valida y `GestorBloqueos` registra bloqueos. Cada clase tiene un solo motivo de cambio.
- **DIP (Inversión de Dependencias):** los módulos de alto nivel dependen de abstracciones. En el proyecto esto se aplica con `INotificadorCanal` (el servicio de notificación no depende de WhatsApp ni de Email concretos) y con `IEstrategiaVistaAgenda`.
- **ISP (Segregación de Interfaces):** abstraer bien implica ofrecer interfaces chicas y específicas para cada cliente, en lugar de una interfaz enorme con métodos que algunos no usan.

## 7. Relación con los patrones de diseño

- **Factory Method:** el creador abstracto `CreadorTurno` define el método de creación sin decir qué tipo de turno concreto se construye.
- **Strategy:** `IEstrategiaVistaAgenda` abstrae "cómo se muestra la agenda" (diaria, semanal) detrás de una interfaz común.
- **Adapter:** `INotificadorCanal` abstrae el envío de confirmaciones; el sistema no conoce la API real de cada proveedor (WhatsApp, Email, SMS).

En los tres casos, el patrón se apoya en una abstracción (clase abstracta o interfaz) para que el código cliente dependa del **qué** y no del **cómo**.

[← Volver al índice](fundamentos-doo.md) · [Siguiente: Encapsulamiento →](doo-encapsulamiento.md)
