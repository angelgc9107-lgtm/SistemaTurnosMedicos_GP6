# Herencia

La **herencia** es el mecanismo por el cual una clase (subclase o clase hija) **reutiliza los atributos y métodos de otra clase** (superclase o clase padre) y agrega o redefine lo que la hace particular. Expresa una relación **"es un"**: un `Medico` **es una** `Persona`.

Su importancia en el diseño orientado a objetos es que evita repetir código: lo común se define una sola vez en la superclase y cada subclase hereda esa base y suma lo propio. Debe usarse solo cuando la relación "es un" es clara y estable; para comportamientos que pueden cambiar o combinarse conviene usar interfaces y composición.

En el consultorio intervienen tres roles: paciente, médico y secretaria. Los tres tienen nombre, apellido, DNI, teléfono, email, rol y estado activo, pero cada uno tiene datos y tareas propias: el paciente tiene número de afiliado, el médico tiene matrícula y especialidad, la secretaria tiene legajo.

**Relación con los principios SOLID:**

- **LSP (Sustitución de Liskov):** toda subclase debe poder reemplazar a su superclase sin que el sistema falle. `Paciente`, `Medico` y `Secretaria` pueden usarse donde se espera una `Persona`, y todas cumplen la misma postcondición de `notificar()`: el destinatario recibe el mensaje.
- **OCP (Abierto/Cerrado):** si el consultorio incorpora un nuevo rol (por ejemplo, un enfermero), se agrega una nueva subclase de `Persona` sin modificar `Persona` ni las subclases existentes.
- **SRP (Responsabilidad Única):** cada subclase solo agrega las responsabilidades de su rol; lo común queda en una sola clase.

**Relación con los patrones de diseño:**

- **Factory Method:** se apoya en jerarquías de herencia: el creador abstracto `CreadorTurno` con sus creadores concretos (`CreadorTurnoConsulta`, `CreadorTurnoPrimeraVez`, `CreadorTurnoControl`). Cada creador concreto hereda de `CreadorTurno` y redefine `crearTurno()`.
- **Strategy y Adapter:** usan herencia **de interfaz** (realización, `implements`): `EstrategiaVistaDiaria` y `EstrategiaVistaSemanal` implementan `IEstrategiaVistaAgenda`; los adaptadores implementan `INotificadorCanal`. En UML se dibuja con línea punteada y triángulo vacío.

## Ejemplo en el proyecto

### Clases seleccionadas

La jerarquía elegida es **`Persona` → `Paciente`, `Medico`, `Secretaria`**, tomada del paquete "Jerarquía de Personas" del diagrama de clases final.

- **`Persona`** es una **clase abstracta**: define los datos comunes (`nombre`, `apellido`, `dni`, `telefono`, `email`, `rol`, `estadoActivo`) y los métodos comunes (`getDatos()`, `getContacto()`, `notificar(mensaje)`). No se puede instanciar porque en el sistema nunca existe "una persona" genérica.
- **`Paciente`** hereda todo lo anterior y agrega `numeroAfiliado`, `historialMedico`, `solicitarTurno()` y `consultarHistorial()`.
- **`Medico`** hereda todo lo anterior y agrega `matricula`, `especialidad`, `definirDisponibilidad()` y `autorizarSobreturno()`.
- **`Secretaria`** hereda todo lo anterior y agrega `legajo`, `registrarTurno()` y `registrarPresencia()`.

Los atributos de `Persona` tienen visibilidad **protegida (`#`)**: son accesibles desde las subclases pero no desde clases ajenas a la jerarquía.

### Diagrama de clases

Se utilizan las capturas de clases que ya existen en el repositorio, en la carpeta [`diagramas/01-diagrama-clases/capturas-pilares/`](../../diagramas/01-diagrama-clases/capturas-pilares/). Las clases pertenecen al paquete "Jerarquía de Personas" del [diagrama de clases final](../../diagramas/01-diagrama-clases/06-clases-diagrama-final.png).

**Captura 1 – `Persona` → `Medico`:**

![Herencia - Persona y Medico](../../diagramas/01-diagrama-clases/capturas-pilares/poo-herencia-ejemplo-1.png)

> Ver captura en detalle: [poo-herencia-ejemplo-1.png](../../diagramas/01-diagrama-clases/capturas-pilares/poo-herencia-ejemplo-1.png)

**Captura 2 – `Persona` → `Secretaria`:**

![Herencia - Persona y Secretaria](../../diagramas/01-diagrama-clases/capturas-pilares/poo-herencia-ejemplo-2.png)

> Ver captura en detalle: [poo-herencia-ejemplo-2.png](../../diagramas/01-diagrama-clases/capturas-pilares/poo-herencia-ejemplo-2.png)

En las capturas se observa:

- `Persona` con el ícono **(A)** y el nombre en *cursiva*: es una clase **abstracta**.
- `notificar(mensaje: String)` **no** está en cursiva: es un método concreto definido en `Persona`, que `Medico` y `Secretaria` redefinen (aparece repetido en cada subclase).
- Una **línea continua terminada en triángulo vacío** que va de `Medico` y de `Secretaria` hacia `Persona`: es la notación UML de herencia (generalización).
- Los atributos de `Persona` con el rombo (`#`, protegido): las subclases pueden usarlos.
- Las subclases no repiten esos atributos: solo declaran los propios (`#matricula`, `#especialidad`, `#legajo`).

La tercera subclase, `Paciente`, hereda de `Persona` de la misma forma en el diagrama de clases final.

### Justificación de las clases seleccionadas

| Clase | Rol en la herencia | Justificación |
| --- | --- | --- |
| `Persona` | Superclase abstracta | Reúne los datos y métodos que comparten todos los usuarios del sistema. Evita repetir siete atributos y tres métodos en tres clases. |
| `Paciente` | Subclase | **Es una** persona; agrega datos de cobertura e historial y las acciones de solicitar y consultar turnos. |
| `Medico` | Subclase | **Es una** persona; agrega matrícula, especialidad y la gestión de su disponibilidad. |
| `Secretaria` | Subclase | **Es una** persona; agrega legajo y las tareas administrativas sobre los turnos. |

Las tres subclases cumplen la regla "es un" y pueden usarse donde se espera una `Persona` (por ejemplo, para obtener sus datos de contacto o enviarles una notificación) sin romper el comportamiento esperado.

## Ejemplo de Código

### Fragmento de código

> Pseudocódigo con sintaxis de Java: ilustra el diseño del proyecto y no busca ser código compilable. Las clases, atributos y métodos son los del diagrama de clases final.

```java
// Superclase abstracta: define lo común a todas las personas del consultorio.
public abstract class Persona {
    protected String nombre;
    protected String apellido;
    protected String telefono;
    protected String email;
    protected String rol;
    protected Boolean estadoActivo;
    protected String dni;

    protected Persona(String nombre, String apellido, String dni,
                      String telefono, String email, String rol) {
        this.nombre = nombre;
        this.apellido = apellido;
        this.dni = dni;
        this.telefono = telefono;
        this.email = email;
        this.rol = rol;
        this.estadoActivo = true;
    }

    public String getDatos()    { return apellido + ", " + nombre + " (DNI " + dni + ")"; }
    public String getContacto() { return telefono + " / " + email; }

    // Método concreto, como en el diagrama: las subclases pueden redefinirlo.
    public void notificar(String mensaje) {
        System.out.println("Notificación para " + getDatos() + ": " + mensaje);
    }
}

// Subclase: hereda con "extends" y agrega lo propio.
public class Medico extends Persona {
    protected String matricula;
    protected String especialidad;

    public Medico(String nombre, String apellido, String dni, String telefono,
                  String email, String matricula, String especialidad) {
        super(nombre, apellido, dni, telefono, email, "MEDICO");  // inicializa la parte heredada
        this.matricula = matricula;
        this.especialidad = especialidad;
    }

    public void definirDisponibilidad(Date fecha, String horario) { /* ... */ }
    public void autorizarSobreturno(Turno turno)                  { /* ... */ }

    @Override
    public void notificar(String mensaje) {
        // Usa atributos heredados (protected) sin redeclararlos.
        System.out.println("Dr/a. " + apellido + " (" + matricula + "): " + mensaje);
    }
}

public class Secretaria extends Persona {
    protected String legajo;

    public Secretaria(String nombre, String apellido, String dni,
                      String telefono, String email, String legajo) {
        super(nombre, apellido, dni, telefono, email, "SECRETARIA");
        this.legajo = legajo;
    }

    public void registrarPresencia(Turno turno) { /* ... */ }

    @Override
    public void notificar(String mensaje) {
        System.out.println("Secretaría (legajo " + legajo + "): " + mensaje);
    }
}

// Uso:
Medico medico = new Medico("Ana", "López", "30111222", "1155550000",
                           "ana@consultorio.com", "MN-12345", "Clínica");
medico.getDatos();        // método HEREDADO de Persona, Medico no lo declara
// new Persona(...);      // ERROR: Persona es abstracta, no se puede instanciar
```

### Justificación técnica del código

**¿Cómo me doy cuenta en el código de que se está utilizando herencia?**

1. **Palabra clave `extends`:** `class Medico extends Persona` declara que `Medico` es subclase de `Persona`. Es la marca principal de herencia en Java.
2. **Llamada a `super(...)` en el constructor:** el constructor de `Medico` invoca al constructor de `Persona` para inicializar los atributos heredados. Si `Medico` no heredara, `super(nombre, apellido, ...)` no tendría sentido.
3. **Uso de atributos que la subclase no declara:** dentro de `Medico.notificar()` se usa `apellido`, que está declarado en `Persona`, no en `Medico`. Eso solo es posible porque lo hereda y porque es `protected`.
4. **Llamada a métodos heredados:** `medico.getDatos()` funciona aunque `Medico` no define `getDatos()`; lo hereda de `Persona`.
5. **Anotación `@Override`:** indica que la subclase redefine un método de la superclase (`notificar`), tal como figura en el diagrama, donde el método aparece en `Persona` y se repite en `Medico` y `Secretaria`.
6. **`abstract class Persona`:** la superclase se declara abstracta, por eso `new Persona(...)` no es válido. Existe solo para ser heredada.

La salida por pantalla (`System.out.println`) es ilustrativa: representa el envío del aviso sin agregar clases que no existen en el modelo del proyecto.
