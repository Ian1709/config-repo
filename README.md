# Config Repo for Spring Cloud Lab

Repositorio Git de configuración para `categoria-service`, `producto-service`, `cliente-service` y `pedido-service`, con perfiles `default`, `dev` y `prod`. Incluye también el módulo Maven `config-server` para servir estos archivos desde Spring Cloud Config.

Consulta [LABORATORIO.md](LABORATORIO.md) para pasos de importación y ejecución, integración en los servicios, pruebas de endpoints, implementaciones Java de Circuit Breaker/Retry/Bulkhead, evidencias y conclusiones.

## Inicio rápido

1. Configura el remoto Git en `config-server/src/main/resources/application.yaml` con `CONFIG_REPO_URI` si tu URL difiere.
2. Desde `config-server/`, ejecuta `mvn spring-boot:run` con JDK 17.
3. Consulta `http://localhost:8888/producto-service/dev` o `http://localhost:8888/categoria-service/default`.

Los valores de producción usan `servidor` como host de base de datos de acuerdo con el enunciado. Sobrescribe `DB_HOST`, `DB_USERNAME` y `DB_PASSWORD` al desplegar. No guardes credenciales reales en el repositorio.

## Proyecto local integrado

Las configuraciones locales están preparadas para `C:\Users\iansh\lab12_Desarrollo_Aplicaciones_Web`: categoría (8082), producto (8083), cliente (8084), pedido (8085), Eureka (8761). Los cuatro microservicios tienen Config Client y perfil `dev`; los consumidores usan Feign y Resilience4j según el laboratorio. Ejecuta Maven desde la raíz de ese proyecto después de iniciar Config Server y Eureka. Los pasos y endpoints de evidencia están en [LABORATORIO.md](LABORATORIO.md).

El proyecto incluye MySQL por Docker Compose (`docker compose up -d`). En las Run Configurations de los microservicios define `DB_USERNAME=root`, `DB_PASSWORD` igual al valor local de `MYSQL_ROOT_PASSWORD` y `EUREKA_URL=http://localhost:8761/eureka`; no copies la contraseña al repositorio.
