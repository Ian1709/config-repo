# Laboratorio Config Server y resiliencia

Esta guía implementa la configuración centralizada y documenta las integraciones de resiliencia pedidas en el laboratorio. Este repositorio es el repositorio Git de configuración; `config-server/` es el módulo ejecutable que permite probarlo. Los proyectos de negocio `categoria-service`, `producto-service`, `cliente-service` y `pedido-service` no forman parte de este checkout, por lo que las clases y cambios de POM indicados abajo se copian a sus respectivos proyectos. Los YAML de esos cuatro servicios sí viven aquí y son servidos por nombre de aplicación y perfil.

## 1. Config Server

El módulo `config-server` usa Maven, Java 17, `com.tecsup:config-server`, configuración YAML y Spring Cloud Config Server. El código completo es `config-server/pom.xml`, `config-server/src/main/java/com/tecsup/ConfigServerApplication.java` y `config-server/src/main/resources/application.yaml`. La clase principal habilita `@EnableConfigServer`; el servidor escucha en `8888` y clona el remoto indicado por `CONFIG_REPO_URI`, que por omisión es `https://github.com/Ian1709/config-repo`.

Para ejecutarlo, tener JDK 17 y Maven instalados, clonar este repositorio e ingresar en `config-server`: `mvn spring-boot:run`. También se puede importar desde el IDE: **File > New > Module from Existing Sources**, elegir la carpeta `config-server` (el laboratorio menciona `gateway-server` por error: esa carpeta no corresponde al servidor de configuración), seleccionar **Import from external model > Maven** y finalizar. Si no se detecta automáticamente, clic derecho en `config-server/pom.xml` > **Add as Maven Project**.

El laboratorio fija Spring Boot `3.5.15` y Java 17. Spring Cloud se administra con el BOM `2025.0.0`. Si el artefacto no estuviera publicado en el repositorio Maven utilizado, seleccionar un parche 3.5.x publicado y compatible con ese BOM; no cambiar Java ni omitir el BOM.

## 2. Repositorio de configuración y carga inicial

El repositorio GitHub se llama `config-repo`. Para crearlo desde GitHub: iniciar sesión, elegir **New repository**, ingresar `config-repo`, decidir si será público o privado y crearlo. Si se parte de este checkout, conectar el remoto `https://github.com/Ian1709/config-repo`, publicar la rama `main` y confirmar que el usuario del proceso Git tiene permiso de escritura. Para un remoto privado, Config Server necesita credenciales de solo lectura configuradas mediante variables/secretos; no guardar tokens ni contraseñas en YAML.

En la primera fase del laboratorio, antes de crear perfiles, el contenido inicial de `categoria-service.yml` es:

```yaml
server:
  port: 8082
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/bd_categoria_dev
    username: root
    password:
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
mensaje:
  texto: Configuración obtenida desde Config Server para Categoría Service
```

El `producto-service.yml` inicial es equivalente con puerto `8083`, URL `jdbc:mysql://localhost:3306/bd_producto_dev`, usuario `root`, contraseña vacía, `ddl-auto: update`, `show-sql: true` y `mensaje.texto: Configuración obtenida desde Config Server para Producto Service`. En esa primera fase, `/categoria-service/default` debe mostrar `server.port` `8082`, el datasource de categoría y el mensaje; `/producto-service/default` debe mostrar la configuración análoga.

Al pasar a perfiles, esos parámetros específicos de entorno se mueven a `*-dev.yml` y `*-prod.yml`. Por eso, en la estructura final de este repositorio `categoria-service.yml` y `producto-service.yml` contienen propiedades comunes, mientras puerto y datasource se declaran en los archivos por perfil. Así, `/default` muestra los valores comunes; `/dev` aporta puertos `8082`/`8083` y datasource local. Ejecutar las pruebas de la fase inicial antes de reemplazar archivos por la estructura final de perfiles.

En cada proyecto Java de negocio, añadir al `pom.xml` (manteniendo el parent, BOM y dependencias que ya tenga):

```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-config</artifactId>
</dependency>
```

Con Spring Boot 3.5 / Config Data, el archivo local de `categoria-service` debe contener:

```yaml
spring:
  application:
    name: categoria-service
  config:
    import: optional:configserver:http://localhost:8888
```

Para `producto-service`, cambiar el nombre a `producto-service`. Consultar `http://localhost:8888/categoria-service/default` y `http://localhost:8888/producto-service/default`. La respuesta es JSON con `name`, `profiles`, `version` y `propertySources`; el `version` depende del commit activo, así que no es constante. Durante la fase inicial, verificar `server.port: 8082` y `mensaje.texto` de categoría, y `server.port: 8083` en producto. Después del cambio a perfiles, verificar el mensaje en `/default` y los puertos y datasources en `/dev`. La URL/URI de Git que aparece en `propertySources` debe corresponder al remoto real Ian1709.

### Actividad 1 cliente y pedido

`cliente-service.yml`, `cliente-service-dev.yml`, `cliente-service-prod.yml`, `pedido-service.yml`, `pedido-service-dev.yml` y `pedido-service-prod.yml` implementan la configuración análoga. Nombres de base de datos: `bd_cliente_dev/prod` y `bd_pedido_dev/prod`. Para que coincidan con `C:\Users\iansh\lab12_Desarrollo_Aplicaciones_Web`, los puertos son categoría `8082`/`9092`, producto `8083`/`9093`, cliente `8084`/`9094` y pedido `8085`/`9095`. Los cuatro POM tienen Config Client; sus `application.yml` locales usan el nombre de aplicación, perfil `dev` e import `optional:configserver:http://localhost:8888`.

## 3. Perfiles dev, prod y default

Archivos incluidos:

| Servicio | Común/default | Desarrollo | Producción |
| --- | --- | --- | --- |
| categoría | `categoria-service.yml` | `categoria-service-dev.yml` | `categoria-service-prod.yml` |
| producto | `producto-service.yml` | `producto-service-dev.yml` | `producto-service-prod.yml` |
| cliente | `cliente-service.yml` | `cliente-service-dev.yml` | `cliente-service-prod.yml` |
| pedido | `pedido-service.yml` | `pedido-service-dev.yml` | `pedido-service-prod.yml` |

En los proyectos de categoría y producto, definir perfil activo localmente. Para categoría:

```yaml
spring:
  application:
    name: categoria-service
  profiles:
    active: dev
  config:
    import: optional:configserver:http://localhost:8888
```

Para producto, usar `producto-service`. Cliente y pedido siguen exactamente la misma estructura con su propio nombre. Al desplegar, activar `prod` por variable `SPRING_PROFILES_ACTIVE=prod`, evitando editar el archivo versionado.

Pruebas de laboratorio: iniciar Config Server y abrir `http://localhost:8888/producto-service/default`; confirmar `spring.application.name`, `spring.jpa.hibernate.ddl-auto`, `spring.jpa.show-sql` y `mensaje.texto`. También consultar `/categoria-service/default`. El endpoint `/.../default` solicita expresamente el perfil default, aunque la aplicación cliente active `dev`. Para verificar resolución de desarrollo consultar `http://localhost:8888/producto-service/dev` y categoría `/dev`; para producción, `/prod`. En el paso original “Eliminar los archivos dev y prod de cada ser” es inconsistente con la sección de perfiles: no borrar los archivos versionados. Si se refiere a archivos locales duplicados dentro de los microservicios, eliminarlos para que la fuente autoritativa sea Config Server. Iniciar la aplicación con perfil dev y comprobar puertos `8082` y `8083`.

## 4. Circuit Breaker Resilience4j

En el `pom.xml` de producto conservar Web, Data JPA, Validation, MySQL, Eureka, Lombok, pruebas y añadir Config, OpenFeign, Actuator y Resilience4j. Administrar Spring Cloud mediante el BOM. Dependencias nuevas:

```xml
<dependency><groupId>org.springframework.cloud</groupId><artifactId>spring-cloud-starter-openfeign</artifactId></dependency>
<dependency><groupId>org.springframework.cloud</groupId><artifactId>spring-cloud-starter-config</artifactId></dependency>
<dependency><groupId>io.github.resilience4j</groupId><artifactId>resilience4j-spring-boot3</artifactId></dependency>
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-actuator</artifactId></dependency>
```

Habilitar Feign con `@EnableFeignClients` en la aplicación de producto; mantener el `CategoriaClient` como cliente Feign de `categoria-service`, con método `CategoriaDTO obtenerCategoria(Long id)`. En producto, el DTO debe incluir `id`, `nombre` (y `estado` si el modelo del laboratorio lo requiere). Implementación completa de la capa tolerante a fallos:

```java
package com.tecsup.services;

import com.tecsup.client.CategoriaClient;
import com.tecsup.dto.CategoriaDTO;
import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.retry.annotation.Retry;
import io.github.resilience4j.bulkhead.annotation.Bulkhead;
import org.springframework.stereotype.Service;

@Service
public class CategoriaCircuitService {
    private final CategoriaClient categoriaClient;
    public CategoriaCircuitService(CategoriaClient categoriaClient) {
        this.categoriaClient = categoriaClient;
    }

    @Bulkhead(name = "categoriaBulkhead", fallbackMethod = "categoriaFallback")
    @Retry(name = "categoriaRetry", fallbackMethod = "categoriaFallback")
    @CircuitBreaker(name = "categoriaService", fallbackMethod = "categoriaFallback")
    public CategoriaDTO obtenerCategoria(Long id) {
        System.out.println("Llamando a categoria-service...");
        return categoriaClient.obtenerCategoria(id);
    }

    public CategoriaDTO categoriaFallback(Long id, Exception ex) {
        System.out.println("Fallback ejecutado: " + ex.getMessage());
        CategoriaDTO dto = new CategoriaDTO();
        dto.setId(id);
        dto.setNombre("Categoría temporal no disponible");
        return dto;
    }
}
```

Las anotaciones están apiladas para demostrar los tres patrones de la práctica. Para aislar y medir un patrón, desactivar temporalmente los otros dos o usar métodos separados: el orden de aspectos influye en cuántas veces se reintenta y cuál fallback se invoca. Todos los fallback deben tener los mismos parámetros del método original más una excepción compatible (`Exception` sirve como tipo general).

`ProductoService` debe consultar esta clase en cada operación que arma el objeto de respuesta, manteniendo la persistencia existente:

```java
@Service
public class ProductoService {
    private final ProductoRepository repo;
    private final CategoriaCircuitService categoriaCircuitService;
    public ProductoService(ProductoRepository repo, CategoriaCircuitService service) {
        this.repo = repo; this.categoriaCircuitService = service;
    }
    private Producto completar(Producto p) {
        if (p != null) p.setCategoria(categoriaCircuitService.obtenerCategoria(p.getCategoriaId()));
        return p;
    }
    public List<Producto> listar() { return repo.findAll().stream().map(this::completar).toList(); }
    public Producto guardar(Producto p) { return completar(repo.save(p)); }
    public Producto obtener(Long id) { return completar(repo.findById(id).orElse(null)); }
    public Producto actualizar(Long id, Producto entrada) {
        return repo.findById(id).map(p -> {
            p.setNombre(entrada.getNombre()); p.setPrecio(entrada.getPrecio());
            p.setStock(entrada.getStock()); p.setCategoriaId(entrada.getCategoriaId());
            return completar(repo.save(p));
        }).orElse(null);
    }
    public void eliminar(Long id) { repo.deleteById(id); }
}
```

Configurar producto en `producto-service.yml`: el Circuit Breaker `categoriaService` tiene ventana 5, mínimo 3 llamadas, umbral 50%, transición abierta tras 10 segundos e indicador de salud. La configuración `categoriaRetry` hace 3 intentos con 2 segundos entre ellos. `categoriaBulkhead` permite 2 llamadas concurrentes y espera hasta 1 segundo. En el proyecto Lab 12 producto, pedido y cliente incluyen `resilience4j-spring-boot3`, `spring-boot-starter-aop` y Config Client; el BOM `resilience4j-bom` controla la versión. Cliente incluye OpenFeign para la demostración cliente → pedido. Los `application.yml` locales requieren:

```yaml
spring:
  application:
    name: producto-service
  profiles:
    active: dev
  config:
    import: optional:configserver:http://localhost:8888
```

El registro Eureka y toda configuración Resilience4j quedan en el remoto común `producto-service.yml`, evitando duplicados locales. Ejecutar Config Server, Eureka (`8761`), categoría y producto. Consultar `http://localhost:8083/api/productos`: con datos semilla válidos debe incluir el nombre real de categoría, por ejemplo `Tecnología`. Consola esperada: `Llamando a categoria-service...` y consultas Hibernate. Detener categoría y repetir la petición: tras los intentos de Retry (si está habilitado) o al abrir Circuit Breaker, debe retornar categoría con nombre `Categoría temporal no disponible`, no un error HTTP por conexión. En consola aparece `Fallback ejecutado` y el error de conexión rechazado.

### Preparar MySQL y variables locales

El proyecto Lab 12 incluye `docker-compose.yml` con MySQL 8.4. Desde la raíz de `C:\Users\iansh\lab12_Desarrollo_Aplicaciones_Web`, ejecutar `docker compose up -d` y esperar que el contenedor `lab12-mysql` esté healthy. En cada Run Configuration de categoría, producto, cliente y pedido, definir `DB_USERNAME=root`, `DB_PASSWORD` con el mismo valor de `MYSQL_ROOT_PASSWORD` del `docker-compose.yml`, y `EUREKA_URL=http://localhost:8761/eureka`. No copiar la clave a Git; los YAML remotos la leen desde el entorno. Los nombres de base se crean automáticamente por `createDatabaseIfNotExist=true`.

### Actividad 3 cliente → pedido y pedido → producto

En `cliente-service` del proyecto Lab 12 están implementados `PedidoClient`, `PedidoCircuitService` y el endpoint `GET /api/clientes/{id}/pedidos`. El Circuit Breaker consulta los pedidos y filtra por cliente; su fallback devuelve una lista vacía. Probar `http://localhost:8084/api/clientes/1/pedidos` con pedido-service encendido y apagado. Las implementaciones completas están en `cliente-service/src/main/java/com/tecsup/client/PedidoClient.java` y `cliente-service/src/main/java/com/tecsup/service/PedidoCircuitService.java`; el método protegido es:

```java
@Service
public class PedidoCircuitService {
  private final PedidoClient client;
  public PedidoCircuitService(PedidoClient client) { this.client = client; }
  @CircuitBreaker(name="pedidoService", fallbackMethod="pedidoFallback")
  public List<PedidoDTO> listarPedidos(Long clienteId) {
    return client.listar().stream().filter(p -> clienteId.equals(p.clienteId())).toList();
  }
  public List<PedidoDTO> pedidoFallback(Long clienteId, Exception ex) {
    System.out.println("Fallback pedido: " + ex.getMessage());
    return List.of();
  }
}
```

En `pedido-service`, la consulta a producto está implementada en `ProductoBulkheadService` con Circuit Breaker y Bulkhead, y se invoca al listar pedidos. El fallback construye un `ProductoDTO` temporal. Para la relación de Actividad 3 se activa `productoService`; la actividad final añade el límite `pedidoProductoBulkhead`.

```java
@Service
public class ProductoBulkheadService {
  private final ProductoClient client;
  public ProductoBulkheadService(ProductoClient client) { this.client = client; }
  @Bulkhead(name="pedidoProductoBulkhead", fallbackMethod="productoFallback")
  @CircuitBreaker(name="productoService", fallbackMethod="productoFallback")
  public ProductoDTO obtener(Long id) { return client.obtener(id); }
  public ProductoDTO productoFallback(Long id, Exception ex) {
    return new ProductoDTO(id, "Producto temporalmente no disponible", null, null, null);
  }
}
```

En Lab 12 ya se agregaron las dependencias, `@EnableFeignClients` y DTOs/Feign compatibles. Las propiedades `pedidoService` (cliente) y `productoService` (pedido) están en los YAML comunes. Para evidencia, consultar `GET /api/clientes/1/pedidos`, detener pedido-service, repetir y capturar el array vacío y fallback en consola. Para pedido → producto, consultar `GET /api/pedidos`, detener producto-service y capturar la respuesta con el producto temporal. Reiniciar el destino, esperar la ventana de recuperación y volver a consultar.

## 5. Retry

`CategoriaCircuitService.obtenerCategoria` ya incluye `@Retry(name="categoriaRetry", fallbackMethod="categoriaFallback")` y `@CircuitBreaker`. La configuración `resilience4j.retry.instances.categoriaRetry` está en `producto-service.yml`. Con categoría activo, `GET http://localhost:8083/api/productos` devuelve la categoría normal. Al detener categoría, la consola registra llamadas repetidas (máximo 3, 2 segundos entre intentos) y luego `Fallback ejecutado`; la respuesta HTTP sigue siendo exitosa si la lógica del controlador devuelve la lista, con la categoría temporal. Debido a la anotación de Circuit Breaker y su estado, si ya está OPEN el Retry no necesariamente hará tres intentos; reiniciar producto o esperar los 10 segundos en estado abierto antes de una demostración limpia.

## 6. Bulkhead

`CategoriaCircuitService` lleva `@Bulkhead(name="categoriaBulkhead", fallbackMethod="categoriaFallback")`. La capacidad es de dos llamadas simultáneas, con espera máxima de un segundo. Ya está implementado un retraso de 10 segundos en el GET por id de `categoria-service/src/main/java/com/tecsup/controller/CategoriaController.java`:

```java
@GetMapping("/{id}")
public Categoria obtener(@PathVariable("id") Long id) throws InterruptedException {
    Thread.sleep(10_000);
    return buscar(id);
}
```

Iniciar Config Server, Eureka, categoría y producto. Abrir varias solicitudes concurrentes a `http://localhost:8083/api/productos` (por ejemplo, múltiples pestañas o `curl`/Postman en paralelo). Las dos llamadas que toman los espacios del Bulkhead quedan ocupadas hasta que categoría responde; las adicionales exceden el límite/espera y reciben fallback. No significa que las primeras solicitudes reciban respuesta instantánea: con un GET categoría de 10 segundos pueden tardar ese tiempo. Capturar hora/inicio, respuestas de solicitudes concurrentes y mensajes fallback en consola.

## 7. Actividad final: Retry cliente y Bulkhead producto

La llamada al cliente es una operación remota de solo lectura: en `pedido-service`, `ClienteRetryService.obtener` usa `@Retry(name="clienteRetry", fallbackMethod="clienteFallback")`. Este servicio se invoca al armar cada pedido devuelto por `GET /api/pedidos`. El DTO real es un record y su fallback lo construye con un nombre temporal.

```java
@Service
public class ClienteRetryService {
  private final ClienteClient client;
  public ClienteRetryService(ClienteClient client) { this.client = client; }
  @Retry(name="clienteRetry", fallbackMethod="clienteFallback")
  public ClienteDTO obtener(Long id) { return client.obtener(id); }
  public ClienteDTO clienteFallback(Long id, Exception ex) {
    System.out.println("Fallback cliente tras reintentos: " + ex.getMessage());
    return new ClienteDTO(id, "Cliente temporalmente no disponible", null, null, null, null);
  }
}
```

En `pedido-service`, `ProductoBulkheadService.obtener` limita concurrencia con Bulkhead y también usa el Circuit Breaker de la actividad 3:

```java
@Service
public class ProductoBulkheadService {
  private final ProductoClient client;
  public ProductoBulkheadService(ProductoClient client) { this.client = client; }
  @Bulkhead(name="pedidoProductoBulkhead", fallbackMethod="productoFallback")
  @CircuitBreaker(name="productoService", fallbackMethod="productoFallback")
  public ProductoDTO obtener(Long id) { return client.obtener(id); }
  public ProductoDTO productoFallback(Long id, Exception ex) {
    System.out.println("Fallback bulkhead producto: " + ex.getMessage());
    return new ProductoDTO(id, "Producto temporalmente no disponible", null, null, null);
  }
}
```

`GET /api/pedidos` arma los pedidos y enriquece sus elementos con `ClienteRetryService` y `ProductoBulkheadService`. Retry se aplica a consultas idempotentes; no se debe reutilizar sin idempotencia en operaciones remotas de escritura porque puede duplicar efectos.

La configuración que ya está en `pedido-service.yml` es:

```yaml
resilience4j:
  circuitbreaker:
    instances:
      productoService:
        registerHealthIndicator: true
        slidingWindowSize: 5
        minimumNumberOfCalls: 3
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
  retry:
    instances:
      clienteRetry:
        maxAttempts: 3
        waitDuration: 2s
  bulkhead:
    instances:
      pedidoProductoBulkhead:
        maxConcurrentCalls: 2
        maxWaitDuration: 1s
```

Los timeouts Feign de cliente y producto también están en el YAML remoto de pedido: lectura de cliente 3 segundos (para que su demora de 5 s active Retry) y lectura de producto 15 segundos (para permitir observar la demora de 10 s).

Ya está aplicado un retraso de 5 segundos en `cliente-service/src/main/java/com/tecsup/controller/ClienteController.java`, en el GET por id que usa `ClienteClient`:

```java
@GetMapping("/{id}")
public ResponseEntity<Cliente> obtener(@PathVariable Long id) throws InterruptedException {
    Thread.sleep(5_000);
    Cliente c = service.obtener(id);
    return c == null ? ResponseEntity.notFound().build() : ResponseEntity.ok(c);
}
```

Ya está aplicado `Thread.sleep(10_000)` en el GET por id de `producto-service/src/main/java/com/tecsup/controller/ProductoController.java`, que es la ruta usada por pedido-service. El listado de productos no duerme por sí mismo; las llamadas remotas de pedido a producto usan el endpoint por id.

Verificación en secuencia: iniciar Config Server, Eureka y los cuatro servicios; confirmar `GET /api/pedidos` normal; paralelizar varias consultas al endpoint para ocupar los dos espacios de Bulkhead; comprobar que excedentes reciben el producto fallback. Para Retry, el timeout remoto de cliente ya está en 3 segundos y la demora en 5; observar hasta tres intentos y fallback, y verificar que el pedido se devuelve con cliente temporal. Guardar capturas antes, durante y después: JSON HTTP normal, consola con llamadas/reintentos o fallback, respuesta `/api/pedidos` degradada y respuesta recuperada tras reiniciar el proveedor.

Retry repite una llamada que falló y ayuda ante errores transitorios; aumenta latencia y carga, y conviene limitarlo a operaciones idempotentes, con espera y timeout. Bulkhead limita cuántas llamadas simultáneas consumen recursos; aísla saturación y devuelve fallback/rechazo a exceso de concurrencia, pero no vuelve exitoso por sí solo un servicio caído. Conviene Bulkhead cuando un destino lento puede ocupar hilos/conexiones; pueden combinarse con límites, timeouts y Circuit Breaker.

## Evidencias a capturar

1. Docker Desktop mostrando `lab12-mysql` healthy; Eureka en `http://localhost:8761` mostrando servicios registrados; consola Config Server arrancada en puerto `8888`.
2. Navegador con `/categoria-service/default`, `/producto-service/default`, `/cliente-service/default`, `/pedido-service/default` y perfiles `/dev` y `/prod`. En `/dev` deben aparecer puertos 8082, 8083, 8084 y 8085, respectivamente; en `/prod`, 9092 a 9095.
3. `GET http://localhost:8083/api/productos` con categoría y producto activos: JSON con categoría real y consola sin fallback. Asegurarse de tener filas de producto y categoría relacionadas; si no hay datos, crear una categoría y producto con Postman antes de capturar.
4. Circuit Breaker/Retry: mantener producto activo y detener categoría; repetir `GET /api/productos`. Capturar respuesta con `Categoría temporal no disponible` y consola con llamadas, error de conexión y fallback. Esperar o reiniciar producto para una secuencia limpia de tres intentos.
5. Bulkhead de categoría: enviar al menos tres `GET /api/productos` en paralelo con Postman Runner o varias solicitudes. Capturar respuestas lentas/fallback y consola que muestre capacidad ocupada.
6. Actividad 3 cliente → pedido: `GET http://localhost:8084/api/clientes/1/pedidos` primero con pedido activo y luego detenido; mostrar resultado normal y fallback (lista vacía) junto con consola.
7. Actividad final: `GET http://localhost:8085/api/pedidos` normal y con Retry/Bulkhead activados. Para Retry, conservar el cliente activo con demora de cinco segundos y capturar los tres intentos y fallback temporal. Para Bulkhead, enviar varias peticiones concurrentes mientras producto tarda 10 segundos; capturar pedidos con producto temporal y consola. Reiniciar proveedores y capturar recuperación.

Las capturas son evidencia que debe tomarse al ejecutar en el entorno con bases de datos, Eureka y proyectos de negocio; no se sustituyen por imágenes inventadas. Registrar también perfil activo y servicio detenido para que el resultado sea reproducible.

## Cinco conclusiones

1. Config Server centraliza parámetros por aplicación y perfil y evita mantener copias divergentes de puertos y datasources en cada servicio.
2. `default`, `dev` y `prod` se combinan de forma predecible cuando cada archivo conserva el nombre `<application>-<profile>.yml`; las credenciales deben inyectarse por entorno y no versionarse.
3. Circuit Breaker limita llamadas repetidas a un proveedor que ya falla y permite entregar una respuesta degradada mediante fallback; el estado abierto y su ventana deben considerarse al interpretar pruebas sucesivas.
4. Retry es adecuado para fallos transitorios e invocaciones idempotentes, mientras Bulkhead protege capacidad ante concurrencia o lentitud; las pruebas muestran comportamientos distintos aunque puedan complementarse.
5. Los patrones de resiliencia requieren timeouts, límites de concurrencia, logs y pruebas con el proveedor realmente detenido o retrasado; sin esas evidencias no se puede distinguir un fallback real de una respuesta normal.
