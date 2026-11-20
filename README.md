# Config Repo for Spring Cloud Lab

Repositorio Git de configuración para `categoria-service`, `producto-service`, `cliente-service` y `pedido-service`, con perfiles `default`, `dev` y `prod`. Incluye también el módulo Maven `config-server` para servir estos archivos desde Spring Cloud Config.

Consulta [LABORATORIO.md](LABORATORIO.md) para pasos de importación y ejecución, integración en los servicios, pruebas de endpoints, implementaciones Java de Circuit Breaker/Retry/Bulkhead, evidencias y conclusiones.

## Inicio rápido

1. Configura el remoto Git en `config-server/src/main/resources/application.yaml` con `CONFIG_REPO_URI` si tu URL difiere.
2. Desde `config-server/`, ejecuta `mvn spring-boot:run` con JDK 17.
3. Consulta `http://localhost:8888/producto-service/dev` o `http://localhost:8888/categoria-service/default`.

Los valores de producción usan `servidor` como host de base de datos de acuerdo con el enunciado. Sobrescribe `DB_HOST`, `DB_USERNAME` y `DB_PASSWORD` al desplegar. No guardes credenciales reales en el repositorio.
