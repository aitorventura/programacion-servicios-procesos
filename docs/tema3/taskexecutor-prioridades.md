<a id="taskexecutor-prioridades"></a>

# 4. `TaskExecutor` propio y prioridades

![TaskExecutor propio y prioridades](diapositivas/taskexecutor-prioridades.pdf){ type=application/pdf style="width:100%;min-height:80vh" }

!!! info "Descarga de diapositivas"
    [Descarga las diapositivas](diapositivas/taskexecutor-prioridades.pptx){target="_blank" rel="noopener"}

---

El warm-up ya funciona: el evento se publica, la transacción confirma y el listener `@Async` recalienta la caché en segundo plano. Ahora vas a decidir **dónde se ejecuta ese trabajo y cuánto puede acumularse**.

Hasta aquí has utilizado `@Async` sin seleccionar un executor por nombre. El executor que Spring elige depende de la configuración de la aplicación. Hoy definirás uno explícitamente para el warm-up, con tamaños acotados y nombres de hilo reconocibles.

---

## 🏊 Por qué un pool

Ya viste la idea en la escala de abstracción del primer apartado: crear un hilo nuevo por cada tarea implica repetir su creación y permite que un pico de carga dispare el número de hilos. Cada hilo de plataforma consume recursos; reutilizarlos y limitar su cantidad ayuda a controlar ese coste.

Un **pool de hilos** resuelve esto con un grupo de hilos reutilizables que toman tareas de una cola, en vez de crear un hilo nuevo por tarea. Tres parámetros lo definen:

![Orden de admisión de tareas con dos hilos base, cuatro como máximo y veinte posiciones en cola](img/taskexecutor-prioridades/01-admision-tareas-pool.png)

*Figura 1. Orden de admisión de tareas con dos hilos base, cuatro como máximo y veinte posiciones en cola. Elaboración propia.*

- **`corePoolSize`**: tamaño base del pool; los hilos se crean a medida que llegan tareas hasta alcanzar ese número y, una vez creados, normalmente permanecen disponibles para reutilizarse.
- **`maxPoolSize`**: el límite máximo de hilos que el pool puede llegar a crear si la carga aumenta.
- **`queueCapacity`**: cuántas tareas pueden esperar en cola antes de que el pool decida crear más hilos (hasta `maxPoolSize`) o, si ya está en el máximo, rechazar la tarea.

El orden de la figura es importante: primero se crean los hilos hasta el tamaño base, después se utiliza la cola y **solo si no cabe la tarea en ella** se intenta crecer por encima de `corePoolSize`.

!!! example "Un pico de tareas que no terminan todavía"
    Con `corePoolSize = 2`, `maxPoolSize = 4` y `queueCapacity = 20`, las dos primeras tareas ocupan los hilos base y las veinte siguientes pueden esperar en cola. Si todos siguen ocupados, las dos tareas posteriores provocan la creación de los hilos adicionales. La siguiente encuentra la capacidad agotada y activa la política de rechazo. Es un ejemplo de saturación, no una secuencia garantizada en una aplicación donde las tareas van terminando.

Los hilos libres toman tareas de la cola. Una vez terminado un pico, los hilos que superan el tamaño base pueden retirarse tras un tiempo de inactividad. `maxPoolSize` es un límite, no el número de hilos que se mantiene siempre.

### 1. Qué ocurre cuando la capacidad se agota

Si la cola se llena y ya se ha alcanzado `maxPoolSize`, la tarea nueva no tiene dónde ir — qué pasa entonces lo decide la **política de rechazo** (`RejectedExecutionHandler`) del pool:

| Política | Qué hace con la tarea que no cabe |
|---|---|
| `AbortPolicy` (por defecto) | Rechaza con una excepción. `ThreadPoolTaskExecutor` la comunica como `TaskRejectedException`, derivada de `RejectedExecutionException` |
| `CallerRunsPolicy` | Si el executor sigue activo, ejecuta la tarea en el hilo que intentó enviarla. Frena al emisor; si el executor ya está apagado, la descarta |
| `DiscardPolicy` | La descarta en silencio, sin avisar a nadie |
| `DiscardOldestPolicy` | Descarta la tarea que está en cabeza de la cola e intenta admitir la nueva. Con el executor apagado, descarta la nueva |

Ninguna de las cuatro es "la correcta" en abstracto — depende de si perder una tarea es aceptable (un warm-up de caché, por ejemplo, puede permitírselo) o si hace falta enterarse siempre de un rechazo (una operación que el usuario espera confirmar).

!!! warning "CallerRunsPolicy puede devolver el trabajo al hilo HTTP"
    Si el hilo HTTP está enviando el warm-up después del commit y el pool está saturado, esta política puede hacer que ese mismo hilo ejecute el recálculo. La petición vuelve a esperar. Además, `maxPoolSize` limita los trabajadores del pool, no las tareas que otros hilos ejecuten mediante esta política.

### 2. Qué permite comprobar la actividad

La actividad utiliza otros límites: **2 hilos base, 3 como máximo y 15 tareas en cola**. Con cuatro eventos y espacio suficiente en la cola, no hace falta crear el tercer hilo. Al pasar temporalmente a un único hilo, las tareas pendientes esperan y ese trabajador las va atendiendo.

Los nombres del log permiten reconocer qué hilos han intervenido, pero no demuestran por sí solos que dos tareas hayan coincidido en el tiempo. Si la caché ya está preparada o la consulta es rápida, el trabajo puede terminar antes de que llegue la siguiente tarea. Tampoco cuatro peticiones bastan para demostrar el crecimiento al máximo ni la saturación de una cola de quince posiciones.

---

## 🎚️ La prioridad de un hilo: qué controla de verdad

Recuerda al **planificador del sistema operativo**: decide qué hilos reciben tiempo de CPU. La prioridad de un hilo de plataforma puede influir en esa decisión, pero su efecto depende de la JVM y del sistema operativo. No reserva CPU ni garantiza el orden de ejecución.

En Java, la escala va de 1 (`Thread.MIN_PRIORITY`) a 10 (`Thread.MAX_PRIORITY`), con 5 como prioridad normal (`Thread.NORM_PRIORITY`).

![Diferencia entre los límites del pool y la prioridad de sus hilos](img/taskexecutor-prioridades/03-limites-pool-prioridad.png)

*Figura 2. Diferencia entre los límites del pool y la prioridad de sus hilos. Elaboración propia.*

Si hay núcleos libres, o el trabajo pasa buena parte del tiempo esperando a la base de datos o dentro de un `sleep`, cambiar la prioridad puede no producir ninguna diferencia observable. Incluso con competencia por la CPU, no debes utilizarla como garantía de que una tarea concreta tendrá preferencia.

!!! important "Prioridad del hilo y prioridad de las tareas"
    `setThreadPriority(...)` afecta a los hilos creados por el executor. No ordena sus tareas por importancia ni convierte su cola en una cola prioritaria. `MIN_PRIORITY` tampoco garantiza que las peticiones HTTP se ejecuten antes que el warm-up.

Por eso, para controlar la carga, interesa fijar límites y decidir qué tareas comparten executor. En este ejemplo, `maxPoolSize` limita los trabajadores de ese pool y `queueCapacity` limita cuántas tareas esperan en su cola. No limitan todos los hilos de la aplicación ni garantizan por sí solos un tiempo máximo de respuesta.

---

## 🛠️ Un `TaskExecutor` propio para el warm-up

Un executor explícito permite elegir sus límites y reconocer su trabajo en el log. El nombre del bean lo conecta con `@Async`; el prefijo identifica los hilos que crea.

![Selección del executor de warm-up y separación respecto al pool HTTP de Tomcat](img/taskexecutor-prioridades/02-executor-propio-warmup.png)

*Figura 3. Selección del executor de warm-up y separación respecto al pool HTTP de Tomcat. Elaboración propia.*

| | Executor elegido por defecto | `TaskExecutor` seleccionado por nombre |
|---|---|---|
| ¿Quién lo usa? | Las tareas que resuelva la configuración de la aplicación | Las tareas dirigidas a ese bean; también podría seleccionarse por defecto según la configuración |
| Nombre del hilo | Depende de la configuración; por ejemplo, `task-1` | Prefijo elegido, como `warmup-1` |
| Tamaño y cola | Los configurados para ese executor | Los que defines en el bean |

!!! note "Un nombre propio no garantiza uso exclusivo"
    Si solo existe un `TaskExecutor`, Spring puede seleccionarlo también para otros métodos `@Async` sin nombre. Para separar cargas de forma consciente, indica qué executor debe utilizar cada una; crear el bean `warmupExecutor` no basta para aislar automáticamente todas las demás tareas.

La mejora que vas a construir: definir un pool propio, pequeño y con nombre reconocible, específico para el warm-up.

### 1. Configurar y documentar el bean

```java
@Configuration
public class WarmupExecutorConfig {

    @Bean(name = "warmupExecutor")
    public TaskExecutor warmupExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(2);
        executor.setMaxPoolSize(4);
        executor.setQueueCapacity(20);
        executor.setThreadNamePrefix("warmup-");
        executor.setThreadPriority(Thread.MIN_PRIORITY);
        executor.initialize();
        return executor;
    }
}
```

Los valores son un punto de partida didáctico, no una configuración óptima para cualquier aplicación. Cada decisión debe tener un motivo:

| Parámetro | Qué es | Valor elegido | Por qué |
|---|---|---|---|
| `corePoolSize` | Tamaño base del pool | 2 | Permite atender hasta dos tareas simultáneas antes de que las siguientes tengan que esperar en cola |
| `maxPoolSize` | Límite máximo de hilos que el pool puede llegar a crear | 4 | Un límite bajo a propósito: si hay un pico de escrituras, el pool no debe crecer sin control |
| `queueCapacity` | Tareas que pueden esperar en cola antes de crear más hilos | 20 | Margen para picos breves de escrituras seguidas, sin llegar a disparar `maxPoolSize` por cada una |
| `threadNamePrefix` | Prefijo de los hilos | `"warmup-"` | Permite distinguirlos de los hilos HTTP y seguir su trabajo en el log |
| `threadPriority` | Pista de prioridad para los hilos de este pool (ver arriba) | `MIN_PRIORITY` | Ilustra una prioridad baja; no garantiza que el warm-up ceda CPU |

Esta tabla es, en sí misma, la forma de **documentar** una configuración: dejar por escrito el porqué de cada valor, no solo el valor — normalmente como comentario junto al propio `@Bean`, para que quien lea el código después (tú mismo, dentro de unos meses) no tenga que adivinarlo.

### 2. Dirigir `@Async` a este pool concreto

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
@Async("warmupExecutor")
public void onLibrosBaratosInvalidado(LibrosBaratosInvalidadoEvent event) {
    libroService.getLibrosBaratos();
}
```

`@Async("warmupExecutor")` dirige explícitamente este trabajo a su pool. Si cada carga se dirige al executor previsto, se evita que compitan por los mismos trabajadores. Esto no coordina los resultados de varios warm-ups ni elimina las carreras de caché estudiadas en la sesión anterior. Las peticiones HTTP normales siguen teniendo el pool de Tomcat, aunque todos esos hilos sí pueden competir indirectamente por CPU, conexiones de base de datos u otros recursos.

!!! tip "Pools distintos cuando tenga sentido"
    Si dos tareas `@Async` tienen cargas o necesidades de aislamiento muy diferentes, puede tener sentido darles pools separados. Si tienen un comportamiento parecido, también pueden compartir un pool dimensionado de forma consciente.

---

## ✅ Ideas clave

??? tip "Abrir resumen"

    - El pool crea hilos hasta `corePoolSize`, utiliza la cola y solo intenta crecer hasta `maxPoolSize` cuando no puede encolar la tarea.
    - Al agotarse la capacidad, la política de rechazo decide qué ocurre. `CallerRunsPolicy` puede devolver el trabajo al hilo HTTP.
    - `@Async("warmupExecutor")` selecciona el bean y `threadNamePrefix` permite reconocer sus hilos. Los pools siguen compartiendo recursos del equipo.
    - La prioridad del hilo depende del entorno y no ordena la cola por importancia. Para controlar la carga, configura tamaños y cola, y documenta sus motivos.

## 📚 Para ampliar

La documentación de Java describe la [admisión de tareas y las políticas de rechazo de ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html). Spring documenta su adaptación en [ThreadPoolTaskExecutor](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.html).
