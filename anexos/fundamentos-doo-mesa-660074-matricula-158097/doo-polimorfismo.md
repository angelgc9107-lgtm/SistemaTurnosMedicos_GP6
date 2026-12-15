# Polimorfismo

[← Volver al índice](fundamentos-doo.md)

## 1. Explicación

El **polimorfismo** ("muchas formas") permite que **un mismo mensaje produzca comportamientos distintos según el tipo real del objeto que lo recibe**. El código cliente trabaja con un tipo general (una superclase o una interfaz) y, en tiempo de ejecución, se ejecuta la versión del método que corresponde a la clase concreta. A esto se lo llama **ligadura dinámica**.

La ventaja es que el cliente no necesita preguntar "¿de qué tipo sos?" con `if` o `switch`: envía el mensaje y cada objeto sabe cómo responder.

En el consultorio, "avisarle algo a alguien" significa cosas distintas según la persona: al paciente se le manda un mensaje al celular, al médico se le muestra una alerta en su panel y a la secretaria se le avisa en el sistema de gestión. Quien da el aviso solo dice "notificar"; cada persona lo recibe por su canal.

## 2. Ejemplo en el proyecto

**Ejemplo 1 — `notificar(mensaje)` en la jerarquía de `Persona` (polimorfismo por herencia).**
El método `notificar(mensaje)` se declara en `Persona` y cada subclase lo redefine:

| Clase | Comportamiento de `notificar(mensaje)` | Fuente en el proyecto |
| --- | --- | --- |
| `Paciente` | Envía el mensaje al teléfono del paciente a través de `ServicioNotificacion` | Captura de polimorfismo 1 y 2, [pilares-poo.md](../analisis-funcional/pilares-poo.md) |
| `Medico` | Publica una alerta en el panel médico | Captura de polimorfismo 1, pilares-poo.md |
| `Secretaria` | Envía una alerta al sistema de gestión administrativo | Captura de polimorfismo 2, pilares-poo.md |

En el CU-02 (Registrar llegada del paciente), `LlegadaPaciente.notificarMedico(medico)` invoca `notificar(...)` sin saber cómo se entrega el aviso.

**Ejemplo 2 — `INotificadorCanal` (polimorfismo por interfaz, patrón Adapter).**
`ServicioNotificacion` tiene una lista de `INotificadorCanal` y le envía a cada elemento el mismo mensaje `enviarConfirmacion(...)`. `AdaptadorWhatsApp` lo resuelve con `WhatsAppGateway.sendMessage(...)` y `AdaptadorEmail` con `EmailGateway.sendEmail(...)`. El servicio no sabe qué canal concreto está usando.

## 3. Diagrama de clases (capturas del proyecto)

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

> Nota: las notas de las capturas indican que `Paciente.notificar()` envía un **SMS**, mientras que el [documento de pilares del proyecto](../analisis-funcional/pilares-poo.md) y el RF7 indican **WhatsApp** para las confirmaciones. El canal concreto no cambia el ejemplo: lo importante es que cada subclase responde al mismo mensaje a su manera.

En UML el polimorfismo no tiene un símbolo propio: se reconoce porque **la misma firma** (`+notificar(mensaje: String)` o `+enviarConfirmacion(...)`) aparece en la superclase o interfaz **y se repite** en cada subclase o implementación.

## 4. Fragmento de código

```java
// ---------- Ejemplo 1: polimorfismo por herencia ----------
public abstract class Persona {
    protected String nombre, apellido, telefono;
    public abstract void notificar(String mensaje);
}

public class Paciente extends Persona {
    private final ServicioNotificacion servicio;
    @Override
    public void notificar(String mensaje) {
        servicio.enviarMensaje(telefono, mensaje);        // mensaje al teléfono del paciente
    }
}

public class Medico extends Persona {
    protected String matricula;
    @Override
    public void notificar(String mensaje) {
        PanelMedico.publicarAlerta(matricula, mensaje);   // alerta en el panel médico
    }
}

public class Secretaria extends Persona {
    protected String legajo;
    @Override
    public void notificar(String mensaje) {
        SistemaGestion.registrarAlerta(legajo, mensaje);  // sistema de gestión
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
    boolean enviarConfirmacion(DatosContacto contacto, Date fecha, String hora, String medico);
}

public class AdaptadorWhatsApp implements INotificadorCanal {
    private final WhatsAppGateway clienteWA;
    @Override
    public boolean enviarConfirmacion(DatosContacto c, Date fecha, String hora, String medico) {
        String texto = "Turno confirmado " + fecha + " " + hora + " con " + medico;
        return clienteWA.sendMessage(c.getTelefono(), texto).isOk();
    }
}

public class AdaptadorEmail implements INotificadorCanal {
    private final EmailGateway clienteEmail;
    @Override
    public boolean enviarConfirmacion(DatosContacto c, Date fecha, String hora, String medico) {
        return clienteEmail.sendEmail(c.getEmail(), "Confirmación de turno",
                "<p>Turno " + fecha + " " + hora + " con " + medico + "</p>");
    }
}

public class ServicioNotificacion {
    private final List<INotificadorCanal> adaptadores = new ArrayList<>();

    public void agregarAdaptador(INotificadorCanal adaptador) { adaptadores.add(adaptador); }

    public boolean enviarConfirmacion(DatosContacto c, Date fecha, String hora, String medico) {
        boolean alguno = false;
        for (INotificadorCanal canal : adaptadores) {     // no sabe qué canal es cada uno
            alguno |= canal.enviarConfirmacion(c, fecha, hora, medico);
        }
        return alguno;
    }
}
```
> Pseudocódigo con sintaxis de Java: ilustra el diseño del proyecto y no busca ser código compilable.

### Justificación técnica del código

**¿Cómo me doy cuenta en el código de que se está utilizando polimorfismo?**

1. **Variable de tipo general, objeto de tipo concreto:** `Persona destinatario = medico;` o `INotificadorCanal canal`. El tipo declarado es la superclase o interfaz; el objeto real es una subclase o implementación.
2. **El mismo método redefinido en varias clases con `@Override`:** `notificar()` aparece en `Paciente`, `Medico` y `Secretaria`; `enviarConfirmacion()` en cada adaptador.
3. **El cliente no tiene `if`, `switch` ni `instanceof` sobre el tipo:** el `for` recorre una `List<Persona>` y llama a `p.notificar(...)`. Qué código se ejecuta lo decide el objeto en tiempo de ejecución (ligadura dinámica).
4. **Agregar un tipo nuevo no cambia el cliente:** si se suma un `AdaptadorSMS` (ya presente en el diagrama del patrón Adapter), `ServicioNotificacion.enviarConfirmacion()` no se modifica.

## 5. Justificación de las clases seleccionadas

| Clase | Rol en el polimorfismo |
| --- | --- |
| `Persona` | Tipo general. Declara el contrato `notificar(mensaje)` que todas las subclases deben cumplir. |
| `Paciente`, `Medico`, `Secretaria` | Formas concretas. Cada una responde al mismo mensaje por su propio canal. |
| `LlegadaPaciente` | Cliente. Envía `notificar()` sin conocer el canal. |
| `INotificadorCanal` | Tipo general por interfaz. Define `enviarConfirmacion(...)`. |
| `AdaptadorWhatsApp`, `AdaptadorEmail` | Implementaciones intercambiables de la misma interfaz. |
| `ServicioNotificacion` | Cliente. Recorre sus adaptadores y les envía el mismo mensaje a todos. |

## 6. Relación con SOLID

- **OCP (Abierto/Cerrado):** el polimorfismo es lo que hace posible extender sin modificar. Un nuevo rol o un nuevo canal se agrega como una clase nueva; `LlegadaPaciente` y `ServicioNotificacion` quedan cerrados a modificación.
- **LSP (Sustitución de Liskov):** para que el polimorfismo funcione, cualquier subclase tiene que poder reemplazar a la base. Todas las versiones de `notificar()` cumplen la misma postcondición (el destinatario recibe el mensaje), solo cambia el canal.
- **DIP (Inversión de Dependencias):** `ServicioNotificacion` depende de la abstracción `INotificadorCanal` y no de `WhatsAppGateway` o `EmailGateway`. El polimorfismo permite inyectar cualquier implementación.

## 7. Relación con los patrones de diseño

- **Adapter (estructural):** cada adaptador traduce la interfaz común `INotificadorCanal` a la API concreta de su proveedor. El polimorfismo permite que `ServicioNotificacion` los trate a todos igual.
- **Strategy (comportamiento):** `EstrategiaVistaDiaria` y `EstrategiaVistaSemanal` implementan `IEstrategiaVistaAgenda`; el sistema cambia la forma de mostrar la agenda intercambiando la estrategia, sin `if` por tipo de vista.
- **Factory Method (creacional):** `crearTurno()` devuelve el tipo abstracto `Turno`, pero cada creador concreto instancia un tipo distinto; luego `calcularDuracion()` responde 30 o 15 minutos según la subclase real.

[← Anterior: Herencia](doo-herencia.md) · [Volver al índice](fundamentos-doo.md)