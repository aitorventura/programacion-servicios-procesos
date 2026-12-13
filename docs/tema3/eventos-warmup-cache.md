<a id="eventos-warmup-cache"></a>

# 🧩 2. Eventos internos de Spring: el warm-up de caché (1/2)

![Eventos internos de Spring: el warm-up de caché (1/2)](diapositivas/eventos-warmup-cache.pdf){ type=application/pdf style="width:100%;min-height:80vh" }

!!! info "Descarga de diapositivas"
    [Descarga las diapositivas](diapositivas/eventos-warmup-cache.pptx){target="_blank" rel="noopener"}

---

Sabes que tu aplicación ya es multihilo (pool de Tomcat, listeners de RabbitMQ). Ahora vas a construir tú mismo una pieza nueva que se apoya en eso: el warm-up de una caché, repartido en dos apartados — hoy montas la caché y el evento que avisa cuando deja de ser válida; en el próximo apartado, el listener que reacciona a ese aviso.

---

## 💾 Qué es una caché

Una **caché** guarda el resultado de una operación cara para reutilizarlo sin repetir el trabajo. Imagina que tu catálogo ofrece un listado con los **libros más baratos**: con muchos datos, ordenación y filtros, calcularlo puede llevar un tiempo apreciable.

![Ciclo de consulta, reutilización e invalidación de una caché](img/eventos-warmup-cache/01-ciclo-cache.png)

*Figura 1. Ciclo de consulta, reutilización e invalidación de una caché. Elaboración propia.*

La primera consulta calcula y guarda el listado. Mientras siga siendo válido, las siguientes reutilizan ese resultado. Al crear, editar o borrar un libro, el listado puede cambiar: **invalidar** consiste en eliminar la entrada guardada para que no se siga reutilizando.

Después de invalidar, la siguiente consulta vuelve a pagar el coste del cálculo. **Recalentar** (*warm-up*) consiste en calcular el resultado por adelantado para que futuras consultas lo encuentren preparado. Ese es el objetivo de la mejora que construiremos entre esta sesión y la siguiente.

---

## ⚙️ Cómo funcionan `@Cacheable` y `@CacheEvict` por debajo

Empieza por la mitad más sencilla: guardar y reutilizar. Por dentro, una caché funciona igual que un `Map` de toda la vida, clave-valor: cada resultado guardado tiene una **clave** que lo identifica, y para recuperarlo hace falta esa misma clave.

`@Cacheable("librosBaratos")` sobre un método le dice a Spring que, antes de ejecutarlo de verdad, siga estos dos pasos:

1. Calcula la clave que le corresponde a esta llamada, y comprueba si ya hay algo guardado bajo esa clave.
2. Si lo hay, lo devuelve directamente — **sin ejecutar ni una línea del método**. Si no lo hay, ejecuta el método como siempre, guarda lo que devuelva bajo esa clave, y a partir de ahora responde con eso.

Tú no escribes ese "compruebo primero, ejecuto si hace falta" en ningún sitio de tu código — es Spring quien lo añade automáticamente en cuanto detecta la anotación, sin que toques el cuerpo del método para nada. Para que lo haga de verdad hace falta un interruptor a nivel de toda la aplicación: `@EnableCaching`, en tu clase principal. Sin él, `@Cacheable`/`@CacheEvict` se quedan ahí escritas pero Spring las ignora por completo, en silencio, sin ningún error que te avise.

!!! tip "La caché y los tests de una sola capa"
    Si colocas `@EnableCaching` en la clase principal, algunos tests `@WebMvcTest` pueden cargar esa configuración sin disponer de un `CacheManager`. El contexto falla antes de ejecutar las aserciones. La actividad indica cómo aportar un `CacheManager` simulado a esos tests y desactivar la caché en el perfil de integración cuando no sea objeto de la prueba.

![Decisión de Spring entre devolver el resultado guardado o ejecutar el método](img/eventos-warmup-cache/02-spring-cacheable.png)

*Figura 2. Decisión de Spring entre devolver el resultado guardado o ejecutar el método. Elaboración propia.*

!!! tip "'librosBaratos' no es la clave — es el nombre de la caché"
    `"librosBaratos"` es el nombre de la caché completa —piensa en ella como el propio `Map`—, no una clave dentro de él. La clave de cada entrada se construye, por defecto, a partir de los argumentos con los que se llamó al método: dos llamadas con los mismos parámetros comparten la misma clave. Como `getLibrosBaratos()` no recibe ningún parámetro, Spring usa siempre la misma clave fija (la que representa "sin argumentos"), así que todas las llamadas a este método comparten una entrada, sea quien sea quien lo pida. Esto no limita la capacidad de Redis: es consecuencia de usar siempre la misma clave. Es justo lo que vas a ver dentro de Redis: la clave completa combina las dos partes, `nombreDeLaCaché::clave`.

!!! example "Contraste: un método con parámetro tiene varias claves"
    Imagina un método distinto, `getLibrosPorAutor(String autor)` (no lo vas a construir, es solo para ver el contraste). Aquí cada autor genera su propia clave, dentro de la misma caché `"librosPorAutor"`:

    | Llamada | Clave generada |
    |---|---|
    | `getLibrosPorAutor("Rothfuss")` | `Rothfuss` |
    | `getLibrosPorAutor("García Márquez")` | `García Márquez` |

    Las dos llamadas guardan resultados **distintos**, uno por cada autor — a diferencia de `getLibrosBaratos()`, que al no recibir parámetros reutiliza una misma entrada para todas sus llamadas.

!!! warning "La llamada debe pasar por Spring"
    En la configuración habitual, Spring aplica la caché mediante un **proxy**, un intermediario que envuelve el bean. Una llamada desde otro bean pasa por él; una llamada del servicio a su propio método (`this.getLibrosBaratos()`) no lo hace y no activa `@Cacheable`. Por eso el futuro listener llamará al servicio inyectado, en lugar de recalentar mediante una llamada interna del propio servicio.

Ahora la otra mitad, invalidar. `@CacheEvict` hace justo lo contrario a `@Cacheable`: en vez de comprobar si hay algo guardado, lo borra.

| | `@Cacheable` | `@CacheEvict` |
|---|---|---|
| Va sobre | Un método de **lectura** | Un método de **escritura** (`create`/`update`/`delete`) |
| Qué hace | Guarda el resultado la primera vez; lo reutiliza después | Borra el resultado guardado |
| Con `allEntries = true` | No aplica | Borra **todas** las entradas de esa caché de golpe |

Aquí interesa `allEntries = true` porque cualquier escritura sobre el catálogo (crear, modificar o borrar un libro) puede cambiar cuál es la lista de "más baratos" — no vale la pena intentar borrar solo la entrada afectada.

Falta decidir una última cosa antes de anotar nada: **dónde** se guarda físicamente ese resultado.

---

## 🔴 Qué es Redis

**Redis** es una base de datos en memoria, de tipo clave-valor, muy rápida, que se usa típicamente como **caché compartida**. La diferencia frente a una caché que viviera solo en la memoria de tu propia aplicación:

| | Caché en memoria de la app | Caché en Redis |
|---|---|---|
| ¿Sobrevive a un reinicio de la aplicación? | No — se pierde entera | Sí, si Redis sigue funcionando y conserva la entrada |
| ¿Se comparte entre varias instancias de la misma app? | No — cada instancia tiene la suya | Sí — todas leen del mismo Redis |
| ¿Dónde vive físicamente el dato? | En un mapa dentro de la JVM de tu app | En el contenedor Redis, aparte |

Con `spring-boot-starter-cache` y `spring-boot-starter-data-redis` presentes en el `pom.xml` (las vas a añadir en la actividad de hoy), Spring Boot autoconfigura Redis como el almacén real detrás de `@Cacheable`. Es decir: en cuanto anotes tu método con `@Cacheable("librosBaratos")`, ese resultado se va a guardar **físicamente en un contenedor Redis**, no en un mapa en memoria de tu propia aplicación Java.

Redis sigue siendo una **caché**, no la fuente de verdad: los libros se conservan en PostgreSQL. Reiniciar la aplicación no borra por sí mismo Redis, pero conservar sus datos ante un reinicio o recreación del propio Redis depende de su persistencia. Para esta práctica, perder la caché solo obliga a recalcularla.

!!! warning "Por defecto, Spring exige que lo que guardes en Redis sea `Serializable`"
    Para enviar un objeto por la red hasta Redis, Spring primero tiene que convertirlo a una secuencia de bytes — eso es serializar. Por defecto, `RedisCacheManager` usa la serialización estándar de Java, que exige que la clase implemente `Serializable`. Un `record` como el que devuelve `getLibrosBaratos()` no la implementa por defecto, así que intentar guardarlo en caché tal cual falla con un error de serialización. La solución más simple y fiable es que el propio DTO implemente `Serializable` — un `record` puede hacerlo sin cambiar sus componentes. También deben ser serializables los objetos que contiene: por ejemplo, un DTO anidado de editorial si forma parte de la respuesta. Esta exigencia corresponde al serializador JDK por defecto, no a Redis en sí.

---

## 🤔 Por qué esto todavía no basta: falta anunciar el cambio

Con `@Cacheable`/`@CacheEvict` montados, invalidar y recalentar ya tienen dónde apoyarse — pero hay un problema de secuencia que ninguna de las dos anotaciones resuelve por sí sola.

| | Invalidar (`@CacheEvict`) | Recalentar (volver a llamar al método) |
|---|---|---|
| ¿Dónde ocurre? | Al interceptar `create()`/`update()`/`delete()`, en el hilo de la petición | No ocurre todavía — sería justo ahí mismo, a continuación, si lo llamaras |
| ¿Cuánto cuesta? | Poco — borrar una entrada de Redis | Mucho — la misma consulta lenta de siempre |
| ¿Quién paga ese coste, si lo haces ahí mismo? | — | El cliente que solo quería crear un libro |

Ese último recuadro es el problema — exactamente el mismo que ya has visto con el registro de actividad, en el primer apartado de este tema: un trabajo caro y secundario, colgado del hilo de una petición que no debería tener que esperarlo.

!!! tip "Separar el aviso de la reacción"
    Separar "esto acaba de pasar" de "quién se encarga de reaccionar". Que `create()`/`update()`/`delete()` se limiten a **anunciar** que la caché se ha invalidado, sin saber ni que le importe quién, cómo o cuándo se encarga de recalentarla. Eso es exactamente lo que te da un **evento**.

---

## 📢 Qué es un evento (patrón observador/publicador-suscriptor)

Un **evento** es, conceptualmente, "algo ha pasado" — empaquetado como un objeto que describe ese suceso. El patrón que lo rodea tiene dos papeles: quien **publica** el evento (lo anuncia, sin saber quién lo va a escuchar) y quien **escucha** (reacciona cuando ocurre, sin que el publicador tenga que conocerlo).

!!! example "Una notificación con varios suscriptores"
    Piensa en publicar una foto en una red social: tú (el publicador) no sabes, ni te importa, cuántas apps o servicios reaccionarán a ese evento (notificar a tus seguidores, generar una miniatura, actualizar un contador) — cada uno se suscribe por su cuenta, y podrían añadirse reacciones nuevas sin que tú cambies nada de cómo publicas la foto.

Ese desacoplamiento es la ganancia central del patrón: el que publica no conoce a los que reaccionan, y se pueden añadir reacciones nuevas sin tocar al emisor. De hecho, ya has usado dos versiones de este mismo patrón sin ponerles ese nombre: los eventos de una interfaz gráfica (un clic de botón dispara un *listener*, sin que el botón sepa qué hace ese listener) y RabbitMQ, que ya conoces (Actividad 3.1) — un broker externo con productores y consumidores que no se conocen entre sí. Es el mismo patrón, a distintas escalas.

---

## ⚙️ Los eventos internos de Spring: `ApplicationEventPublisher`

Para el aviso de "la caché se ha invalidado" no hace falta nada tan pesado como un broker externo — el publicador y el listener viven en la misma aplicación, así que Spring ofrece una versión más ligera del mismo patrón: `ApplicationEventPublisher` implementa el patrón observador/publicador-suscriptor **dentro de la propia aplicación**, sin ningún broker externo de por medio.

!!! danger "No lo confundas con RabbitMQ"
    Es fácil mezclar ambos, así que distínguelos desde ya: **RabbitMQ** es mensajería entre procesos/módulos, a través de un broker externo (el `LibroEvent` que has visto en el apartado anterior). **`ApplicationEventPublisher`** son eventos **dentro de la misma JVM**, entre beans de la misma aplicación, sin ningún broker — mucho más ligero, pero solo sirve dentro del propio proceso.

![Eventos internos en una JVM frente a mensajería mediante un broker externo](img/eventos-warmup-cache/03-eventos-spring-rabbitmq.png)

*Figura 3. Eventos internos en una JVM frente a mensajería mediante un broker externo. Elaboración propia.*

!!! important "Un evento interno no crea otro hilo por sí solo"
    Por defecto, un listener `@EventListener` se ejecuta en el **mismo hilo que publica** el evento. El evento separa al emisor de quien reacciona, pero no convierte automáticamente la reacción en trabajo en segundo plano. En la siguiente sesión configuraremos `@Async` para dar ese paso.


---

## 🎯 El diseño del warm-up (pieza 1 de 2)

Con la caché, Redis y el mecanismo de eventos ya explicados, toca montarlos juntos. En este apartado construyes el evento y su publicación; en el próximo, el listener que reacciona. El plan completo, siguiendo con el mismo ejemplo de los libros más baratos:

![Construcción del warm-up: publicación del evento y posterior reacción tras el commit](img/eventos-warmup-cache/04-warmup-dos-etapas.png)

*Figura 4. Construcción del warm-up: publicación del evento y posterior reacción tras el commit. Elaboración propia.*

Cuando `LibroService` invalida la caché `"librosBaratos"` (en `create`/`update`/`delete`, cada uno anotado `@CacheEvict`), va a publicar además un evento interno `LibrosBaratosInvalidadoEvent`. Ahora mismo, sin listener todavía, publicar ese evento **no hace nada visible** — el sistema queda "emitiendo" a la espera de la pieza 2.

### 1. La clase de evento: un record inmutable

```java
public record LibrosBaratosInvalidadoEvent(Instant momento) {}
```

Un `record` encaja aquí porque transporta un dato sin necesidad de setters. En este evento, el componente es un `Instant`, que también es inmutable: el contenido no puede cambiar mientras otro hilo lo lee.

!!! note "Un record no hace inmutables todos sus componentes"
    Sus referencias son finales, pero si contiene una lista mutable, esa lista todavía puede modificarse. Este evento concreto sí es inmutable porque solo contiene un `Instant`.

### 2. La publicación

```java
@Service
@RequiredArgsConstructor
public class LibroService {
    private final LibroRepository libroRepository;
    private final ApplicationEventPublisher eventPublisher;

    @CacheEvict(value = "librosBaratos", allEntries = true, beforeInvocation = true)
    @Transactional
    public LibroResponseDTO create(LibroCreateDTO dto) {
        // ... construir el libro y asignar sus datos ...
        Libro saved = libroRepository.save(libro);
        eventPublisher.publishEvent(new LibrosBaratosInvalidadoEvent(Instant.now()));
        return mapToDTO(saved);
    }
}
```

`ApplicationEventPublisher` se inyecta exactamente igual que cualquier otra dependencia — con `@RequiredArgsConstructor`, como todo en este proyecto. `publishEvent(...)` es la llamada que dispara el evento hacia quien esté escuchando — que, de momento, es nadie.

La misma línea de publicación va también en `update()` y en `delete()`, junto a su propio `@CacheEvict`: un libro editado o borrado puede cambiar igual de bien cuáles son los "más baratos", así que las tres operaciones de escritura necesitan avisar por igual.

!!! warning "`beforeInvocation = true` no es un detalle menor"
    Por defecto, `@CacheEvict` elimina la entrada después de que el método termine correctamente. Aquí usamos `beforeInvocation = true` para hacerlo **antes de entrar en `create()`/`update()`/`delete()`**, garantizando así que, cuando esos métodos publiquen el evento de invalidación, la entrada anterior ya se haya eliminado. La contrapartida es que, si la escritura termina fallando, la caché ya habrá sido vaciada y tendrá que calcularse de nuevo más adelante. Es una decisión sencilla y adecuada para este ejemplo, no una solución general a todos los posibles problemas de concurrencia.

!!! important "Publicar no equivale a confirmar"
    El evento se publica **dentro del método transaccional**, antes del commit. En la siguiente sesión usaremos un listener con `AFTER_COMMIT` para reaccionar solo si la escritura se confirma, y `@Async` para recalentar fuera del hilo HTTP. Si la transacción se revierte, ese listener no realizará el warm-up.

!!! note "Alcance de esta invalidación"
    Borrar antes de la escritura no coordina las peticiones concurrentes: otra consulta podría rellenar la caché con los datos anteriores mientras la transacción sigue abierta. El ejemplo permite estudiar eventos y asincronía, pero no garantiza coherencia estricta ante escrituras y consultas simultáneas.

---

## 🗺️ Qué queda construido en esta sesión

La caché ya permite reutilizar resultados, y las escrituras publican un aviso interno. El recálculo automático llegará al incorporar el listener.

| Pieza | Cuándo se construye | Efecto observable |
|---|---|---|
| Caché con Redis (`@Cacheable`/`@CacheEvict`) | Esta sesión | Las consultas repetidas reutilizan el resultado hasta invalidarlo |
| Evento + publicación (`LibrosBaratosInvalidadoEvent`) | Esta sesión | Puede comprobarse con el listener temporal de la actividad |
| Listener que recalienta después del commit y en otro hilo | Siguiente sesión | Prepara la caché para consultas posteriores |

En la actividad se trabaja con el listado de novedades de GameVault; aquí hemos usado los libros más baratos de Librería. Cambian los nombres, pero se aplica el mismo mecanismo.

!!! tip "El warm-up necesita tiempo para terminar"
    Si una consulta llega antes de que termine el recálculo, todavía puede encontrar la caché vacía y tener que calcular el listado. El objetivo es adelantar el trabajo, no garantizar que toda consulta posterior a una escritura encuentre ya el resultado.

---

## ✅ Ideas clave

??? tip "Abrir resumen"

    - **Guardar, invalidar y recalentar** son operaciones distintas: reutilizar un resultado, eliminarlo y volver a calcularlo por adelantado.
    - `@EnableCaching` activa el mecanismo; `@Cacheable` consulta la caché antes de ejecutar el método y `@CacheEvict` elimina entradas. La llamada debe pasar por el proxy de Spring.
    - **Redis** almacena la caché fuera de la JVM. PostgreSQL sigue siendo la fuente de verdad y la caché puede reconstruirse si se pierde.
    - `ApplicationEventPublisher` comunica beans dentro de la aplicación. Por defecto, `@EventListener` trabaja en el hilo que publica; un evento no implica asincronía.
    - En esta sesión publicamos el aviso. En la siguiente, el listener esperará al commit y recalculará en otro hilo para preparar futuras consultas.

## Para ampliar

La documentación oficial de Spring describe la [caché mediante anotaciones](https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html), los [eventos de aplicación](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events) y los [eventos ligados a transacciones](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html).
