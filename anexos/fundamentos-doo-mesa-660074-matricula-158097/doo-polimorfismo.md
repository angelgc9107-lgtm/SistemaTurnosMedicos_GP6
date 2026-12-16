# Polimorfismo

El **polimorfismo** ("muchas formas") permite que **un mismo mensaje produzca comportamientos distintos según el tipo real del objeto que lo recibe**. El código cliente trabaja con un tipo general (una superclase o una interfaz) y, en tiempo de ejecución, se ejecuta la versión del método que corresponde a la clase concreta. A esto se lo llama **ligadura dinámica**.

Su importancia en el diseño orientado a objetos es que el cliente no necesita preguntar "¿de qué tipo sos?" con `if` o `switch`: envía el mensaje y cada objeto sabe cómo responder. Así se pueden agregar tipos nuevos sin modificar el código que los usa.

En el consultorio, "avisarle algo a alguien" significa cosas distintas según la persona: al paciente se le envía un SMS, al médico se le muestra una notificación en el panel médico y a la secretaria se le envía una alerta al sistema de gestión. Quien da el aviso solo dice "notificar"; cada persona lo recibe por su canal.

**Relación con los principios SOLID:**

- **OCP (Abierto/Cerrado):** el polimorfismo es lo que hace posible extender sin modificar. Un nuevo rol o un nuevo canal se agrega como una clase nueva; `LlegadaPaciente` y `ServicioNotificacion` quedan cerrados a modificación.
- **LSP (Sustitución de Liskov):** para que el polimorfismo funcione, cualquier subclase tiene que poder reemplazar a la base. Todas las versiones de `notificar()` cumplen la misma postcondición (el destinatario recibe el mensaje), solo cambia el canal.
- **DIP (Inversión de Dependencias):** `ServicioNotificacion` depende de la abstracción `INotificadorCanal` y no de los gateways concretos. El polimorfismo permite inyectar cualquier implementación.

**Relación con los patrones de diseño:**

- **Adapter (estructural):** cada adaptador traduce la interfaz común `INotificadorCanal` a la API concreta de su proveedor. El polimorfismo permite que `ServicioNotificacion` los trate a todos igual.
- **Strategy (comportamiento):** `EstrategiaVistaDiaria` y `EstrategiaVistaSemanal` implementan `IEstrategiaVistaAgenda`; el sistema cambia la forma de mostrar la agenda intercambiando la estrategia, sin `if` por tipo de vista.
- **Factory Method (creacional):** `crearTurno()` devuelve un `Turno`, pero cada creador concreto instancia un tipo de turno distinto (consulta, primera vez o control), y `calcularDuracion()` responde según el tipo real.

## Ejemplo en el proyecto

### Clases seleccionadas

**Ejemplo 1 — `notificar(mensaje)` en la jerarquía de `Persona` (polimorfismo por herencia).**
El método `notificar(mensaje)` se define en `Persona` y cada subclase lo redefine. El comportamiento de cada una es el que indican las notas de las capturas del proyecto:

| Clase | Comportamiento de `notificar(mensaje)` |
| --- | --- |
| `Paciente` | Envía un SMS al teléfono del paciente |
| `Medico` | Envía la notificación al panel médico |
| `Secretaria` | Envía una alerta al sistema de gestión |

En el CU-02 (Registrar llegada del paciente), `LlegadaPaciente.notificarMedico(medico)` invoca `notificar(...)` sin saber cómo se entrega el aviso.

**Ejemplo 2 — `INotificadorCanal` (polimorfismo por interfaz, patrón Adapter).**
`ServicioNotificacion` tiene una lista de `INotificadorCanal` y le envía a cada elemento el mismo mensaje `enviarConfirmacion(...)`. `AdaptadorSMS` lo resuelve con `SMSGateway.dispatch(...)` y `AdaptadorEmail` con `EmailGateway.sendEmail(...)`. El servicio no sabe qué canal concreto está usando.

### Diagrama de clases

Se utilizan las capturas de clases que ya existen en el repositorio, en la carpeta [`diagramas/01-diagrama-clases/capturas-pilares/`](../../diagramas/01-diagrama-clases/capturas-pilares/), y el diagrama del patrón Adapter del proyecto.

**Captura 1 – `Persona` → `Paciente` y `Medico`:** el mismo método `notificar(mensaje: String)` está en `Persona` y se repite en cada subclase; las notas indican qué hace cada una.

![Polimorfismo - Paciente y Medico](../../diagramas/01-diagrama-clases/capturas-pilares/poo-polimorfismo-ejemplo-1.png)

> Ver captura en detalle: [poo-polimorfismo-ejemplo-1.png](../../diagramas/01-diagrama-clases/capturas-pilares/poo-polimorfismo-ejemplo-1.png)

**Captura 2 – `Persona` → `Secretaria` y `Paciente`:**

![Polimorfismo - Secretaria y Paciente](../../diagramas/01-diagrama-clases/capturas-pilares/poo-polimorfismo-ejemplo-2.png)

> Ver captura en detalle: [poo-polimorfismo-ejemplo-2.png](../../diagramas/01-diagrama-clases/capturas-pilares/poo-polimorfismo-ejemplo-2.png)

**Captura 3 – Patrón Adapter:** `ServicioNotificacion` tiene una lista de `INotificadorCanal`, interfaz implementada por `AdaptadorWhatsApp`, `AdaptadorEmail` y `AdaptadorSMS` (línea punteada con triángulo vacío = realización).

![Polimorfismo - Patrón Adapter](../../diagramas/01-diagrama-clases/01-patron-estructural-adapter.png)

> Ver diagrama en detalle: [01-patron-estructural-adapter.png](../../diagramas/01-diagrama-clases/01-patron-estructural-adapter.png)

La clase `LlegadaPaciente`, que invoca la notificación con `notificarMedico(medico)`, se ve en el [diagrama de clases final](../../diagramas/01-diagrama-clases/06-clases-diagrama-final.png) (relación "notifica" hacia `Medico`).

En UML el polimorfismo no tiene un símbolo propio: se reconoce porque **la misma firma** (`+notificar(mensaje: String)` o `+enviarConfirmacion(...)`) aparece en la superclase o interfaz **y se repite** en cada subclase o implementación.

### Justificación de las clases seleccionadas

| Clase | Rol en el polimorfismo |
| --- | --- |
| `Persona` | Tipo general. Define el método `notificar(mensaje)` que todas las subclases pueden redefinir. |
| `Paciente`, `Medico`, `Secretaria` | Formas concretas. Cada una responde al mismo mensaje por su propio canal. |
| `LlegadaPaciente` | Cliente. Envía `notificar()` sin conocer el canal. |
| `INotificadorCanal` | Tipo general por interfaz. Define `enviarConfirmacion(...)`. |
| `AdaptadorSMS`, `AdaptadorEmail` | Implementaciones intercambiables de la misma interfaz. |
| `ServicioNotificacion` | Cliente. Recorre sus adaptadores y les envía el mismo mensaje a todos. |

## Ejemplo de Código

### Fragmento de código

> Pseudocódigo con sintaxis de Java: ilustra el diseño del proyecto y no busca ser código compilable. Las clases y métodos son los del diagrama de clases final y del diagrama del patrón Adapter.

```java
// ---------- Ejemplo 1: polimorfismo por herencia ----------
public abstract class Persona {
    protected String nombre, apellido, telefono;

    public void notificar(String mensaje) {
        System.out.println("Notificación para " + nombre + " " + apellido + ": " + mensaje);
    }
}

public class Paciente extends Persona {
    @Override
    public void notificar(String mensaje) {
        System.out.println("SMS a " + telefono + ": " + mensaje);          // SMS al paciente
    }
}

public class Medico extends Persona {
    protected String matricula;
    @Override
    public void notificar(String mensaje) {
        System.out.println("Panel médico [" + matricula + "]: " + mensaje); // notificación al panel médico
    }
}

public class Secretaria extends Persona {
    protected String legajo;
    @Override
    public void notificar(String mensaje) {
        System.out.println("Sistema de gestión [" + legajo + "]: " + mensaje); // alerta al sistema de gestión
    }
}

// Cliente: envía el mismo mensaje sin preguntar el tipo.
public class LlegadaPaciente {
    public void notificarMedico(Medico medico) {
        Persona destinatario = medico;                    // tipo declarado: Persona
        destinatario.notificar("El paciente llegó y está en sala de espera");
        // se ejecuta Medico.notificar() -> ligadura dinámica
    }
}

// Mismo mensaje, tres comportamientos distintos, sin if / instanceof:
List<Persona> involucrados = List.of(paciente, medico, secretaria);
for (Persona p : involucrados) {
    p.notificar("Turno reprogramado para el 20/12 a las 10:00");
}

// ---------- Ejemplo 2: polimorfismo por interfaz (Adapter) ----------
public interface INotificadorCanal {
    Boolean enviarConfirmacion(DatosContacto contacto, Date fecha, String hora, String medico);
}

public class AdaptadorSMS implements INotificadorCanal {
    private SMSGateway clienteSMS;
    @Override
    public Boolean enviarConfirmacion(DatosContacto c, Date fecha, String hora, String medico) {
        String texto = "Turno confirmado " + fecha + " " + hora + " con " + medico;
        DeliveryStatus estado = clienteSMS.dispatch(c.getTelefono(), texto);
        return estado != null;                            // el proveedor recibió el SMS
    }
}

public class AdaptadorEmail implements INotificadorCanal {
    private EmailGateway clienteEmail;
    @Override
    public Boolean enviarConfirmacion(DatosContacto c, Date fecha, String hora, String medico) {
        return clienteEmail.sendEmail(c.getEmail(), "Confirmación de turno",
                "<p>Turno " + fecha + " " + hora + " con " + medico + "</p>");
    }
}

public class ServicioNotificacion {
    private List<INotificadorCanal> adaptadores = new ArrayList<>();

    public void agregarAdaptador(INotificadorCanal adaptador) { adaptadores.add(adaptador); }

    public Boolean enviarConfirmacion(DatosContacto c, Date fecha, String hora, String medico) {
        Boolean alguno = false;
        for (INotificadorCanal canal : adaptadores) {     // no sabe qué canal es cada uno
            alguno = canal.enviarConfirmacion(c, fecha, hora, medico) || alguno;
        }
        return alguno;
    }
}
```

### Justificación técnica del código

**¿Cómo me doy cuenta en el código de que se está utilizando polimorfismo?**

1. **Variable de tipo general, objeto de tipo concreto:** `Persona destinatario = medico;` o `INotificadorCanal canal`. El tipo declarado es la superclase o interfaz; el objeto real es una subclase o implementación.
2. **El mismo método redefinido en varias clases con `@Override`:** `notificar()` aparece en `Paciente`, `Medico` y `Secretaria`; `enviarConfirmacion()` en cada adaptador.
3. **El cliente no tiene `if`, `switch` ni `instanceof` sobre el tipo:** el `for` recorre una `List<Persona>` y llama a `p.notificar(...)`. Qué código se ejecuta lo decide el objeto en tiempo de ejecución (ligadura dinámica).
4. **Agregar un tipo nuevo no cambia el cliente:** si se suma otro adaptador (por ejemplo, `AdaptadorWhatsApp`, ya presente en el diagrama del patrón Adapter), `ServicioNotificacion.enviarConfirmacion()` no se modifica.

El comportamiento de cada `notificar()` es el que documentan las notas de las capturas (SMS, panel médico, sistema de gestión). Como el panel médico y el sistema de gestión no están modelados como clases en el proyecto, el pseudocódigo representa cada envío con una salida por pantalla (`System.out.println`) en lugar de inventar clases que no existen en el modelo.
