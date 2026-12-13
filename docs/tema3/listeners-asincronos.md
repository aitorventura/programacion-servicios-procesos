<a id="listeners-asincronos"></a>

# 3. Listeners asíncronos: el warm-up de caché (2/2)

![Listeners asíncronos: el warm-up de caché (2/2)](diapositivas/listeners-asincronos.pdf){ type=application/pdf style="width:100%;min-height:80vh" }

!!! info "Descarga de diapositivas"
    [Descarga las diapositivas](diapositivas/listeners-asincronos.pptx){target="_blank" rel="noopener"}

---

En el apartado anterior has construido la caché y el evento que se publica cuando se invalida. Hoy añades la pieza que completa el warm-up: el listener que reacciona al aviso y vuelve a calcular el listado en otro hilo, después de que la escritura se confirme.

Seguimos con los **libros más baratos** de Librería. En la actividad aplicarás el mismo mecanismo al listado de novedades de GameVault.

## 🤔 Qué pasaría si el listener no fuera asíncrono

Para recalentar la caché hay que volver a llamar a `getLibrosBaratos()`. Si esa operación tarda dos segundos, alguien tiene que asumir ese trabajo. Sin `@Async`, el listener se ejecuta por defecto en el mismo hilo que publica el evento: el de la petición HTTP. El cliente que solo quería crear un libro también espera al recálculo.

![Comparación temporal de un listener síncrono y uno asíncrono](img/listeners-asincronos/01-mismo-trabajo-distinto-hilo.png)

*Figura 1. El mismo recálculo ejecutado en el hilo HTTP o mediante un executor. Elaboración propia.*

La figura mantiene `AFTER_COMMIT` en ambos casos para comparar únicamente el efecto de `@Async`. Con la ejecución asíncrona, la petición puede continuar sin esperar a que termine el warm-up. El cálculo sigue costando tiempo y consumiendo recursos, pero deja de formar parte de la espera de esa petición.

Los dos segundos son un **retraso artificial para la demostración**, no una duración propia de Redis ni de los eventos. La actividad lo retira al terminar las mediciones.

## ⚡ `@Async`: qué hace exactamente

`@Async` indica a Spring que envíe la ejecución del método a un **executor**, en lugar de ejecutarlo directamente en el hilo que hace la llamada. En el entorno de esta práctica, ese executor utiliza hilos de trabajo. En el siguiente apartado configurarás uno propio y controlarás su tamaño y sus nombres.

| | Sin `@Async` | Con `@Async` activo |
|---|---|---|
| ¿En qué hilo se ejecuta el método? | En el hilo que lo llama | En un hilo del executor |
| ¿Espera quien llama a que termine? | Sí | No, tras enviar la tarea al executor |
| ¿Cuándo empieza el trabajo? | Al realizar la llamada | Cuando el executor puede ejecutarlo |

No debes interpretar «asíncrono» como «empieza al instante»: la tarea puede tener que esperar. Aquí nos centramos en separar la petición del recálculo; los límites y la cola del executor se estudian en la próxima sesión.

Ya tienes el contraste de la Actividad 3.2: el listener temporal, sin `@Async`, corría en el hilo que publicaba el evento. Hoy compararás de nuevo los nombres de hilo en el log.

!!! warning "Activar el soporte de asincronía"
    Hace falta `@EnableAsync` en una clase de configuración que Spring cargue. También puede colocarse en la clase principal, como indica la actividad. Sin este soporte, escribir `@Async` no basta para cambiar de hilo.

!!! danger "La llamada interna que elude a Spring"
    En la configuración habitual, Spring aplica `@Async` mediante un **proxy**, un intermediario que envuelve el bean. Una llamada interna como `this.metodoAsync()` no pasa por él: se ejecuta como una llamada normal, en el mismo hilo. En este warm-up, Spring invoca el listener como un bean aparte.

## ⏱️ Esperar al commit antes de consultar

Separar el trabajo en otro hilo introduce una cuestión de orden. `LibroService.create()` publica el evento **dentro de la transacción**, antes de que termine el commit. Si un listener con `@EventListener` y `@Async` consulta desde otro hilo demasiado pronto, puede leer un catálogo que todavía no incluye la escritura pendiente.

![Lectura prematura frente a ejecución después del commit](img/listeners-asincronos/02-evento-despues-commit.png)

*Figura 2. Riesgo de leer antes de confirmar la escritura y coordinación mediante AFTER_COMMIT. Elaboración propia.*

`@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` permite registrar la reacción al publicar el evento y activarla **solo cuando la transacción confirma con éxito**. Al combinarlo con `@Async`, Spring envía entonces el trabajo al executor.

Las dos anotaciones resuelven problemas distintos:

| Anotación | Función en este ejemplo |
|---|---|
| `@TransactionalEventListener(phase = AFTER_COMMIT)` | Esperar a que la escritura se confirme |
| `@Async` | Ejecutar el trabajo mediante el executor, fuera del hilo HTTP |

Si la transacción se revierte, este listener no realiza el warm-up. Tampoco se ejecuta, por defecto, si se publica el evento sin una transacción activa. Por eso las publicaciones de `create()`, `update()` y `delete()` siguen estando en métodos transaccionales.

!!! note "El problema concreto de la lectura prematura"
    La comparación es con **`@EventListener` combinado con `@Async`**. Un listener síncrono puede participar en la transacción del publicador; no equivale a una consulta independiente desde otro hilo. En el experimento de la actividad se mantiene `@Async` al cambiar la anotación del listener.

## 🧩 El listener que completa el warm-up

La implementación reúne lo anterior: activar la asincronía, esperar al commit y llamar al servicio que ya sabe obtener y cachear el listado.

![Anotaciones y llamada al servicio del listener asíncrono](img/listeners-asincronos/03-piezas-listener-asincrono.png)

*Figura 3. Función de cada pieza del listener asíncrono. Elaboración propia.*

### 1. Activar la asincronía

Una clase de configuración permite activar este soporte sin mezclarlo con la lógica del catálogo:

```java
@Configuration
@EnableAsync
public class AsyncConfig {}
```

Esta clase debe estar dentro de los paquetes que Spring escanea. Es una alternativa a añadir `@EnableAsync` en la clase principal: basta con una de las dos ubicaciones.

### 2. Reaccionar y llamar al servicio

El listener es otro bean y recibe `LibroService` por inyección, igual que las demás dependencias del proyecto:

```java
@Service
@RequiredArgsConstructor
public class LibrosBaratosWarmupListener {

    private final LibroService libroService;

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    @Async
    public void onLibrosBaratosInvalidado(LibrosBaratosInvalidadoEvent event) {
        libroService.getLibrosBaratos();
    }
}
```

No hace falta programar una segunda consulta ni guardar manualmente el resultado en Redis. La llamada al **servicio inyectado** pasa por el proxy de Spring y activa `@Cacheable`: si falta la entrada, ejecuta el método y guarda su resultado; si otra tarea ya la ha rellenado, reutiliza lo guardado.

La transacción original ya ha terminado y no se traslada al hilo del listener. El método de lectura del servicio conserva su propio `@Transactional(readOnly = true)` para realizar la consulta cuando sea necesaria.

!!! note "Qué ocurre si falla el recálculo"
    Un fallo dentro de este método asíncrono, que devuelve `void`, no se transmite como respuesta de error a la petición original ni deshace su escritura ya confirmada. Por defecto, Spring registra las excepciones no capturadas de estos métodos. Durante la demostración, revisa el log además del código HTTP: recibir un `201` no demuestra que la caché se haya recalentado.

## 🔄 Estados del hilo durante una tarea

El retraso artificial permite conectar este caso con los estados estudiados al principio del tema. Conviene distinguir **la tarea de warm-up** del **hilo que la ejecuta**.

| Momento | Estado o comportamiento esperado |
|---|---|
| El hilo ejecuta el código del recálculo | `RUNNABLE` mientras ejecuta instrucciones |
| El hilo está dentro de `Thread.sleep(...)` | `TIMED_WAITING` |
| Termina el retraso y continúa el cálculo | Vuelve a `RUNNABLE` |
| Finaliza el método del listener | La tarea termina; el hilo puede atender otra tarea o esperar |

**Terminar el listener no implica `TERMINATED`.** Un hilo reutilizable del pool normalmente sigue vivo. Mientras espera más trabajo puede estar en `WAITING` o `TIMED_WAITING`, según el executor. Solo estará en `TERMINATED` cuando termine el propio hilo.

El ejemplo no incluye una sección `synchronized` que provoque deliberadamente `BLOCKED`. Ese estado corresponde a esperar para adquirir un monitor ocupado; no es una etiqueta general para cualquier espera de base de datos o de red. Las bibliotecas utilizadas pueden introducir sus propias esperas y sincronización.

Para observar `TIMED_WAITING`, hay que consultar el estado del hilo desde otro hilo o usar el depurador mientras dura el `sleep`. Cuando el hilo que dormía vuelve a ejecutar una traza, ya no está durmiendo.

## ⚠️ Compartir datos y coordinar recálculos

Antes de dar el warm-up por terminado, conviene considerar qué ocurre cuando coinciden varias peticiones. El ejemplo separa el recálculo de la respuesta HTTP, pero no resuelve automáticamente toda la concurrencia de la caché.

- **Dos escrituras pueden generar dos tareas.** Si ambas encuentran la caché vacía, pueden recalcular a la vez. Además del trabajo duplicado, una tarea que consultó un estado anterior puede terminar la última y sobrescribir un resultado más reciente. `AFTER_COMMIT` evita adelantarse a la transacción que publicó cada evento, pero no ordena todos los recálculos entre sí.
- **El evento debe transportar datos seguros de compartir.** `LibrosBaratosInvalidadoEvent` contiene un `Instant`, que es inmutable. Un `record` con una lista mutable no sería inmutable por completo. Evita pasar entidades JPA al otro hilo: además de su mutabilidad, pueden depender de una sesión y de relaciones que todavía no se han cargado.
- **El contexto del hilo HTTP no viaja automáticamente.** Con la configuración habitual, el listener no recibe por sí solo el usuario autenticado almacenado en el `SecurityContext`. Si necesita un dato de la petición, inclúyelo explícitamente en el evento. Existen mecanismos de propagación, pero no son necesarios para este warm-up.

Estas limitaciones se suman a la invalidación previa estudiada en la sesión anterior: una consulta concurrente también podría rellenar la caché antes del commit. Aquí interesa reconocer el riesgo y razonar cómo coordinar los recálculos, sin añadir todavía una solución compleja.

!!! warning "Trabajo en memoria, sin garantía de reentrega"
    El listener y el executor viven en la aplicación. Si esta se detiene, el trabajo pendiente puede perderse. Los eventos internos con `@Async` no ofrecen por sí solos la persistencia o la reentrega de un sistema de mensajería. Para una caché reconstruible, una consulta posterior puede recuperar el resultado que falte.

## 📈 El resultado que vas a medir

Con el evento y el listener montados, el recálculo puede empezar en segundo plano después de cada escritura confirmada. La prueba debe comprobar tanto el **cambio de hilo** como el **efecto sobre la siguiente consulta**.

![Comprobación del hilo y medición de la consulta tras el warm-up](img/listeners-asincronos/04-demostrar-mejora-warmup.png)

*Figura 4. Secuencia de comprobación y medición del warm-up. Elaboración propia.*

| Comprobación | Qué permite demostrar |
|---|---|
| Comparar el hilo de publicación con el del listener | Que el warm-up utiliza otro hilo |
| Esperar a la traza de finalización, sin errores | Que la llamada de recálculo ha terminado |
| Medir la consulta al listado y compararla con la sesión anterior | Que reutilizar la caché evita repetir el cálculo costoso |

Los nombres concretos de los hilos dependen de la configuración. Lo relevante es distinguir el hilo HTTP del que ejecuta el listener, no exigir un prefijo concreto. En la siguiente sesión darás un nombre reconocible a los hilos del warm-up.

**Si el warm-up termina antes de la siguiente petición**, esta puede encontrar ya el resultado en caché y evitar el recálculo. Si llega mientras la tarea sigue trabajando, puede encontrar la caché vacía y repetir el cálculo. La Actividad 3.3 espera unos segundos antes de medir; comprueba también la traza de fin, porque una pausa fija no garantiza por sí sola que la tarea haya terminado en cualquier equipo.

Tras demostrar el comportamiento, la actividad retira el retraso artificial y las trazas temporales. La funcionalidad de caché, publicación del evento y listener permanece.

## ✅ Ideas clave

??? tip "Abrir resumen"

    - `@EnableAsync` activa el soporte y `@Async` envía el trabajo al executor. La llamada debe pasar por Spring para que se aplique.
    - `AFTER_COMMIT` espera a que la escritura se confirme. Combinado con `@Async`, permite consultar desde otro hilo después del commit.
    - Terminar una tarea no significa terminar el hilo: el executor puede reutilizarlo.
    - Un evento inmutable facilita compartir datos, pero no coordina recálculos simultáneos ni propaga el contexto del hilo original.
    - El warm-up adelanta el trabajo. Solo una consulta que encuentre la entrada preparada evita repetirlo.

## 📚 Para ampliar

La documentación oficial de Spring explica la [ejecución asíncrona y el tratamiento de excepciones](https://docs.spring.io/spring-framework/reference/integration/scheduling.html) y el comportamiento de [`@TransactionalEventListener`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/event/TransactionalEventListener.html).
