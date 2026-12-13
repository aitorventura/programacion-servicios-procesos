<a id="hilos-en-una-app-real"></a>

# 🧩 1. Hilos en una aplicación real: dónde ya los estás usando

![Hilos en una aplicación real](diapositivas/hilos-en-una-app-real.pdf){ type=application/pdf style="width:100%;min-height:80vh" }

!!! info "Descarga de diapositivas"
    [Descarga las diapositivas](diapositivas/hilos-en-una-app-real.pptx){target="_blank" rel="noopener"}

---

Este apartado es distinto a todos los anteriores: no vas a escribir código de producción — vas a aprender a **ver** algo que ya está pasando delante de ti sin que lo hayas notado. Ahora mismo, mientras tu aplicación Spring Boot atiende peticiones, hay varias tareas ejecutándose "a la vez" dentro de ella, sin que tú hayas escrito una sola línea de código pidiéndolo. El mecanismo detrás de eso tiene nombre — el **hilo** — y es el protagonista de todo este tema. Empecemos por ahí.

---

## 🧵 Proceso vs. hilo

Un **proceso** es un programa en ejecución con su propia memoria, aislada de la de otros procesos — cuando arrancas tu aplicación Spring Boot, la JVM entera es un proceso (puedes comprobarlo en el administrador de tareas de tu sistema: verás un proceso `java`).

Un **hilo** (*thread*) es una línea de ejecución **dentro** de ese proceso. Los hilos de una misma JVM pueden acceder a los mismos objetos, aunque cada uno conserva su propia pila de ejecución. Compartir datos permite colaborar, pero exige coordinar los cambios cuando varios hilos modifican el mismo objeto.

![Dos procesos JVM con sus propios hilos y objetos compartidos dentro de cada proceso.](img/hilos-en-una-app-real/01-proceso-e-hilos.png)

*Figura 1. Cada JVM tiene su propia memoria y sus hilos comparten los objetos del proceso. Elaboración propia.*


---

## 🏃 Concurrencia vs. paralelismo

La **concurrencia** permite que varias tareas avancen durante un mismo periodo. Con un solo núcleo, los hilos pueden avanzar por turnos. El **paralelismo** aparece cuando varias tareas ejecutan instrucciones al mismo tiempo, por ejemplo, en núcleos distintos. Es una forma de concurrencia.

![Dos tareas se intercalan en un núcleo o se ejecutan simultáneamente en dos núcleos.](img/hilos-en-una-app-real/02-concurrencia-y-paralelismo.png)

*Figura 2. Ejecución intercalada en un núcleo y simultánea en dos núcleos. Representación esquemática. Elaboración propia.*

El **planificador del sistema operativo decide** cuándo se ejecutan los hilos de plataforma que usamos en estos ejemplos. El reparto de turnos puede variar entre ejecuciones.


---

## 🚀 Crear hilos en Java

Java separa dos ideas que hasta ahora iban juntas: **qué** trabajo hay que hacer y **quién** lo va a ejecutar. `Runnable` describe el trabajo — es la orden de trabajo que le dejarías a un operario, con las instrucciones de qué hacer, pero todavía sin decir quién la ejecuta ni cuándo. `Thread` es el operario de verdad: al crearlo le entregas esa orden de trabajo (el `Runnable`) y, en cuanto le dices que empiece, la ejecuta de forma concurrente con los demás hilos. Si hay varios núcleos disponibles, algunos de esos hilos pueden llegar a ejecutarse realmente en paralelo.

La forma más directa de repartir una tarea entre varios hilos: implementar `Runnable` con el trabajo a hacer, y envolverlo en tantos `Thread` como operarios quieras poner a trabajar a la vez:

```java
public class HilosDemo {
    public static void main(String[] args) {
        Runnable tarea = () -> {
            for (int i = 0; i < 10; i++) {
                System.out.println(Thread.currentThread().getName() + ": " + i);
            }
        };

        new Thread(tarea, "Hilo-A").start();
        new Thread(tarea, "Hilo-B").start();
    }
}
```

!!! warning "`start()`, no `run()`"
    Si llamas directamente a `tarea.run()`, ejecutas ese código en el hilo actual, como una llamada a método normal — no se crea ningún hilo nuevo. `start()` es lo que de verdad arranca un hilo nuevo del sistema operativo, que ejecutará el `run()` de forma independiente.

Ejecuta este código dos veces seguidas: la salida por consola probablemente no será idéntica. El orden en que aparecen las líneas depende de las decisiones del planificador del sistema operativo y no está garantizado. Aunque tu ordenador tenga varios núcleos y los hilos puedan llegar a ejecutarse realmente en paralelo, esta salida por consola no permite demostrar si en un instante concreto estaban usando núcleos distintos o simplemente alternándose. Lo importante aquí es observar que ambos hilos avanzan de forma concurrente y que su orden de ejecución es no determinista.

<div class="grid" markdown>

![Primera ejecución: los dos hilos se entrelazan en casi cada línea](img/hilos-demo-ejecucion-1.png)

![Segunda ejecución: Hilo-A avanza casi entero antes de que el planificador le ceda el turno a Hilo-B](img/hilos-demo-ejecucion-2.png)

</div>

Las capturas muestran dos órdenes de salida válidos del mismo programa. El orden puede cambiar, y las líneas impresas por sí solas no permiten demostrar si los hilos estaban ejecutándose en paralelo.


---

## ⚠️ El problema central: compartir memoria

Cuando dos hilos modifican el mismo dato sin coordinación, puede aparecer una **condición de carrera**. El resultado depende del orden en que se intercalen sus lecturas y escrituras. Ese orden puede cambiar entre ejecuciones.

El ejemplo clásico: dos hilos incrementando un contador compartido 10.000 veces cada uno. Cópialo y ejecútalo tú mismo:

```java
class Contador {
    private int valor = 0;
    public void incrementar() { valor++; }
    public int getValor() { return valor; }
}

public class ContadorDemo {
    public static void main(String[] args) throws InterruptedException {
        Contador contador = new Contador();

        Runnable tarea = () -> {
            for (int i = 0; i < 10000; i++) {
                contador.incrementar();
            }
        };

        Thread t1 = new Thread(tarea);
        Thread t2 = new Thread(tarea);
        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println("Valor final: " + contador.getValor());
    }
}
```

`t1.join()`/`t2.join()` hace que el hilo principal —el que ha creado y arrancado `t1` y `t2`— se quede esperando a que cada uno termine su trabajo antes de seguir. Sin esas dos líneas, `main` podría llegar al `System.out.println("Valor final: ...")` mientras `t1` y `t2` todavía están incrementando el contador por su cuenta, y el número que verías no sería el resultado final de verdad, sino una foto a medio terminar.

Dos ejecuciones reales de este mismo código, en la misma máquina, una detrás de otra:

<div class="grid" markdown>

![Primera ejecución: valor final 17423](img/contador-demo-ejecucion-1.png)

![Segunda ejecución: valor final 12499](img/contador-demo-ejecucion-2.png)

</div>

Las dos ejecuciones dan resultados distintos y menores que 20.000. Alguna ejecución podría alcanzar 20.000 por casualidad, pero la condición de carrera seguiría presente. `valor++` implica leer el valor, sumarle uno y escribirlo. Si dos hilos leen el mismo valor antes de escribir, se pierde un incremento.

![Dos hilos pierden un incremento del contador. Con synchronized, adquieren el mismo lock por turnos y el valor final es dos.](img/hilos-en-una-app-real/03-incremento-y-synchronized.png)

*Figura 3. Pérdida de un incremento por acceso concurrente y protección del contador con synchronized. Elaboración propia.*

La solución básica es `synchronized`. Protege una **sección crítica** mediante el lock del objeto `Contador`. Ambos hilos utilizan el mismo contador y deben adquirir ese mismo lock para entrar en `incrementar()`. El orden A–B de la figura es un ejemplo. Cualquiera de los dos puede entrar primero.

```java
public synchronized void incrementar() { valor++; }
```

Cambia el `incrementar()` de tu `Contador` por esta versión y vuelve a ejecutar `ContadorDemo` — ahora ningún hilo puede leer, sumar y escribir mientras otro está a mitad de esos mismos tres pasos, así que el resultado deja de depender de qué orden gane la carrera:

![Con incrementar() sincronizado, el valor final es 20000, consistente en cada ejecución](img/contador-demo-synchronized.png)

El resultado es `20000` porque cada incremento queda protegido y el hilo principal espera a que ambos terminen con `join()`. La sincronización añade coordinación y puede introducir esperas.

!!! danger "El peligro opuesto: deadlock"
    Si te pasas de precavido bloqueando en exceso, puedes acabar con un **deadlock**: dos hilos esperando cada uno un recurso que tiene bloqueado el otro, sin que ninguno pueda avanzar nunca. `synchronized` resuelve la condición de carrera, pero mal usado crea un problema distinto.

---

## 🔄 El ciclo de vida de un hilo

Un hilo pasa por varios estados desde que se crea hasta que termina. Java permite consultar una instantánea con `Thread.getState()`.

![NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING y TERMINATED, con sus transiciones principales.](img/hilos-en-una-app-real/04-estados-del-hilo.png)

*Figura 4. Estados de un hilo en Java y sus transiciones principales. Elaboración propia.*

`RUNNABLE` incluye tanto estar ejecutando como estar listo para recibir CPU. `BLOCKED` significa que el hilo espera adquirir el monitor de una sección `synchronized`. Las operaciones de espera llevan a `WAITING` o `TIMED_WAITING`.

!!! note "El retorno desde wait()"
    El mapa simplifica el retorno desde `wait()`. Antes de continuar, el hilo debe recuperar el monitor y puede pasar por `BLOCKED`. `sleep()` conserva los locks que el hilo ya tiene.

Un hilo terminado permanece en `TERMINATED`. Para iniciar el trabajo en un hilo nuevo se llama a `start()`. Una llamada directa a `run()` ejecuta el código en el hilo que la realiza.

Nada de esto se queda en la teoría: puedes preguntarle a un hilo en qué estado está en cualquier momento con `getState()`. Retomando el `Contador` de antes —ahora con `incrementar()` ya `synchronized`, y con una pausa añadida solo para facilitar la observación—, el siguiente ejemplo está preparado para que puedas capturar **cinco de los seis estados**: `NEW`, `RUNNABLE`, `BLOCKED`, `TIMED_WAITING` y `TERMINATED`. `WAITING` no aparece en este ejemplo porque la pausa se realiza con `sleep()`, que coloca al hilo en `TIMED_WAITING`. Como `getState()` muestra una instantánea, el resultado exacto puede variar ligeramente según el planificador del sistema operativo.

```java
class Contador {
    private int valor = 0;

    public synchronized void incrementar() {
        valor++;
        dormir(2000); // pausa deliberada, solo para poder observar los estados con calma
    }

    public int getValor() { return valor; }

    private static void dormir(int milisegundos) {
        try {
            Thread.sleep(milisegundos);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}

public class EstadosDemo {
    public static void main(String[] args) throws InterruptedException {
        Contador contador = new Contador();

        Thread hilo1 = new Thread(contador::incrementar, "Hilo-1");
        System.out.println("Recién creado, sin start():   " + hilo1.getState()); // NEW

        Thread hilo2 = new Thread(contador::incrementar, "Hilo-2");
        hilo2.start();
        Thread.sleep(100); // le da tiempo a Hilo-2 a entrar primero y quedarse con el lock

        hilo1.start();
        System.out.println("Justo después de start():     " + hilo1.getState()); // RUNNABLE

        Thread.sleep(200); // Hilo-2 sigue dentro durmiendo; Hilo-1 ya está intentando entrar
        System.out.println("Compitiendo por el lock:      " + hilo1.getState()); // BLOCKED

        hilo2.join(); // en cuanto Hilo-2 suelta el lock, Hilo-1 entra y empieza su propia pausa
        Thread.sleep(200);
        System.out.println("Dentro ya, durmiendo:         " + hilo1.getState()); // TIMED_WAITING

        hilo1.join();
        System.out.println("Después de join():            " + hilo1.getState()); // TERMINATED

        System.out.println("Valor final: " + contador.getValor());
    }
}
```

!!! tip "Qué hace `Thread.currentThread().interrupt()`"
    `sleep()` puede terminar antes de tiempo si otro hilo llama a `.interrupt()` sobre este hilo — Java lo avisa lanzando `InterruptedException`. Volver a llamar a `interrupt()` dentro del propio `catch` es el patrón estándar para no perder ese aviso, por si algún código más arriba también necesita saber que ha pasado.

Ejecútalo tú mismo. Esta es una posible salida en la que se han conseguido capturar los cinco estados que busca este ejemplo:

![Salida de EstadosDemo: NEW, RUNNABLE, BLOCKED, TIMED_WAITING, TERMINATED, y Valor final: 2](img/estados-demo-salida.png)

La captura muestra una ejecución en la que se observaron los cinco estados buscados. Las pausas facilitan la observación, pero el momento exacto de cada cambio depende del planificador.


---

## 🪜 La escala de abstracción

Crear hilos con `Thread`/`Runnable` a mano funciona, pero no escala: crear un hilo nuevo por cada tarea, sin límite, puede agotar los recursos del sistema. Es como contratar a un operario nuevo para cada tarea que aparece, por pequeña que sea, y despedirlo en cuanto termina — funciona, pero es un despilfarro si las tareas no dejan de llegar. La siguiente capa de abstracción es un **`ExecutorService`**: un *pool* de hilos reutilizables, más parecido a tener una plantilla fija de operarios ya contratados, que van cogiendo la siguiente tarea de una lista en cuanto terminan la anterior, en vez de crear un hilo nuevo cada vez. Así se ve la diferencia entre los dos enfoques:

```mermaid
flowchart TB
    subgraph M["🔨 Un Thread nuevo por tarea"]
        direction TB
        T1["Tarea 1"] --> H1["🧍 Operario nuevo"] --> X1["🗑️ despedido"]
        T2["Tarea 2"] --> H2["🧍 Operario nuevo"] --> X2["🗑️ despedido"]
        T3["Tarea 3"] --> H3["🧍 Operario nuevo"] --> X3["🗑️ despedido"]
    end

    subgraph E["🏭 ExecutorService: plantilla fija"]
        direction TB
        Q["📋 Cola de tareas"]
        P1["🧍 Operario 1"]
        P2["🧍 Operario 2"]
        Q --> P1
        Q --> P2
        P1 -.->|"vuelve a por la siguiente"| Q
        P2 -.->|"vuelve a por la siguiente"| Q
    end
```

El pool reutiliza sus hilos para atender las siguientes tareas de la cola.

El `ExecutorService` ya resuelve el despilfarro de crear un hilo por tarea, pero sigue siendo trabajo tuyo: crear el *pool*, elegir su tamaño, y enviarle cada tarea explícitamente. Spring da un paso más y se encarga hasta de eso: por encima de `ExecutorService` están las abstracciones que vas a usar en los próximos apartados de este tema — tú ni siquiera gestionas la plantilla, solo escribes una nota en tu propio código (una anotación) y el framework se encarga de todo lo demás, sin que tengas que gestionar el `Thread`/`Runnable`/`ExecutorService` explícitamente. Los tres niveles, resumidos:

| Nivel | Qué haces tú | Quién gestiona los hilos |
|---|---|---|
| `Thread`/`Runnable` a mano | Creas y arrancas cada hilo tú mismo | Nadie — un hilo nuevo por cada `new Thread()` |
| `ExecutorService` | Envías tareas a un *pool* ya creado | El propio `ExecutorService`, reutilizando hilos |
| Abstracciones de Spring (próximos apartados) | Declaras una anotación en tu propio código | Spring, por debajo, con un `ExecutorService` propio |

---

## 🔍 Tu aplicación ya es multihilo

Siguiendo con la API de la librería que conoces de los temas anteriores, hay al menos un sitio donde ya hay varios hilos trabajando sin que tú lo hayas pedido — y vas a construir tú mismo un segundo sitio en la próxima actividad, siguiendo exactamente el mismo patrón.

### 1. El pool de Tomcat

Ya lo comprobaste experimentalmente en el Tema 1: dos peticiones simultáneas al endpoint lento (con su `Thread.sleep(2000)` simulado) no tardaban el doble, sino aproximadamente lo mismo que una sola. Ahora tienes el nombre técnico: Tomcat mantiene un **pool de hilos**, y cada petición HTTP se atiende en un hilo distinto de ese pool — este es el sitio donde ya lo tienes, sin haberlo pedido.

### 2. La próxima pieza — un listener que atiende mensajes

El pool de Tomcat funciona porque hay hilos dedicados a **atender** algo que llega desde fuera: entra una petición HTTP, y un hilo libre del pool se encarga de ella. Lo que vas a construir en la Actividad 3.1 sigue exactamente el mismo patrón, pero atendiendo otra cosa: en vez de peticiones HTTP, atiende **mensajes**. Todavía no lo tienes en tu proyecto — lo vas a montar tú mismo dentro de un momento, pero antes de ver el mecanismo, vale la pena entender **qué problema resuelve** y por qué merece la pena.

#### El problema, antes que la solución

Imagina que quieres que, cada vez que se crea, modifica o borra un `Libro`, quede un registro de esa actividad (qué ha pasado y cuándo) — algo útil para auditoría, pero que a quien hace el `POST` no le importa lo más mínimo. `ActividadService` es la pieza que ya sabe hacer eso: simplemente guarda ese registro en base de datos (una entidad más, con su propio repositorio), para poder consultarlo más adelante. La forma más directa de usarla: llamarla tú mismo, dentro de `LibroService.create()`, en el mismo hilo que atiende la petición:

```java
public LibroResponseDTO create(LibroCreateDTO dto) {
    Libro saved = libroRepository.save(mapToEntity(dto));
    actividadService.registrar("CREADO", "Libro", saved.getId().toString()); // en el mismo hilo A
    return mapToDTO(saved);
}
```

Funciona, pero **acopla** dos cosas que no tienen por qué ir juntas: el cliente que ha hecho el `POST` tiene que esperar a que termine también el registro de actividad antes de recibir su respuesta, aunque ese registro no forme parte de lo que realmente le importa. Si `registrar()` tardara, o si esa pieza fallara, se llevaría por delante la creación del libro entera — un problema secundario contaminando al principal.

La idea que soluciona esto: que el hilo A (el de la petición) haga solo lo esencial —guardar el libro— y **anuncie** que eso ha pasado, sin esperar a que nadie reaccione. Otro hilo, en su propio momento, se encarga de la parte no esencial.

#### Por qué un broker, y no simplemente otro hilo

Podrías pensar: ¿por qué no arrancar directamente un `new Thread()` para eso, sin meter nada más de por medio? Porque un hilo suelto no sobrevive a nada: si la aplicación se reinicia justo después de arrancarlo, ese registro se pierde para siempre, sin dejar rastro. Un **broker de mensajería** guarda el mensaje hasta que alguien lo consuma de verdad — y ese "alguien" ni siquiera tiene que existir todavía en el momento de publicar: el mensaje se queda esperando.

Antes de verlo en acción necesitas saber qué es **RabbitMQ**, porque es la primera vez que aparece en el curso. RabbitMQ es exactamente ese **broker de mensajería**: un servidor intermediario que recibe mensajes de quien los produce y los entrega a quien los consume, sin que productor y consumidor se conozcan entre sí ni tengan que estar activos al mismo tiempo. Funciona como una oficina de correos: echas una carta en un buzón sin saber quién la va a recoger ni cuándo, y la oficina se encarga de llevarla hasta el destinatario correcto.

Por dentro, esa "oficina de correos" tiene sus propias piezas, y cada una tiene su nombre. Los mensajes esperan en una **cola** — una lista de mensajes pendientes de procesar, como la bandeja de cartas sin repartir. Antes de llegar ahí, pasan por un **exchange**: el equivalente al clasificador de la oficina, que mira la "dirección" de cada mensaje (su *routing key*) y decide a qué cola (o colas) lo manda, según reglas de enrutado que tú mismo configuras. Y del lado de quien recibe está el **listener**: un trozo de código que se queda a la espera de que ocurra algo —en este caso, que llegue un mensaje a su cola— y reacciona cuando pasa, sin controlar él cuándo va a ocurrir ni tener que estar comprobándolo activamente. En Spring, `@RabbitListener` marca un método como ese tipo de código: Spring lo invoca automáticamente en cuanto llega un mensaje a la cola indicada, en **un hilo aparte, reservado por Spring para esto** — no en el hilo de quien publicó el mensaje.

#### La solución completa, con las dos mitades del flujo

Para hablar con RabbitMQ hace falta una dependencia nueva en el `pom.xml`, `spring-boot-starter-amqp` — es la que trae `RabbitTemplate`, `@RabbitListener` y todo lo que ves a continuación; sin ella, ninguna de estas anotaciones haría nada. La añadirás tú mismo en la próxima actividad.

Antes de nada, una pieza que suele generar dudas: el que publica solo conoce el **exchange** (`CATALOGO_EXCHANGE`); el que escucha solo conoce la **cola** (`ACTIVIDAD_LIBRO_QUEUE`) — ninguno de los dos menciona al otro directamente. Lo que conecta ambos nombres es un **binding**: una regla, independiente de publicador y consumidor, que asocia un exchange con una cola bajo un patrón de *routing key* concreto — es literalmente la ficha del clasificador de la oficina de correos ("todo lo que traiga esta dirección, a este casillero"), y es donde de verdad se decide el destino final de un mensaje.

```java
@Configuration
public class RabbitMQConfig {

    public static final String CATALOGO_EXCHANGE = "catalogo.exchange";
    public static final String ACTIVIDAD_LIBRO_QUEUE = "actividad.libro.queue";

    @Bean
    public TopicExchange catalogoExchange() {
        return new TopicExchange(CATALOGO_EXCHANGE);
    }

    @Bean
    public Queue actividadLibroQueue() {
        return new Queue(ACTIVIDAD_LIBRO_QUEUE);
    }

    @Bean
    public Binding actividadBinding(Queue actividadLibroQueue, TopicExchange catalogoExchange) {
        return BindingBuilder.bind(actividadLibroQueue).to(catalogoExchange).with("libro.*");
    }
}
```

Con esta `Binding`, cualquier mensaje publicado en `CATALOGO_EXCHANGE` con una *routing key* de dos palabras que encaje en `"libro.*"` (`"libro.creado"`, `"libro.actualizado"`...) termina en `ACTIVIDAD_LIBRO_QUEUE` — es el exchange, no el publicador, quien decide el destino final, exactamente como el clasificador de la oficina de correos de antes.

Lo primero que sí toca al código de negocio es el propio mensaje: un `record` sencillo con lo mínimo que el otro lado va a necesitar saber — qué ha pasado, y sobre qué libro:

```java
public record LibroEvent(String tipo, Long libroId) {}
```

Publicar es tan simple como llamar a `RabbitTemplate`, la clase que Spring te da para hablar con el exchange: le dices en qué exchange quieres publicar, con qué *routing key* y qué mensaje mandar (este `LibroEvent`). Esta es la pieza que sustituye a la llamada directa de antes, dentro de `LibroService.create()`:

```java
@Component
@RequiredArgsConstructor
public class LibroEventPublisher {

    private final RabbitTemplate rabbitTemplate;
    private final JsonMapper jsonMapper;

    public void publicar(String tipo, Long libroId) {
        try {
            String payload = jsonMapper.writeValueAsString(new LibroEvent(tipo, libroId));
            rabbitTemplate.convertAndSend(RabbitMQConfig.CATALOGO_EXCHANGE, "libro." + tipo.toLowerCase(), payload);
        } catch (JacksonException e) {
            throw new IllegalStateException("No se ha podido serializar el evento", e);
        }
    }
}
```

`JsonMapper` convierte el `LibroEvent` en JSON antes de enviarlo. De este modo no dependemos de que el `record` implemente `Serializable` ni de configurar todavía un conversor específico para RabbitMQ. En la actividad aplicarás este mismo mecanismo al evento real de GameVault.

`LibroService.create()` llama ahora a `publicar(...)` en vez de invocar directamente a `actividadService.registrar(...)`. Una vez entregado el mensaje a RabbitMQ, continúa y responde al cliente:

```java
@Service
@RequiredArgsConstructor
public class LibroService {

    private final LibroRepository libroRepository;
    private final LibroEventPublisher libroEventPublisher;

    public LibroResponseDTO create(LibroCreateDTO dto) {
        Libro saved = libroRepository.save(mapToEntity(dto));
        libroEventPublisher.publicar("CREADO", saved.getId());
        return mapToDTO(saved);
    }
}
```

El registro real ocurre en el otro extremo. El consumidor recibe la cadena JSON, la reconstruye como un `LibroEvent` y llama al servicio correspondiente:

```java
@Service
@RequiredArgsConstructor
public class ActividadLibroEventConsumer {

    private final ActividadService actividadService;
    private final JsonMapper jsonMapper;


    @RabbitListener(queues = RabbitMQConfig.ACTIVIDAD_LIBRO_QUEUE)
    public void recibir(String payload) {
        LibroEvent event = jsonMapper.readValue(payload, LibroEvent.class);
        actividadService.registrar(event.tipo(), "Libro", event.libroId().toString());
    }
}
```

![El hilo HTTP publica en un exchange de RabbitMQ. El binding dirige el mensaje a una cola y otro hilo registra la actividad en PostgreSQL.](img/hilos-en-una-app-real/05-peticion-mensaje-dos-hilos.png)

*Figura 5. Publicación de un mensaje desde el hilo HTTP y registro de actividad desde el hilo del listener de RabbitMQ. Elaboración propia.*

`LibroService.create()` publica el mensaje desde el hilo de la petición. El listener registra la actividad en otro hilo, así que el cliente puede recibir el `201` antes de que ese registro se haya guardado. La publicación también necesita comunicarse con RabbitMQ y puede fallar. La cola permite que un mensaje enrutado espere a su consumidor.


---

## ✅ Ideas clave

??? tip "Abrir resumen"

    - Un **proceso** tiene su propia memoria; un **hilo** es una línea de ejecución dentro de un proceso, compartiendo su memoria con los demás hilos de ese proceso.
    - **Concurrencia** (tareas que avanzan durante un mismo periodo) y **paralelismo** (ejecución simultánea) — el planificador del SO decide, no tu programa.
    - `new Thread(runnable).start()` arranca un hilo real; llamar a `run()` directamente NO crea ningún hilo nuevo.
    - La **condición de carrera** ocurre cuando varios hilos modifican el mismo dato sin coordinación; `synchronized` la resuelve creando una sección crítica protegida por un **lock** — pero en exceso puede provocar **deadlock**.
    - Ciclo de vida: `NEW` → `RUNNABLE` → `BLOCKED` / `WAITING` / `TIMED_WAITING` → `TERMINATED`.
    - `.interrupt()` puede hacer que `sleep()` termine antes lanzando `InterruptedException`; volver a llamar a `interrupt()` en el `catch` es el patrón estándar para no perder ese aviso.
    - **RabbitMQ**: un broker de mensajería con colas y exchanges; `@RabbitListener` procesa mensajes en un hilo aparte, distinto del hilo que publicó. Publicador y consumidor no se conocen entre sí — es el **binding** (exchange + patrón de *routing key* → cola) quien conecta a uno con el otro.
    - Publicar un mensaje y dejar que otro hilo lo procese evita que el trabajo no esencial (como registrar actividad) retrase la respuesta al cliente — y un broker, a diferencia de un `new Thread()` suelto, conserva el mensaje aunque en ese momento no haya nadie escuchando.
    - Tu aplicación ya es multihilo: el pool de Tomcat (una petición, un hilo) ya lo tienes, sin haberlo pedido ni escrito `new Thread()` nunca. El listener de RabbitMQ sigue el mismo patrón, pero es la pieza que vas a construir tú mismo en la próxima actividad.
